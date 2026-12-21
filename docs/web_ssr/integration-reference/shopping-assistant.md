---
sidebar_position: 7
---

# Shopping assistant

The shopping assistant is a chat that helps the shopper find recipes and products, and fill their cart. It opens in a drawer, over any page where `window.mealz` is loaded.

:::warning
`window.mealz` must be available before you call the methods of `window.mealz.assistant`: see [Need to use window.mealz without a mealz component?](../customization/window-mealz#need-to-use-windowmealz-without-a-mealz-component) for a page without any Mealz component.
:::

:::info
The assistant needs a logged-in user and a selected store. Before each opening, Mealz calls your [hook callback](../set-up-and-usage/hooks) with both states, and opens the drawer only if it returns `true`. For a logged-in user without a store, open your store selector and return `false`.

If you return `true` without a store, your fetching method is called anyway: it has to handle that case, or return `null`.

You can also hide your assistant buttons until a store is selected.
:::

## Fetch the assistant

### Create the fetching method

The fetching method returns the HTML of the SSR route below, and the functions that read the user's credentials:

```
GET https://MEALZ_SSR_API_URL/v3/assistant?store_id=YOUR_STORE_ID
```

```js
async function fetchMealzAssistant() {
  const response = await fetch(`https://MEALZ_SSR_API_URL/v3/assistant?store_id=${storeId}`, { headers });
  if (!response.ok) {
    throw new Error(`Assistant: ${response.status}`);
  }
  return {
    html: await response.text(),
    auth: { getBearerToken: () => getUserAccessToken() },
  };
}
```

- `headers`: the same [mandatory HTTP headers](pre-rendered-components#http-request-headers) as for any other Mealz SSR API request.
- `auth.getBearerToken: () => string | Promise<string>`: the access token of the user. Called for every request to the assistant, so always return the current one.
- `auth.getExtraHeaders: () => object | Promise<object>`: extra headers for the requests to the assistant, if we agreed on some with you.

If the method rejects, the drawer displays an error with a retry button. If it returns `null`, the drawer closes: use it when your website takes over, for example to open your store selector.

Load the assistant stylesheets in your page `<head>`, like for any other Mealz component (see [Fetching the components stylesheets](fetching-style)). The `/styles` route does not include them:

```
GET https://MEALZ_SSR_API_URL/v3/styles/assistant
```

### Pass the fetching method with defineLoader

`defineLoader: (loader: () => Promise<{ html: string; auth?: AssistantAuth } | null>) => void`

**Mandatory**, once on every page where the assistant can open:

```js
window.mealz.assistant.defineLoader(fetchMealzAssistant);
```

Mealz calls the fetching method at the first `open()`, then again only if it failed.

## Interact with the assistant

### Open

`open: (options?) => void` opens the drawer. All the options are optional:

- `prompt: string`: a text sent to the assistant as if the user had typed it.
- `context: object`: where the user is on your website. See [Context](#assistant-context).
- `newSession: boolean`: `true` starts a new chat. By default, the current chat is resumed.
- `mode: 'overlay' | 'push'`: see [Overlay or push](#overlay-or-push). Defaults to `'overlay'`.
- `pushTarget: string`: a CSS selector, for the `push` mode only.

```html
<button id="assistant-button" type="button">Find a recipe with this butter</button>
```

```js
document.querySelector('#assistant-button').addEventListener('click', () => {
  window.mealz.assistant.open({
    prompt: 'Find me a recipe with this butter',
    context: { page: 'product', productId: '12', productName: 'Unsalted butter' },
  });
});
```

If `open()` is called several times while the assistant is loading or answering, only the last `prompt` is sent.

When the shopper changes page with the drawer open, it opens again on the next page of the same tab, with the same chat and layout, once you call `defineLoader` there and the shopper is logged in with a store. The `context` is not kept, because it described the previous page. To keep the drawer closed on a page, call `close()` after `defineLoader`.

#### Context {#assistant-context}

The context helps the assistant understand what the user is looking at. It is sent with every message, until the next `open()` replaces it or the user starts a new chat.

| Field | Content | Maximum length |
|---|---|---|
| `page` | Type of page, for example `product` or `cart` | 50 |
| `productId` | Id of the displayed product | 50 |
| `recipeId` | Id of the displayed recipe | 50 |
| `productName` | Name of the displayed product | 120 |
| `source` | What the user clicked to open the assistant | 120 |

All the fields are strings and optional. Unknown or empty fields are ignored, and longer texts are cut.

:::warning
Do not put any personal data in the context.
:::

#### Overlay or push

- `overlay` opens the drawer over the page. The rest of the page has no backdrop and stays usable.
- `push` moves the page aside, so that the drawer hides none of it.

The page cannot be used while the drawer is open in two cases: on screens narrower than 450px, where the drawer takes the whole width, and over an open Mealz recipe or basket.

```js
window.mealz.assistant.open({ mode: 'push', pushTarget: '#main-content' });
```

`push` replaces the padding of the `pushTarget` element, or of the `body` by default, on the side of the drawer. It needs at least 1024px left for the page beside the drawer: from 1674px wide with the default drawer of 650px, or 1424px with a drawer of 400px. With less room, or over an open Mealz recipe or basket, the drawer opens in `overlay` mode. This follows the width of the screen and of the drawer while it is open.

Elements with `position: fixed` do not move by themselves. While the page is pushed, `<html>` has the class `mealz-assistant-pushed` and the variable `--mealz-assistant-push-width`:

```css
.mealz-assistant-pushed .my-fixed-header {
  right: var(--mealz-assistant-push-width);
}
```

With a drawer on the left, use `left` instead of `right`.

### Close

`close: () => void` hides the drawer. The chat is kept for the next `open()`.

### isOpen

`isOpen: () => boolean` returns `true` while the drawer is displayed.

## Position and size

Set these CSS variables on `.mealz-assistant-drawer`:

| Variable | Default |
|---|---|
| `--mealz-drawer-top` | `0` |
| `--mealz-drawer-right` | `0` |
| `--mealz-drawer-bottom` | `auto` |
| `--mealz-drawer-left` | `auto` |
| `--mealz-drawer-width` | `650px` from 1024px wide, `450px` from 450px wide. Below, the drawer always takes the whole width |
| `--mealz-drawer-height` | `100%` |
| `--mealz-drawer-border-radius` | `0` |
| `--mealz-drawer-enter-transform` | `translateX(100%)`, start of the opening animation |

The drawer is never wider than the screen. A narrower drawer takes less room on the page, and keeps `push` on smaller screens: from 1424px wide with `400px`. Do not go under `375px`.

```css
/* Narrower */
.mealz-assistant-drawer {
  --mealz-drawer-width: 400px;
}

/* On the left */
.mealz-assistant-drawer {
  --mealz-drawer-left: 0;
  --mealz-drawer-right: auto;
  --mealz-drawer-enter-transform: translateX(-100%);
}

/* From the bottom on mobile */
@media (max-width: 449px) {
  .mealz-assistant-drawer {
    --mealz-drawer-top: auto;
    --mealz-drawer-bottom: 0;
    --mealz-drawer-height: 90%;
    --mealz-drawer-border-radius: 16px 16px 0 0;
    --mealz-drawer-enter-transform: translateY(100%);
  }
}
```
