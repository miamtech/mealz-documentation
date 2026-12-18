---
sidebar_position: 1
---

# window.mealz

The window.mealz object still has a lot more methods and attributes that can make a big difference for customizing your experience. Some of them will not be useful to you right off the bat, but can be at some point.

:::tip
  Except for the methods mentioned in [Set up and usage](../category/set-up-and-usage), none of the methods listed in this section are necessary if the basic implementation is good enough for you. But if you want or need more customization, you may need to call some of those methods.
:::

## Need to use window.mealz without a mealz component?

In a typical integration, `window.mealz` becomes available after you inject HTML from a Mealz SSR route. If you need the Mealz JavaScript API on a page that displays **no visible Mealz component** (for example, a cart page where you only need `basketSync`), you can load the core services from a dedicated route:

```
GET https://MEALZ_SSR_API_URL/v3/core
```

- Parameters :

  - `store_id: string`:
  **_(Recommended)_** We need your store ID to initialize Mealz for the user's current point of sale, as on other SSR routes.

The response is an HTML fragment containing only the scripts that set up `window.mealz`, all Mealz global services, and the shared UI components (modals, drawer-view-swapper). No visible recipe component or catalog is included.

:::warning
Use the same [mandatory HTTP headers](../integration-reference/pre-rendered-components#http-request-headers) as for any other Mealz SSR API request when calling this route from your server.
:::

### Client-side setup

Send `setup-client-side: true` to fetch only the scripts for the current version, without the setup information, and complete the setup on the client. For example, use it when the `/v3/core` response must stay cacheable and cannot include user-specific headers. With this header, `Authorization`, `Authless-id`, and `Session-id` are optional. `Supplier-token` and `Language-id` stay required. Leave `store_id` off the URL when it would fragment the cache, and pass the store with `pos.load` after the scripts load.

```
GET https://MEALZ_SSR_API_URL/v3/core
```

```json
{
  "setup-client-side": "true",
  "Supplier-token": "<your-supplier-token>",
  "Language-id": "fr"
}
```

The scripts start Mealz without a user or a session. Once `window.mealz` is available, complete the setup on the client:

```js
if (userId) {
  window.mealz.user.loadWithExternalId(userId, forbidProfiling);
} else {
  window.mealz.user.loadWithAuthlessId(authlessId, forbidProfiling);
}
window.mealz.pos.load(storeId);
window.mealz.user.loadSessionId(sessionId);
```

`loadSessionId` records the session your site already uses. Later SSR routes still require `Session-id` and return 400 until this call has run. Any other route keeps the [mandatory HTTP headers](../integration-reference/pre-rendered-components#http-request-headers).

:::note Changed in V3
V2's `GET /v2/mealz-window-bootstrap` was **renamed** to `GET /v3/core` in V3. Thus, `window.mealzInternal` is no longer available; do not rely on any of its namespaces.
:::

## window.mealz.analytics
- `eventSent$: Observable<string>` Each time Mealz sends an analytics event, it emits its content as a stringified JSON of the following format:

```javascript
{
name: 'eventName',
path: 'https://www.yourdomain.com/thepath',
props: {aString: 'foo bar', aNumber: 5}
}
```
- `init: (domain: string) => void` Initializes the analytics

  :::warning
    **Deprecated**, the analytics is initialized on startup
  :::

- `attachRecipeCardShowTracking: (options) => { disconnect: () => void }` Attach viewport-based `recipe.show` tracking on a **custom** recipe card root (same rules as `mealz-recipe-card`: ≥80% visible for 1s, deduped until the user scrolls). See [Custom recipe card → recipe.show analytics](../main-features/recipe-card#custom-recipe-card-show-tracking).
  :::note
    `options.element`: HTMLElement root to observe (e.g. card wrapper)

    `options.recipeId`: Mealz recipe id

    Call the returned `disconnect()` when the element is removed (virtual lists, SPA navigation).
  :::

## window.mealz.assistant

Opens the shopping assistant in a drawer, over any page where `window.mealz` is loaded.

- `defineLoader: (loader: () => Promise<{ html: string; auth?: AssistantAuth } | null>) => void`: **Mandatory**, once per page. Gives Mealz the function that fetches the assistant. See [Provide the assistant](#provide-the-assistant).
- `open: (options?) => void`: Opens the drawer. All the options are optional:
  - `prompt: string`: a text sent to the assistant as if the user had typed it.
  - `context: object`: where the user is on your website. See [Context](#assistant-context).
  - `newSession: boolean`: `true` starts a new chat. By default, the current chat is resumed.
  - `mode: 'overlay' | 'push'`: see [Overlay or push](#overlay-or-push). Defaults to `'overlay'`.
  - `pushTarget: string`: a CSS selector, for the `push` mode only.
- `close: () => void`: Hides the drawer. The chat is kept for the next `open()`.
- `isOpen: () => boolean`: `true` while the drawer is displayed.

```html
<button id="assistant-button" type="button">Find a recipe with this butter</button>
```

```js
// Once window.mealz is available
document.querySelector('#assistant-button').addEventListener('click', () => {
  window.mealz.assistant.open({
    prompt: 'Find me a recipe with this butter',
    context: { page: 'product', productId: '12', productName: 'Unsalted butter' },
  });
});
```

:::warning
`window.mealz` must be available before you call these methods: see [Need to use window.mealz without a mealz component?](#need-to-use-windowmealz-without-a-mealz-component) for a page without any Mealz component.
:::

:::info
The assistant needs a logged-in user and a selected store. Before each opening, Mealz calls your [hook callback](../set-up-and-usage/hooks) with both states, and opens the drawer only if it returns `true`. For a logged-in user without a store, open your store selector and return `false`.

If you return `true` without a store, your loader is called anyway: it has to handle that case, or return `null`.

You can also hide your assistant buttons until a store is selected.
:::

If `open()` is called several times while the assistant is loading or answering, only the last `prompt` is sent.

### Provide the assistant

The loader is called at the first `open()`, then again only if it failed. It returns the HTML of the SSR route below, and the functions that read the user's credentials:

```
GET https://MEALZ_SSR_API_URL/v3/assistant?store_id=YOUR_STORE_ID
```

```js
window.mealz.assistant.defineLoader(async () => {
  const response = await fetch(`https://MEALZ_SSR_API_URL/v3/assistant?store_id=${storeId}`, { headers });
  if (!response.ok) {
    throw new Error(`Assistant: ${response.status}`);
  }
  return {
    html: await response.text(),
    auth: { getBearerToken: () => getUserAccessToken() },
  };
});
```

- `headers`: the same [mandatory HTTP headers](../integration-reference/pre-rendered-components#http-request-headers) as for any other Mealz SSR API request.
- `auth.getBearerToken: () => string | Promise<string>`: the access token of the user. Called for every request to the assistant, so always return the current one.
- `auth.getExtraHeaders: () => object | Promise<object>`: extra headers for the requests to the assistant, if we agreed on some with you.

If the loader rejects, the drawer displays an error with a retry button. If it returns `null`, the drawer closes: use it when your website takes over, for example to open your store selector.

### Context {#assistant-context}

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

### Overlay or push

- `overlay` opens the drawer over the page. The rest of the page has no backdrop and stays usable.
- `push` moves the page aside, so that the drawer hides none of it.

When the shopper changes page with the drawer open, it opens again on the next page of the same tab, with the same chat and layout, once you call `defineLoader` there and the shopper is logged in with a store. The `context` is not kept, because it described the previous page. To keep the drawer closed on a page, call `close()` after `defineLoader`.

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

### Position and size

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

## window.mealz.basket
- `basketIsReady$: Observable<boolean>`: Emits true when Mealz's basket has successfully loaded for the first time. Does not emit anything before or after that.
- `initialize: () => void`: Fetch the first Basket early (before any action requires it on Mealz's side), so you can start the [basket-sync](../set-up-and-usage/basket-synchronization) earlier
- `reset: () => void`: Resets Mealz's basket : empties all products & recipes added by the user.
  :::info
    We recommend that you use `basket.reset()` when the user empties their cart on your website, to avoid the recipes being kept in a "in-basket" state but with no products and displayed at a price of 0.
    
    Outside of this usage we don't recommand using `basket.reset()` except to quickly empty Mealz's basket for testing purposes
  :::
- `recipeCount: () => Observable<number>`: An Observable that emits the current number of recipes in Mealz's Basket. It waits for the Basket to be initialized before the first emission, then emits again whenever the recipe count changes.
- `productCount: () => Observable<number>`: An Observable that emits the current number of active products in Mealz's Basket (including standalone products not linked to a recipe). It waits for the Basket to be initialized before the first emission, then emits again whenever the product count changes.
- `openPreview: () => void`: Opens the recipe-modal in basket preview mode to display the recipes currently in the basket (Same action as when clicking on the FAB in the recipe-catalog)

## window.mealz.basketSync
See [basket synchronization](../set-up-and-usage/basket-synchronization)

- `definePushProductsToCart: (pushProductsToCart: (products: ComparableProduct[]) => void) => void`: The callback parameter is called when Mealz's basket changes to update the user's cart accordingly
- `defineAddProductsToCart: (addProductsToCart: (products: ComparableProduct[]) => void) => void`: The callback parameter is called when Mealz's basket adds new products to update the user's cart accordingly
- `defineRemoveProductsFromCart: (removeProductsFromCart: (products: ComparableProduct[]) => void) => void`: The callback parameter is called when Mealz's basket removes some products to update the user's cart accordingly
- `retailerBasketChanged: (comparableProducts: ComparableProduct[]) => void`: Call to notify Mealz that the user's cart has been updated
- `handlePayment: (total: number) => void`: Call to notify Mealz that the user's cart was paid. Mealz then refreshes the groceries-list and basket for the next user's cart
## window.mealz.hook
- `setHookCallback(callback: (isLogged, isStoreValid) => boolean) => void`: [Set up hook callback](../set-up-and-usage/hooks)
- `setForcePosCallback: (callback: (posExtId: string) => boolean) => void`: [Receiving baskets from affiliated websites](./affiliated-websites)

## window.mealz.pos

- `load: (externalId) => void`: Informs Mealz that the active point of sale has changed.
  :::warning
    **Deprecated for page-load setup.** In V3, the store is initialized from the `store_id` query parameter on your SSR requests. See [Migrating from V2 to V3](../migrating-from-earlier-versions/migration-v2-v3) if you are upgrading.
  :::

  Call `pos.load` only when the user changes store **without a full page reload**. If the change triggers a navigation or reload, pass the new `store_id` on the next SSR request instead.

  `externalId` is the store id in your database, the same id you provided to Mealz when your store catalogue was configured.

  When the store changes, Mealz recalculates its internal basket, because products and prices can differ from one store to another.

  If the user clears their store selection without reloading, call `pos.load(null)` or `pos.load(undefined)`.

  ```js
  // When the user picks a different store without reloading the page
  window.mealz.pos.load(storeId);
  ```

## window.mealz.recipes

- `addAllIngredientsCTAWasClicked: EventEmitter<{ ingredientsAdded: number; ingredientsTotal: number }>`: Emits when the "Add all ingredients" CTA on recipe-details is clicked. You can subscribe on it to display a toaster after ingredients were added.
  :::note
    `ingredientsAdded`: the number of ingredients added to cart

    `ingredientsTotal`: the total number of ingredients in the recipe
  :::

- `openDetails(recipeId: string, initialTabIndex?: number, guests?: number) => void` 🆕: Opens recipe details by id. `initialTabIndex` defaults to `0`. `guests` overrides the default guest count for that session.

## window.mealz.router
- `setRecipeCatalogUrl: (url: string) => void`: Inform Mealz of the url where the catalog is for the redirection link of recipe-details
- `setRetailerCartUrl: (url: string) => void`: Inform Mealz of the url of your cart page if Mealz needs to redirect there

## window.mealz.supplier
- `setupWithToken: (token: string) => void`: Loads the supplier token. 
  :::warning
    **Deprecated.** The SSR API reads the `Supplier-token` header instead. See [Migrating from V2 to V3](../migrating-from-earlier-versions/migration-v2-v3) if you are upgrading.
  :::
- `load: (supplierId: number | string) => void`: Identify the client website
  :::warning
    **Deprecated.** The SSR API reads the `Supplier-token` header instead. See [Migrating from V2 to V3](../migrating-from-earlier-versions/migration-v2-v3) if you are upgrading.
  :::

## window.mealz.user

- `loadWithExternalId: (id, forbidProfiling = false) => void`: Notifies Mealz that the user has logged in.
  :::warning
    **Deprecated for the usual page-load setup.** In most cases, V3 initializes the logged-in user from the `Authorization` header on your SSR requests. See [Migrating from V2 to V3](../migrating-from-earlier-versions/migration-v2-v3) if you are upgrading.

    This method stays available in V3 for a [client-side setup](#client-side-setup) or a [login without a full page reload](../set-up-and-usage/login-and-logout#log-in).
  :::

  For a login **without a full page reload**, call `loadWithExternalId`. If login triggers a navigation or reload, pass the updated `Authorization` header on the next SSR request instead.

- `loadWithAuthlessId: (id, forbidProfiling = false) => void`: Notifies Mealz of a guest (authless) session.
  :::warning
    **Deprecated for the usual page-load setup.** In most cases, V3 initializes the guest session from the `Authless-id` header on your SSR requests. See [Migrating from V2 to V3](../migrating-from-earlier-versions/migration-v2-v3) if you are upgrading.

    This method stays available in V3 for a [client-side setup](#client-side-setup) or a guest id change [without a full page reload](../set-up-and-usage/login-and-logout#log-out).
  :::

  When the guest id changes **without a full page reload** (for example after logout), call `loadWithAuthlessId`. If the change triggers a navigation or reload, pass the updated `Authless-id` header on the next SSR request instead.

- `loadSessionId: (sessionId: string) => void`: Informs Mealz of the browsing session your site already uses. Pass the same value you send as `Session-id` on your other SSR requests.
  :::note
    `sessionId`: a stable unique id for the shopper session (for example a UUID)

    Call it after a [`GET /v3/core` with client-side setup](#client-side-setup), before any later SSR request. No session exists until this call, and those requests return 400 without it.
  :::

- `reset: () => void`: Notify Mealz of a logout without page reload. See [Log out](../set-up-and-usage/login-and-logout#log-out).
- `setLanguage: (lang: string) => void`: Sets the active language (ISO 639-1 or your custom language code).
  :::warning
    **Deprecated for page-load setup.** In V3, language is initialized from the `Language-id` header on your SSR requests. See [Migrating from V2 to V3](../migrating-from-earlier-versions/migration-v2-v3) if you are upgrading.
  :::

  Call `setLanguage` only when the user changes language **without a full page reload**. If the change triggers a navigation or reload, pass the new `Language-id` on the next SSR request instead.
- `setFavoriteItems: (favoriteProductIds: string[]) => Observable<object>`: If your website has a "favorite products" feature, you can pass the ids of all products which the user has marked as favorites, so they can be prioritized when adding a recipe to their cart, if one of them is returned as a matching product for the recipe.
  :::note
    `favoriteProductIds`:  an array of product ids, passed as string
  :::
- `setLocation: (position: GeolocationPosition) => void`: You can provide the user location if they allowed it in order to send it to our store-locator
  :::info
    the `GeolocationPosition` is the type returned by the method `navigator.geolocation.getCurrentPosition()` [MDN documentation](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)
    
    If you use another method to get the geolocation, you can simply provide an object with the following format:
    ```js
      window.mealz.user.setLocation({
        coords: {
          longitude: 50.0;
          latitude: 50.0;
        }
      })
    ```
  :::

## window.mealz.events
- `storeLocatorOpened: () => Observable<boolean>` Emits either `true` when the store locator is opened or `false` when it's closed

## Other
* `paymentStarted: (totalPrice: number) => void`: It is possible that we ask you to use this method if you have trouble sending us the cart paid event. This method is meant to be called when the user begins the payment procedure (typically when they click on a "Confirm my cart" button).

* `setStickyHeaderHeight: (height: number) => void`: **Heavily recommended** Call setStickyHeaderHeight method to update your sticky header height in px. You need to call the method everytime it changes with its new height. Default value is 0 (0px for no header). 
  :::warning
    This setter is **mandatory** for our catalog-header to get fixed at the right position when scrolling. Without it, our header might get fixed above or behind your header
  :::
