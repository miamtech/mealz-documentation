---
sidebar_position: 3
---

import ImageWithCaption from '@site/src/components/ImageWithCaption';
import ImageSideBySide from '@site/src/components/ImageSideBySide';

# Recipe card

## Overview

The recipe card is the base of Mealz' whole experience. This card fetches and shows a recipe based on the items that are displayed around it (see [here](../about-mealz/how-recommendations-work) to see how the process of fetching the best recipe works).

The primary CTA on the card is the "Basket icon" button. When clicked, Mealz's drawer opens and shows the recipe's details. Clicking on the picture or title has the same effect.

Finally, by clicking on the heart icon the user can add the recipe to Mealz's favorite recipes list. This icon only appears if the user is connected.

<ImageWithCaption
url="https://storage.googleapis.com/assets.miam.tech/kmm_documentation/web/v3/examples/recipeCard.png"
alt="Recipe card"
caption="Recipe card"
imageMaxHeight="500px"
/>
<br/>

The base url for the recipe-card is the following:
```
GET https://MEALZ_SSR_API_URL/API_VERSION/recipe-card
```

- Parameters :

  - `surrounding_products_ids: string[]`:
  **_(Mandatory if no `recipe_id` provided)_** an array of productIds around the place where you want to put the recipe card, the goal is to find a recipe matching the products
  _eg: if the recipe is surrounded by milk, we want to show a recipe that needs milk_

  - `recipe_id: string`:
  **_(Mandatory if no `surrounding_products_ids` provided)_** load a recipe from its id

  - `store_id: string`:
  **_(Recommended)_** We need your store ID to display the price of the recipe, so ideally it should be passed if the user has chosen a store

  - `variant: number = 1`:
  **_(Optional)_** Select the variant for the display of the card. Default is 1, available values are 1, 2 and 3 (see below for examples).

  - `orientation: 'vertical' | 'horizontal' = 'vertical'`:
  **_(Optional)_** Select the orientation for the display of the card (see below for examples)

  - `current_products_ids: string[]`:
  **_(Optional)_** takes an array of product ids with a high priority on the suggestion. Does not have any effect if not paired with surrounding_products_ids

  - `serves: number`
  **_(Optional)_** Override the default number of guests set for the recipe

  - `allow_default: boolean = true` 🆕:
  **_(Optional)_** When `true` (default), if no recipe suggestion is found for the given context, a generic "Discover our catalog" redirect card is rendered instead of returning nothing. Set to `false` to suppress this fallback behavior.

> Displaying a fixed recipe can be tempting if you want to have control on the content appearing on your website, but it also means that the users will always see the same recipes at the same places and may not stay interested, while our algorithm has some random elements to it that makes the content vary between sessions, giving the user more inspiration.

### Example :

:::warning
Do not forget the [mandatory HTTP headers](./pre-rendered-components#http-request-headers)
:::

A recipe contextualized with surrounding products **_(Recommended)_**:

```
GET https://MEALZ_SSR_API_URL/API_VERSION/recipe-card?surrounding_products_ids=["123456","234567"]&store_id=1234&serves=4&variant=3&orientation=horizontal
```

A fixed recipe:

```
GET https://MEALZ_SSR_API_URL/API_VERSION/recipe-card?recipe_id=12345&store_id=1234&serves=4&variant=3&orientation=horizontal
```

### Display variants

:::note New in V3
Variants were renumbered in V3: the old variant 2 was removed, old variant 3 is now variant 2, and old variant 4 is now variant 3.

Recipe cards that are drinks now display a **drink badge** automatically.

When no recipe suggestion is available for a shelf position, a generic "Discover our catalog" redirect card is rendered by default. See the `allow_default` parameter to opt out.
:::

**Variant 1 (default):**

<ImageSideBySide
firstUrl="https://storage.googleapis.com/assets.miam.tech/kmm_documentation/web/v3/examples/CardVariant1.png"
firstAlt="Recipe card variant 1 Vertical"
firstCaption="Vertical"
secondUrl="https://storage.googleapis.com/assets.miam.tech/kmm_documentation/web/v3/examples/CardVariant1Horizontal.png"
secondAlt="Recipe card variant 1 Horizontal"
secondCaption="Horizontal"
maxHeight="600px"
/>
<br/>

**Variant 2** — like button in the footer instead of the top-right corner:

<ImageSideBySide
firstUrl="https://storage.googleapis.com/assets.miam.tech/kmm_documentation/web/v3/examples/CardVariant2.png"
firstAlt="Recipe card variant 2 Vertical"
firstCaption="Vertical"
secondUrl="https://storage.googleapis.com/assets.miam.tech/kmm_documentation/web/v3/examples/CardVariant2Horizontal.png"
secondAlt="Recipe card variant 2 Horizontal"
secondCaption="Horizontal"
maxHeight="600px"
/>
<br/>

**Variant 3** — intended for the history drawer:

<ImageWithCaption
url="https://storage.googleapis.com/assets.miam.tech/kmm_documentation/web/v3/examples/CardVariant3.png"
alt="Recipe card variant 3"
caption="Recipe card variant 3"
imageMaxHeight="500px"
/>
<br/>

:::warning
In horizontal layouts, the bottom section of the vertical card moves to the right; variant 3 has no bottom section, thus variant 3 does not have a horizontal layout.
:::



### I18n
The customizable text contents for this component are the following:

```json
{
  "RECIPE_PRICING": {
    "PER_GUESTS": "/pers."
  },
  "RECIPE_CARD_CTA": {
    "IN_BASKET_ICON_ALT": "See the products currently in basket",
    "NOT_IN_BASKET_ICON_ALT": "See the products"
  },
  "RECIPE_PROMOTION_BADGE": {
    "TEXT": "On sale"
  },
  "RECIPE_CARD_GENERIC": {
    "TITLE": "Need inspiration?",
    "CTA": "Discover our recipes"
  }
}
```

See [Internationalisation](/docs/web_ssr/customization/internationalization) for more information on how to configure a custom I18n file to override our base texts with your own.

## Fetching multiple recipe cards at once

For performance purposes, we have created another route for the recipe-cards that you can call to fetch multiple cards at once. Like the single card route, each card is either suggested from the surrounding products ids or imposed with a recipe id, and both kinds can be mixed in one call: a whole shelf takes a single request.

The base url for the multiple recipe cards route is the following:
```
POST https://MEALZ_SSR_API_URL/API_VERSION/recipe-card/multiple
```

- Query parameters :
  - `store_id: string`:
  **_(Recommended)_** We need your store ID to display the price of the recipe, so ideally it should be passed if the user has chosen a store

  - `variant: number = 1`:
  **_(Optional)_** Select the variant for the display of the card. Default is 1, available values are 1, 2 and 3 (see the single card route above for variant examples).

  - `orientation: 'vertical' | 'horizontal' = 'vertical'`:
  **_(Optional)_** Select the orientation for the display of the card (see above for examples)

  - `serves: number`
  **_(Optional)_** Override the default number of guests set for the recipe

  - `allow_default: boolean = true`:
  **_(Optional)_** Same as the single card route: when `true` (default), a position without a recipe gets a generic "Discover our catalog" redirect card. Set to `false` to suppress this fallback.

- Body :

:::important
  This request is a POST, because the contexts are a little too complex to pass via queryParams, and as such it is more practical to pass them via the body.
:::

The expected format for the body is as follow

```json
{
  "contexts": [
    {
      "productIds": ["productId1", "productId2"],
      "position": 0
    },
    {
      "recipeId": "recipeId1",
      "position": 1
    },
    ...
    {
      "productIds": ["productIdX", "productIdY"],
      "position": n
    }
  ],
  "categoryId": "categoryId1",
  "keyword": "optional search keyword"
}
```

- `contexts: object[]` **_(Mandatory)_**: an array of contexts, each used to fetch 1 recipe: a position with either productIds (suggested recipe) or a recipeId (imposed recipe)
  - `productIds: string[]` **_(Mandatory if no `recipeId` provided)_**: the equivalent of `surrounding_products_ids` for the single recipe-card route: ids of the products (in your database) between which you will insert the corresponding recipe-card
  - `recipeId: string` 🆕 **_(Mandatory if no `productIds` provided)_**: the equivalent of `recipe_id` for the single recipe-card route: the recipe displayed at this position, whatever the surrounding products
  - `position: number` **_(Mandatory)_**: a unique identifier that helps match each recipe card with its corresponding position in your display
- `categoryId: string` **_(Optional)_**: category ID to filter suggested recipes by a specific category
- `keyword: string` **_(Optional)_**: search keyword to filter suggested recipes by specific terms

:::warning
  A context takes either `productIds` or `recipeId`, never both: a context with a non-empty `productIds` and a `recipeId` makes the whole request fail with a `400`.
  An imposed recipe that cannot be loaded is handled like a position without a suggestion (generic redirect card, see `allow_default`).
:::

:::note

 This value (`position`) serves two purposes:
  - It helps maintain the order of cards when they're returned to you
  - It allows you to map each returned HTML card to its correct location in your interface

  You can use sequential numbers (0, 1, 2, 3...) or non-sequential values that correspond to positions in your product grid (e.g., 4, 8, 11 if > these are the actual positions among other products).

  The value you provide will be returned unchanged with each card's HTML, allowing you to easily identify where each card should be placed in your interface.

:::

:::warning
  Because the body is in JSON format, this route needs to be called with a `'Content-Type': 'application/json'` header, in addition to the usual headers needed fo all API requests
:::

For example, instead of calling:
```
GET https://MEALZ_SSR_API_URL/API_VERSION/recipe-card?surrounding_products_ids=["id1","id2"]
GET https://MEALZ_SSR_API_URL/API_VERSION/recipe-card?surrounding_products_ids=["id3","id4"]
GET https://MEALZ_SSR_API_URL/API_VERSION/recipe-card?recipe_id=recipeId1
```
You can call:
```
POST https://MEALZ_SSR_API_URL/API_VERSION/recipe-card/multiple
body: "{
  "contexts": [
    {
      "productIds": ["id1", "id2"],
      "position": 0
    },
    {
      "productIds": ["id3", "id4"],
      "position": 1
    },
    {
      "recipeId": "recipeId1",
      "position": 2
    },
  ]
}"
```

Unlike all other routes, this route returns a JSON object and not a HTML string. The response format is as follow:

```json
{
  "data": [
    {
      "html": "<...>",
      "position": 0
    },
    {
      "html": "<...>",
      "position": 1
    },
    ...
    {
      "html": "<...>",
      "position": n
    }
  ]
}
```

In the `data` array, each element will have an attribute `html`, containing the same HTML as would be contained in the single recipe-card route, and an attribute `position`, with the same value as the `position` of the context that was used to generate the card, so you can easily know where to insert each card in your page.

:::info
  The cards will be returned sorted by ascending position, and not necessarily in the order the contexts were passed.
:::

Here is an example of request:
```
curl --location 'https://ssr-api-uat.mealz.ai/v3/recipe-card/multiple?store_id=#STORE_ID' \
--header 'authorization: user_id #USER_ID' \
--header 'language-id: fr' \
--header 'supplier-token: #SUPPLIER_TOKEN' \
--header 'session-id: #SESSION_ID' \
--header 'Content-Type: application/json' \
--data '{
    "contexts": [
        {
            "position": 0,
            "productIds": ["#PRODUCT_ID_1", "#PRODUCT_ID_2"]
        },
        {
            "position": 1,
            "productIds": ["#PRODUCT_ID_3", "#PRODUCT_ID_4"]
        },
        {
            "position": 2,
            "productIds": ["#PRODUCT_ID_5", "#PRODUCT_ID_6"]
        },
        {
            "position": 3,
            "productIds": ["#PRODUCT_ID_7", "#PRODUCT_ID_8"]
        }
    ],
    "categoryId": "categoryId1",
    "keyword": "optional search keyword"
}'

// RESPONSE

{
  "data": [
    {
      "html": "<...>",
      "position": 0
    },
    {
      "html": "<...>",
      "position": 1
    },
    {
      "html": "<...>",
      "position": 2
    },
    {
      "html": "<...>",
      "position": 3
    }
  ]
}
```

And an example of result:
![Multiple cards in shelf](https://storage.googleapis.com/assets.miam.tech/kmm_documentation/web/explanations/multiple-cards-in-shelf.png "Multiple cards in shelf")

