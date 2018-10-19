The "short description" is the opening sentence or two of a CSS property reference page. It gives a very short overview of the property. It's also known as a summary.

It follows a reasonably consistent pattern:

> The **`foo`** [CSS](https://developer.mozilla.org/CSS) property is... It is related to the [`bar`](https://developer.mozilla.org/docs/Web/CSS/bar) property...

For example:

> The **`box-shadow`** [CSS](https://developer.mozilla.org/CSS) property is used to add shadow effects around an element's frame. You can specify multiple effects separated by commas if you wish to do so. A box shadow is described by X and Y offsets relative to the element, blur and spread radii, and color.

> The **`margin`** [CSS](https://developer.mozilla.org/CSS) property sets the margin area on all four sides of an element. It is a shorthand for setting all individual margins at once: [`margin-top`](https://developer.mozilla.org/docs/Web/CSS/margin-top), [`margin-right`](https://developer.mozilla.org/docs/Web/CSS/margin-right), [`margin-bottom`](https://developer.mozilla.org/docs/Web/CSS/margin-bottom), and [`margin-left`](https://developer.mozilla.org/docs/Web/CSS/margin-left).

Currently the short description is just part of the Wiki document for the property. It's been proposed (e.g. https://github.com/mdn/data/issues/199) to include the short description in the JSON data structures in the [mdn/data](https://github.com/mdn/data/) GitHub repository.

The rationale for doing this is that it makes it much easier for external tools to embed the short description. For example, an editor like VSCode could fetch the short description and display it in a contextual popup along with other useful information like browser compatibility. External tools can (and do) do this already by scraping the Wiki, but this is quite unreliable.

This document considers how we might go about presenting the short description in mdn/data, and what the issues with doing this might be.

## Proposal

This section describes what we are planning to do. It's split into two sections:

* **Presenting short descriptions**: this describes the proposed format of short descriptions in mdn/data. This is most likely to be of interest to potential users of the data.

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
  "shortDescription": "The <code>box-shadow</code> CSS property is used to add shadow effects around an element's frame. You can specify multiple effects separated by commas if you wish to do so. A box shadow is described by X and Y offsets relative to the element, blur and spread radii, and color."
}
```

#### Format, length, and content

Short descriptions will be consistent with the following guidelines:

* Short descriptions may be formatted with only the HTML tags `<a>`, `<code>`, `<em>`, and `<strong>`.
* `<a>` tags may use only on the `href` attribute pointing to absolute URLs.
* Short descriptions must not exceed 180 displayed (rendered) characters. Optimally, they should be 100 to 120 characters.
* The first sentence should be no more than 150 displayed characters.
* Short descriptions text should stand alone (e.g., it should not refer to text, images, or other content outside the short description).
* Short descriptions must not mention support or standards status.
* Short descriptions should mention relevant keywords and topic areas (e.g., a property that affects layout should mention the word "layout" and perhaps the model in which it applies, such as "grid").
* Short descriptions should avoid the use of words like "specifies", "defines", or "determines" when the word "sets" is just as good and results in no loss of meaning.

* Short descriptions should describe, in the active voice, what a CSS property does. "The `some-property` CSS property sets the …" is a good pattern for starting a short description.
* Short descriptions should contain the name of the CSS property and the phrase "CSS property".
* Short descriptions should use the word "shorthand" if the property is a shorthand.

See https://github.com/mdn/data/issues/261 for details on how these guidelines were created.


### Populating short descriptions

#### Initial work

* Add short descriptions to the JSON schema and document the change to the schema.
* Write a script to validate some text against the guidelines above (where practical). This is a precursor to a proper short description linter.
* Revise MDN page summaries to be suitable as short descriptions according to the guidelines above, add them to the JSON data, and submit them as PRs to be reviewed incrementally (revising the guidelines as needed).

See https://github.com/mdn/data/issues/261#issuecomment-416998882 for more about this work plan.

#### Ongoing maintenance

We'll take the short description content from the MDN pages themselves. The MDN platform provides a [`$json` parameter that enables a client to access a page as a JSON object](https://developer.mozilla.org/en-US/docs/MDN/Contribute/Tools/Document_parameters#Document_metadata_resources). This object has a `summary` property, and it is this that we will use for the short description.

In a little more detail, the proposal is to write a script that works like this:

1. For each entry in the `properties.json` file in mdn/data:

    a) Get the corresponding MDN page as a JSON object using the `$json` parameter (e.g. https://developer.mozilla.org/en-US/docs/Web/CSS/margin$json)
    
    b) From this object, get the `summary` property, sanitize it to ensure it only contains the allowed elements and check that it's the correct length.
    
    c) If the result is different from the current value of `shortDescription` in `properties.json`, then add it to a changelist.

2. Open a PR against mdn/data containing the changelist.

Whenever we make a new release of mdn/data we will run this script, check the resulting PR, and if it looks good, merge it.

We considered an alternative approach, of simply moving the short description content out of the Wiki and into mdn/data, but rejected it for a few reasons. For background, see [this Discourse thread](https://discourse.mozilla.org/t/proposal-including-css-short-descriptions-in-mdn-data/30500/).

There are a few implications of this approach:

* We will only provide short descriptions in en-US, at least for the time being.

* We will need to make sure that the content returned by `$json.summary` is in good shape. The rules for deriving the summary can be quite complex (summarised [here](https://discourse.mozilla.org/t/proposal-including-css-short-descriptions-in-mdn-data/30500/13)) but at least it's clear that if the `seoSummary` class is used in the page, the result is clear. So we should make sure that `seoSummary` is consistently used in pages and that it contains good content.

* There will be an ongoing burden of running the script and fixing any problems when making a release, especially since we have no way to validate changes to the summary beforehand - that is, if someone changes the Wiki pages to have bad summaries, we will probably only discover this when we try to make a release. Then we'll have to go back and fix the Wiki content before trying again.
