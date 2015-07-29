# Languages with CSS-like syntax and rules

Presented as an incomplete list, with my observations about their similarity and difference to CSS.

## Cascading Attribute Sheets
Tab's [Cascading Attribute Sheets proposal](https://lists.w3.org/Archives/Public/public-webapps/2012JulSep/0508.html)

Also a [blog entry](http://www.xanthir.com/blog/b4K_0).

### Special syntax
Not much different to CSS:
> The basic grammar of CAS is identical to CSS. Your attribute sheet contains rules,
> composed of selectors, curly braces, and declarations

Selectors are CSS selectors. Keys consist of "any attribute name"; values all have the same form: `<string> | <number> | <dimension> | <ident> | <hash> | <special-values>`, where `special-values` are one of `!on`, `!off`, or `!initial`. Specificity rules are respected. Additionally, allowing CSS Conditionals has been proposed.

### Example
    video {
      preload: metadata;
    }
    #content video {
      preload: auto;
    }

### Notes
- Not currently implemented anywhere.
- Suggested that this is run once per element (i.e. when they are inserted into the DOM) rather than re-evaluated whenever the DOM is mutated, due to dependency loops.

## CartoCSS
[CartoCSS](https://www.mapbox.com/tilemill/docs/manual/carto/), discussed in the NYC F2F

## Ulysses Style Sheets
[Ulysses Style Sheets](http://www.ulyssesapp.com/styles/ulss-reference/artists.html)

## Metapolator Cascading Properties Sheets
[Metapolator Cascading Properties Sheets](https://github.com/metapolator/metapolator/wiki/cascading-properties-sheets)

## SVG / CSS
> SVG’s flavor of CSS could be considered one such language

## Text editor themes
Many text editors use a CSS-like syntax for styling themes, e.g. http://wiki.macrabbit.com/SyntaxThemes/

## Cascading Tree Sheets
[Cascading Tree Sheets](http://edwardbenson.com/papers/www2013-cascading-tree-sheets.pdf), research project

# STTS
Daniel’s ancient [STTS proposal](http://www.w3.org/TR/NOTE-STTS3)

# Other
> I’ve been in the middle of several discussions about more such languages
> (both in the industry/standards world, as well as in academia),
> though not all have produced something I can publicly link to.

# Clink
[Clink](http://people.opera.com/howcome/2000/css3/clink-nov-6.html)