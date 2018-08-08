The "short description" is the opening sentence or two of a CSS property reference page. It gives a very short overview of the property.

It follows a reasonably consistent pattern:

> The **`foo`** [CSS](https://developer.mozilla.org/CSS) property is... It is related to the [`bar`](https://developer.mozilla.org/docs/Web/CSS/bar) property...

For example:

> The **`box-shadow`** [CSS](https://developer.mozilla.org/CSS) property is used to add shadow effects around an element's frame. You can specify multiple effects separated by commas if you wish to do so. A box shadow is described by X and Y offsets relative to the element, blur and spread radii, and color.

> The **`margin`** [CSS](https://developer.mozilla.org/CSS) property sets the margin area on all four sides of an element. It is a shorthand for setting all individual margins at once: [`margin-top`](https://developer.mozilla.org/docs/Web/CSS/margin-top), [`margin-right`](https://developer.mozilla.org/docs/Web/CSS/margin-right), [`margin-bottom`](https://developer.mozilla.org/docs/Web/CSS/margin-bottom), and [`margin-left`](https://developer.mozilla.org/docs/Web/CSS/margin-left).

Currently the short description is just part of the Wiki document for the property. It's been proposed (e.g. https://github.com/mdn/data/issues/199) to include the short description in the JSON data structures in the [mdn/data](https://github.com/mdn/data/) GitHub repository.

The rationale for doing this is that it makes it much easier for external tools to embed the short description. For example, an editor like VSCode could fetch the short description and display it in a contextual popup along with other useful information like browser compatibility. External tools can (and do) do this already by scraping the Wiki, but this is quite unreliable.

This document considers how we might go about presenting the short description in mdn/data, and what the issues with doing this might be.

It's split into two parts:

* **Proposal**: this describes what we are proposing to do.

* **Plan**: this describes at a high level which tasks are involved, and steps towards estimates for them.

## Proposal

This section describes what we are planning to do. It's split into two sections:

* **Presenting short descriptions**: this describes the proposed format of short descriptions in mdn/data. This is most likely to be of  interest to potential users of the data.

* **Populating short descriptions**: this describes how we will get the short descriptions into mdn/data and how we will keep it up to date. This is most likely to be of interest to the MDN team who have to implement and maintain this feature.

### Presenting short descriptions

The mdn/data repository describes CSS properties in a [properties.json](https://github.com/mdn/data/blob/master/css/properties.json) file. Each entry contains data about a single CSS property, including its specification status and formal syntax. Here's the entry for `box-shadow`:

```
"box-shadow": {
  "syntax": "none | <shadow>#",
  "media": "visual",
  "inherited": false,
  "animationType": "shadowList",
  "percentages": "no",
  "groups": [
    "CSS Backgrounds and Borders"
  ],
  "initial": "none",
  "appliesto": "allElements",
  "computed": "absoluteLengthsSpecifiedColorAsSpecified",
  "order": "uniqueOrder",
  "alsoAppliesTo": [
    "::first-letter"
  ],
  "status": "standard"
}
```

This data is currently used both in MDN pages and in external tools such as [css-tree](https://www.npmjs.com/package/css-tree).

The suggestion is to add the short description into this JSON structure:

```
"box-shadow": {
  "syntax": "none | <shadow>#",
  "media": "visual",
  "inherited": false,
  "animationType": "shadowList",
  "percentages": "no",
  "groups": [
    "CSS Backgrounds and Borders"
  ],
  "initial": "none",
  "appliesto": "allElements",
  "computed": "absoluteLengthsSpecifiedColorAsSpecified",
  "order": "uniqueOrder",
  "alsoAppliesTo": [
    "::first-letter"
  ],
  "status": "standard",
  "shortDescription": "The box-shadow CSS property is used to add shadow effects around an element's frame. You can specify multiple effects separated by commas if you wish to do so. A box shadow is described by X and Y offsets relative to the element, blur and spread radii, and color."
}
```

#### Format

For the initial version we will use HTML, allowing only `<a>`, `<code>`, and `<strong>` tags.

Looking through some short descriptions, I think this will be rich enough.

For notes in browser-compat-data, we use [HTML, restricted to `<a>` and `<code>` elements](https://github.com/mdn/browser-compat-data/blob/master/schemas/compat-data-schema.md#notes), and it has worked quite well.

#### Length

The short description will be limited to 120 characters (preferably) or 180 characters (absolutely). This limit applies to the rendered length, not the length of the raw HTML.

The reason for choosing these numbers is that this is what VSCode would like to see here. We should have some limits, and these seem like reasonable ones.

### Populating short descriptions

We'll take the short description content from the MDN pages themselves. The MDN platform provides a [`$json` parameter that enables a client to access a page as a JSON object](https://developer.mozilla.org/en-US/docs/MDN/Contribute/Tools/Document_parameters#Document_metadata_resources). This object has a `summary` property, and it is this that we will use for the short description.

In a little more detail, the proposal is to write a script that works like this:

1. For each entry in the `properties.json` file in mdn/data:

    a) Get the corresponding MDN page as a JSON object using the `$json` parameter (e.g. https://developer.mozilla.org/en-US/docs/Web/CSS/margin$json)
    
    b) From this object, get the `summary` property, sanitize it to ensure it only contains the allowed elements and check that it's the correct length.
    
    c) If the result is different from the current value of `shortDescription` in `properties.json`, then add it to a changelist.

2. Open a PR against mdn/data containing the changelist.

Whenever we make a new release of mdn/data we will run this script, check the resulting PR, and if it looks good, merge it.

We considered an alternative approach, of simply moving the short description content out of the Wiki and into mdn/data, but rejected it for a few reasons. For background, see [this Discourse thread](https://discourse.mozilla.org/t/proposal-including-css-short-descriptions-in-mdn-data/30500/).

There are a few implications of the chosen approach:

* We will only provide short descriptions in en-US, at least for the time being.

* We will need to make sure that the content returned by `$json.summary` is in good shape. The rules for deriving the summary can be quite complex (summarised [here](https://discourse.mozilla.org/t/proposal-including-css-short-descriptions-in-mdn-data/30500/13)) but at least it's clear that if the `seoSummary` class is used in the page, the result is clear. So we should make sure that `seoSummary` is consistently used in pages and that it contains good content.

* There will be an ongoing burden of running the script and fixing any problems when making a release, especially since we have no way to validate changes to the summary beforehand - that is, if someone changes the Wiki pages to have bad summaries, we will probably only discover this when we try to make a release. Then we'll have to go back and fix the Wiki content before trying again.
