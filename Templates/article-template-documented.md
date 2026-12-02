---
title: ""
subtitle: ""

description: ""
summary: ""

date: YYYY-MM-DD
updated: YYYY-MM-DD

author: ""
lang: "en"

tags: []
categories: []
keywords: []

slug: ""
draft: true

canonical_url: ""
cover_image: ""

series: ""
aliases: []
---

<!--
PLATFORM CONVERSION NOTES

This is the canonical version of the article. Preserve this file as the
source of truth. When a publishing platform requires different metadata,
convert the publishing copy rather than changing the canonical metadata.

Jekyll
------
- `title` and `date` can be used directly.
- Convert publication status when represented in front matter:
    draft: true  -> published: false
    draft: false -> published: true
- `slug` may need to participate in or be converted to the site's
  permalink configuration.
- A site may use `layout: post`. Prefer defining this at the site level
  instead of adding it to the canonical article.
- Additional canonical fields can be retained as custom front-matter
  variables.

Hugo
----
- YAML front matter can be used.
- `title`, `description`, `date`, `draft`, and `aliases` correspond to
  Hugo front-matter concepts.
- `updated` should generally map to `lastmod`.
- Hugo can also recognize `modified` when resolving last-modification
  information.
- Site-specific/custom parameters may need to be placed under `params`.

Hexo
----
- YAML front matter can be used.
- `title`, `date`, `updated`, `tags`, `categories`, and `lang`
  correspond directly to Hexo fields.
- Convert publication status when necessary:
    draft: true  -> published: false
    draft: false -> published: true
- `summary` can become `excerpt` when an explicit excerpt is wanted.
- URL behavior may need to be represented through `permalink` or
  site-wide URL configuration rather than `slug`.

Eleventy
--------
- YAML front matter can be used.
- Canonical fields can exist as front-matter data.
- URL behavior is commonly controlled through `permalink`.
- Interpretation and display of fields depend on the site's
  configuration/templates.

Zola
----
- Map fields to the corresponding Zola page metadata when applicable.
- `title`, `description`, `date`, `updated`, `slug`, `draft`, and
  `aliases` have corresponding page concepts.
- Convert:
    author -> authors: [...]
- `tags` and `categories` should map to the taxonomies configured for
  the Zola site.
- `lang` represents the article language.
- `summary` has a corresponding page concept.

Pelican
-------
- IMPORTANT: Pelican's documented Markdown metadata format is not this
  YAML-front-matter format. Convert this metadata when creating the
  Pelican publishing copy.

  Canonical       Pelican
  ---------       -------
  title        -> Title
  date         -> Date
  updated      -> Modified
  tags         -> Tags
  categories   -> Category
  slug         -> Slug
  author       -> Author
  summary      -> Summary
  lang         -> Lang
  keywords     -> Keywords

- Pelican permits one category for an article, so multiple canonical
  categories require a publishing decision.

Astro
-----
- YAML front matter can be used.
- `title`, `description`, `tags`, and `author` can be represented as
  front-matter properties.
- The exact interpretation and validation of canonical fields depends
  upon the content schema used by the site.

Hashnode
--------
- For the documented GitHub-source style:
    title       -> title
    slug        -> slug
    tags        -> tags
    cover_image -> cover
- Tags may require conversion into Hashnode's expected representation.
- Other article information may be handled by Hashnode's publishing
  system rather than directly from these canonical fields.

DEV Community
-------------
- `title`         -> title
- `description`   -> description
- `tags`          -> tags
- `canonical_url` -> canonical_url
- `cover_image`   -> cover_image
- `series`        -> series
- Convert publication status:
    draft: true  -> published: false
    draft: false -> published: true
- DEV imposes its own rules on the representation and number of tags.

Micro.blog
----------
- Its Markdown importer recognizes:
    title
    date
    categories
    tags
    draft
- An explicit canonical URL/path may need to be represented as `url`.
- Imported tags and categories are mapped according to Micro.blog's
  category behavior.

GENERAL
-------
- Empty optional fields may be removed from a platform-specific
  publishing copy when they are not needed or recognized.
- Do not add platform-specific presentation/configuration properties,
  such as `layout`, `template`, `comments`, or rendering controls, to
  the canonical article unless there is an article-specific reason.
- Platform-specific conversion should not destroy information contained
  in the canonical source file.
-->

<!--
INTRODUCTION

Begin the article with one or more introductory paragraphs.

Do not use an `## Introduction` heading. The first heading after the
introduction should be the first substantive section of the article and
should use H2 (`##`).

The article title exists in front matter and is not repeated as an H1 (`#`)
in the canonical article body.
-->

[Introductory paragraph(s).]

<!--
HEADINGS

Use:
##    Major article sections
###   Subsections
####  Further subdivisions when genuinely necessary

Do not skip heading levels.

Avoid going deeper than H4 (`####`) unless there is a compelling reason.
-->

## First Major Section

[Article content.]

### Subsection

[Article content.]

<!--
CODE

Use fenced code blocks with triple backticks.

Specify the language whenever it is known so publishing platforms can
provide syntax highlighting.

Use inline code (`...`) for identifiers, commands, filenames, paths,
configuration values, and short code fragments.

Avoid platform-specific code-block extensions in the canonical article.
-->

<!-- Example:

```java
public class Example {
    // Example code.
}
```

-->

<!--
IMAGES

Use standard Markdown image syntax and provide meaningful alt text.

Prefer portable Markdown over platform-specific image syntax or raw HTML.

Keep presentation details such as sizing and alignment out of the canonical
article.

Use the standardized article-asset path convention described in the
repository conventions.
-->

<!-- Example:

![Meaningful description of the image](../assets/article-slug/example.png)

-->

<!--
IMAGE CAPTIONS

Captions are optional.

When needed, place an italicized caption immediately below the image.

Example:

![Meaningful alt text](../assets/article-slug/example.png)

*Figure 1: Description of the image.*

Number figures sequentially within the article when figure numbers are
useful.

Keep the caption separate from the image's alt text.
-->

<!--
LINKS

Use standard Markdown links with descriptive link text.

External:
[Descriptive text](https://example.com/)

Within this article:
[Descriptive text](#section-name)

Another canonical article:
[Article title](relative/path/to/article.md)

Prefer relative `.md` links when linking between canonical articles. A
publishing process can convert these to the destination platform's article
URLs.

Keep headings reasonably simple so automatically generated heading anchors
remain portable.

Avoid manually inserted HTML anchors and platform-specific link syntax.
-->

<!--
QUOTATIONS

Use standard Markdown blockquotes (`>`) for substantial quoted material.

Use ordinary quotation marks for short quotations incorporated into prose.

Keep attribution/citation separate from the quoted block.

Do not use blockquotes merely for visual emphasis.

Avoid platform-specific quotation or callout syntax.
-->

<!-- Example:

> Quoted material.

— Author, *Source* [citation]

-->

<!--
CITATIONS, REFERENCES, AND FOOTNOTES

For ordinary sourcing, prefer descriptive inline Markdown links.

For research-heavy articles, optionally include a `## References` section
near the end of the article.

Use footnotes for supplementary information that would interrupt the main
prose rather than as the default citation mechanism.

Footnote syntax when appropriate:

Some text requiring an additional note.[^1]

[^1]: Additional information.

Because footnotes are not part of core CommonMark, do not make an article's
basic comprehensibility depend upon footnote rendering.
-->

<!--
LISTS AND TABLES

Use `-` for unordered lists.

Use sequential numbering (`1.`, `2.`, `3.`, etc.) for ordered lists.

Indent nested lists consistently.

Use task lists only when the article genuinely contains a checklist.

Tables are permitted when information is genuinely tabular. Use standard
Markdown pipe-table syntax with a header row.

Keep table cells relatively simple.

Do not use tables for page layout or put large blocks of prose/code inside
table cells.

A publishing target with different Markdown table support may require
conversion.
-->

<!--
EMPHASIS AND INLINE FORMATTING

Use:
**bold** for strong emphasis.
*italic* for emphasis.
***bold and italic*** when both are genuinely required.
`inline code` for code, identifiers, commands, filenames, paths, and similar
technical literals.
~~strikethrough~~ only when showing the deletion is meaningful.

Prefer asterisks rather than underscores for emphasis so the canonical
Markdown remains stylistically consistent.

Do not use emphasis as a substitute for proper heading structure.
-->

<!--
THEMATIC BREAKS

Do not routinely use horizontal rules to divide article sections. Use the
heading hierarchy for structural divisions.

A thematic break may be used when the content genuinely contains a change
in scene, subject, or train of thought that does not warrant a new heading.
-->

<!--
CALLOUTS

When a short callout is useful, use ordinary Markdown with one of these
standard labels:

**Note:** Supplemental information.

**Tip:** Useful practical advice.

**Important:** Particularly significant information.

**Warning:** Information requiring caution.

Avoid platform-specific callout/admonition syntax in the canonical article.

Use callouts sparingly. If the content requires substantial discussion,
prefer a normal subsection.
-->

<!--
TABLE OF CONTENTS

Do not include a manually maintained table of contents by default.

Prefer allowing the publishing platform to generate one from the article's
heading hierarchy.

A manual table of contents may be used for an unusually long or complex
article when it provides substantial navigational value.
-->

<!--
ARTICLE RELATIONSHIPS AND NAVIGATION

Do not manually maintain Previous/Next navigation or a standard Related
Articles section in the canonical article.

Use the `series` front-matter field when an article belongs to an intentional
series or collection.

Allow the publishing platform to generate navigation and related-article
recommendations when possible.

Links to other articles may still be included naturally within the prose.

A `## Further Reading` section may be included when the recommendations are
part of the article's content rather than site navigation.
-->

<!--
ACCESSIBILITY

Provide meaningful alt text for informative images.

Do not rely solely on images or color to communicate essential information.

Use headings according to document structure rather than appearance.

Use descriptive link text rather than phrases such as "click here."

Give tables meaningful column headings.

Expand unfamiliar abbreviations or acronyms on first use when appropriate.
-->

<!--
MARKDOWN COMPATIBILITY

Canonical articles use a conservative subset of GitHub Flavored Markdown
(GFM), favoring constructs that are also standard CommonMark wherever
practical.

Normal use:
- ATX headings (`##`, `###`, `####`)
- Paragraphs
- Bold and italic emphasis
- Inline code
- Fenced code blocks
- Blockquotes
- Ordered and unordered lists
- Standard links
- Standard images

Allowed when appropriate:
- Tables
- Strikethrough
- Task lists
- Footnotes, subject to the separate footnote convention

Avoid platform-specific syntax in the canonical article, including:
- Raw HTML
- GitHub-specific callouts
- Jekyll Liquid
- Hugo shortcodes
- MDX/components
- Platform-specific embeds
- Custom Markdown attributes/directives

If a publishing platform requires special syntax, add it during conversion
rather than changing the canonical source.
-->

## Final Substantive Section

[Article content.]

<!--
CONCLUSION

End the article with concluding prose when appropriate.

A conclusion does not have to use a `## Conclusion` heading. Prefer a
descriptive H2 (`##`) heading when a more meaningful final section title
exists.

Use `## Conclusion` when it is the most natural choice.

Very short articles do not require a separate concluding section.
-->

[Concluding prose, if appropriate.]

<!-- Optional back matter follows. Remove sections that the article does not need. -->

<!--
## Further Reading

- [Descriptive resource or article title](URL-or-relative-path)
-->

<!--
## References

1. Author, *Title*. Publisher, Year. URL
2. Organization, *Documentation Title*. URL
-->
