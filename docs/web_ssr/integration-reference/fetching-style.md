---
sidebar_position: 2
---

# Fetching the components stylesheets

We have tried many solutions to provide a 1-request experience for our components, but sadly, for performances and good practices alikes, the better solution was to separate the stylesheets from the components HTML

Good practices ask that external stylesheets should be provided as a `<link rel="stylesheet">` tag in the page's head tag.

This means that, when your server is pre-rendering your page, in addition to calling the various routes we provide to fetch the HTML of our components, you will need to make an other call to fetch the corresponding CSS and add it to your page's head

## The easy way

The one-size-fits-all approach is to have a single route that simply sends you all CSS links used in our components. 
This way, your server doesn't have to know which Mealz components are displayed on a page to figure out which calls to make.


The base url for this route is:
```
GET https://MEALZ_SSR_API_URL/API_VERSION/styles
```

Which will return data in the following format:

```json
{
  "links": [
    "https://unpkg.com/mealz-ds@2.0.0/mealz-ds.min.css",
    "https://unpkg.com/mealz-components@3.0.0/dist/catalog/catalog-home/catalog-home.css",
    "https://unpkg.com/mealz-components@3.0.0/dist/recipe-card/recipe-card.css",
    "https://unpkg.com/mealz-components@3.0.0/dist/recipe-card-cta/recipe-card-cta.css",
    "https://unpkg.com/mealz-components@3.0.0/dist/recipe-pricing/recipe-pricing.css",
    "https://unpkg.com/mealz-components@3.0.0/dist/like-button/like-button.css"
  ],
  "html": "<link rel=\"stylesheet\" href=\"https://unpkg.com/mealz-ds@2.0.0/mealz-ds.min.css\" /><link rel=\"stylesheet\" href=\"https://unpkg.com/mealz-components@3.0.0/dist/catalog/catalog-home/catalog-home.css\" /><link rel=\"stylesheet\" href=\"https://unpkg.com/mealz-components@3.0.0/dist/recipe-card/recipe-card.css\" /><link rel=\"stylesheet\" href=\"https://unpkg.com/mealz-components@3.0.0/dist/recipe-card-cta/recipe-card-cta.css\" /><link rel=\"stylesheet\" href=\"https://unpkg.com/mealz-components@3.0.0/dist/recipe-pricing/recipe-pricing.css\" /><link rel=\"stylesheet\" href=\"https://unpkg.com/mealz-components@3.0.0/dist/like-button/like-button.css\" />"
}
```

You can either directly inject the HTML tags from the `html` attribute into the `<head>` if your framework supports it, or loop through the links attribute to dynamically create and append each `<link>` tag.

## The performant way

You might not want to have all of our CSS on each and every page. In this case, we provide you with a more hands-on approach, where you can fetch only the CSS you need for a given component

All of our components use a base Design System for many of their subparts.
This means that one route will need to be called each and every time **there is at least one Mealz component on your page**:

```
GET https://MEALZ_SSR_API_URL/API_VERSION/styles/base
```

The following route will fetch all CSS **for displaying recipe-cards**:
```
GET https://MEALZ_SSR_API_URL/API_VERSION/styles/recipe-card
```

The following route will fetch all CSS **for displaying the catalog**:
```
GET https://MEALZ_SSR_API_URL/API_VERSION/styles/catalog
```
:::warning
  Since the catalog displays recipe-cards, **it contains the CSS for the recipe-cards as well**
:::

The following route will fetch all CSS **for displaying the [shopping assistant](shopping-assistant)**. It is not included in `/styles`:
```
GET https://MEALZ_SSR_API_URL/API_VERSION/styles/assistant
```

#### If you want to be even more specific:

The following route will fetch all CSS **for displaying the catalog's home page only**:
```
GET https://MEALZ_SSR_API_URL/API_VERSION/styles/catalog/catalog-home
```

The following route will fetch all CSS **for displaying the catalog's category page only**:
```
GET https://MEALZ_SSR_API_URL/API_VERSION/styles/catalog/catalog-category
```

The following route will fetch all CSS **for displaying the catalog's favorites page only**:
```
GET https://MEALZ_SSR_API_URL/API_VERSION/styles/catalog/catalog-favorites
```

The following route will fetch all CSS **for displaying the catalog's list page only**:
```
GET https://MEALZ_SSR_API_URL/API_VERSION/styles/catalog/catalog-list
```

The following route will fetch all CSS **for displaying the catalog's my-space page only**:
```
GET https://MEALZ_SSR_API_URL/API_VERSION/styles/catalog/my-space
```

:::info
  All styles routes that have the same naming convention as a component route are implied to contain **all stylesheets for included subcomponents**.
  
  For example, since the /catalog/catalog-home route displays recipe-cards, the route /styles/catalog/catalog-home **will contain the CSS for the recipe-cards as well**
:::

### Variant parameters

Some component endpoints accept a **variant** query parameter to select a display layout. See [display variants](./recipe-card#display-variants) for available layouts and parameter names. How new variants are introduced is covered in [Versioning process](../about-mealz/versioning-process). When you pass a variant on a component request, pass the **same parameter and value** on the matching `/styles/` request so you only load the CSS for the variant you render.

This rule applies to any component that supports variants. Today, only **recipe cards** do. The parameter name depends on the route: `variant` on `/recipe-card` and `/styles/recipe-card`, and `recipe_card_variant` on endpoints that embed recipe cards (catalog, planner, …) and their matching `/styles/…` routes.

Example for recipe card variant `2`:

```
GET https://MEALZ_SSR_API_URL/v3/recipe-card?variant=2
GET https://MEALZ_SSR_API_URL/v3/styles/recipe-card?variant=2

GET https://MEALZ_SSR_API_URL/v3/catalog?recipe_card_variant=2
GET https://MEALZ_SSR_API_URL/v3/styles/catalog?recipe_card_variant=2
```
