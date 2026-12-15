---
sidebar_position: 8
---

# Sponsored campaigns (Mealz for Brands)

Mealz for Brands lets brands promote their products and recipes inside the Mealz experience of a retailer. This page explains what a sponsored campaign is, how sponsored content is displayed in the Mealz components, and what information shoppers can get about each ad.

## Campaign types

### Sponsored recipes

A sponsored recipe campaign promotes recipes that use the brand's products. It includes:

- **Priority products:** each recipe of the campaign returns at least one of the brand's products first.
- **Brand logo and banner:** these recipes show the brand's logo on the recipe card, and a sponsor banner in the recipe details. The logo is displayed *because* the recipe returns a product of the brand, not the other way around.
- **A dedicated category:** at least one recipe category on the catalog home page, placed at the top of the list, contains only recipes of the campaign.

### Sponsored products

A sponsored product campaign gives priority to some of the brand's products across the whole recipe catalog of the retailer. When a recipe needs an ingredient that one of these products matches, Mealz returns the sponsored product first.

Nothing else changes: recipes do not show the brand's logo, and the catalog layout stays the same.

### How to recognize a campaign

| What you see on a recipe | Campaign |
|---|---|
| A product marked "Sponsored", and the brand's logo on the recipe | Sponsored recipe |
| A product marked "Sponsored", and no logo on the recipe | Sponsored product |
| No product marked "Sponsored" | No campaign applies to this recipe |

The Mealz team sets up campaigns. Your integration does not change: sponsored content is rendered by the same components as the rest of Mealz.

## Sponsored badge

By default, every product given priority by a campaign displays a **"Sponsored"** badge on its card. This applies to both campaign types: the brand's products prioritized in a sponsored recipe show the badge too.

![Product card with the Sponsored badge](https://storage.googleapis.com/assets.miam.tech/kmm_documentation/web/examples/productCardWithSponsored.png "Product card with the Sponsored badge")

The badge is displayed wherever Mealz shows products:

- the product list of the recipe details;
- the product replacement list, when a shopper swaps a product.

## Advertising disclosure pop-up

You can ask Mealz to make the badge clickable, so that it opens a pop-up naming the advertiser and the funder of the ad, for example to meet advertising transparency rules such as the European Digital Services Act. This pop-up is controlled by the `sponsoredBadgeModal` [feature flag](../customization/feature-flags).

![Advertising disclosure pop-up](https://storage.googleapis.com/assets.miam.tech/kmm_documentation/web/examples/sponsoredPopup.png "Advertising disclosure pop-up")

The badge stays non-clickable for campaigns that do not name both an advertiser and a funder.

## Related pages

- [Feature flags](../customization/feature-flags): enabling the pop-up for your website
- [Recipe cards](./recipe-cards): where recipes appear
