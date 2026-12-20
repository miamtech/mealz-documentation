---
sidebar_position: 2
---

# Handle user login and logout

## User identity on SSR requests

Mealz reads the current shopper from your [SSR request headers](../integration-reference/pre-rendered-components#http-request-headers). Each request must have exactly one identity header - see [Make authenticated requests](../getting-started/make-authenticated-requests#shopper-identity-exactly-one-mode):

- Guest: `Authless-id`
- Logged-in, user-id mode: `Authorization: user_id <user-id>`
- Logged-in, Bearer mode: `Authorization: Bearer <access-token>`

With those headers on the SSR request, **nothing else is required on page load**. Client methods exist only for when **the page stays open while the shopper changes** (see below). Use the method that matches the site's logged-in mode: `loadWithExternalId` for user-id, `loadWithBearerToken` for Bearer, and `loadWithAuthlessId` for guest.

Most sites reload or navigate on login and logout. The next SSR request then carries the updated headers, and Mealz follows without any client call.

## Login or logout without a page reload

On a single-page app, Mealz scripts can remain on the page while the user logs in or out. Until the next SSR fetch, the headers from the previous response no longer reflect the current user. The methods below keep Mealz in sync in that situation.

> Features that require a connected user include:
>
> - Personalized content (machine learning on recipes added and products replaced by the user)
> - Favorite recipes
> - Personal recipes
> - Preferences

### Log in

Use the client method that matches the site's logged-in mode.

**User-id mode** — `loadWithExternalId`:

```ts
window.mealz.user.loadWithExternalId(userID: string, forbidProfiling: boolean).subscribe();
// Observable: subscribe() even if you do not need the callback
```

- `userId`: a unique identifier Mealz can recognize the shopper by
- `forbidProfiling`: `true` if the shopper refused all cookies, `false` if they accepted them (`true` disables personalized content)

The next SSR requests should send `Authorization: user_id <user-id>` instead of `Authless-id`.

**Bearer mode** — `loadWithBearerToken` (synchronous, no `subscribe()`):

```ts
window.mealz.user.loadWithBearerToken(token: string, forbidProfiling?: boolean);
```

Call it when you obtain the retailer access token, and again when you renew it. `forbidProfiling` is the same flag as for `loadWithExternalId`. The same token does not refresh components. The next SSR requests should send `Authorization: Bearer <access-token>` instead of `Authless-id`.

See [HTTP request headers](../integration-reference/pre-rendered-components#http-request-headers).

```ts
// Example Setup
export class Mealz {
  handleLogin(user) {
    window.mealz.user
      .loadWithExternalId(user.id, !user.cookiesAccepted())
      .subscribe(() => {
        alert("User logged in on Mealz!");
      });
  }
}
```

### Log out

If the user keeps browsing as a guest, generate a new authless id (see [Authless user](../integration-reference/pre-rendered-components#authless-user)) and pass it to `loadWithAuthlessId`:

```ts
window.mealz.user.loadWithAuthlessId(authlessId: string, forbidProfiling?: boolean);
```

The next SSR requests should send the new id in the `Authless-id` header and omit `Authorization` (whether the previous session was `user_id` or `Bearer`).

Unlike `loadWithExternalId`, this method is synchronous on Mealz's side, so there is no `subscribe()`.

```ts
// Example Setup
export class Mealz {
  handleLogout() {
    // ...
    // generate the new authless-id via the route /generate-authless-token
    // ...
    window.mealz.user.loadWithAuthlessId(authlessId, !user.cookiesAccepted());
  }
}
```

:::warning Deprecated
`window.mealz.user.reset()` is a deprecated no-op. You now only need to use `loadWithAuthlessId` to signify a logout, and Mealz clears the logged in sessions automatically before switching to guest mode.
:::

:::info
Both methods accept a `forbidProfiling` argument. On page load, send the profiling choice with the optional `cookies-consent` header on SSR requests instead. If consent changes while Mealz scripts stay active, the current view can keep the previous choice until the next load; call `loadWithExternalId` or `loadWithAuthlessId` again with the updated value when the open view must reflect the new choice immediately. See [window.mealz.user](../customization/window-mealz#windowmealzuser) and [HTTP request headers](../integration-reference/pre-rendered-components#http-request-headers).
:::

## Transferring an authless basket after login

If the user logs in while no Mealz component is mounted, the next SSR request with `Authorization` starts a fresh Mealz session. That is usually enough.

The edge case is an authless user who already added recipes to a Mealz basket, then logs in on a page where Mealz was not active. Without an extra step, that basket would not carry over to their account.

The **`merge-authless-basket`** route transfers the basket from the previous authless session to the logged-in user:

```
GET https://MEALZ_SSR_API_URL/API_VERSION/basket/merge-authless-basket?authless_id=xxx&store_id=xxx
```

- Parameters :
  - `authless_id: string`: **_(Mandatory)_** the authless id before login
  - `store_id: string`: **_(Mandatory)_** the id of the store currently selected by the user

:::info
This route moves the basket from the authless id to the logged-in shopper. Call it with the `Authorization` header of your site's logged-in mode (`user_id <user-id>` or `Bearer <access-token>`), not `Authless-id`.
:::
