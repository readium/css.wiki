## Injection

**In order to scope authors’ styles and provide a reliable context, we’ll use web views (apps) and possibly an `iframe` (web apps).** Indeed, it kind of behaves like a nested window in the browser e.g. `height: 100vh` is 100% of the web view’s and `iframe`’s height.

**[Web components (and the Shadow DOM)](https://developers.google.com/web/fundamentals/getting-started/primers/shadowdom) could be seen as another option for the web version long-term but it currently needs polyfilling.**

What’s interesting in shadow DOM is the CSS scoping (+ you can create custom elements like `<book-page>`, `<book-header>`, etc.), but it doesn’t provide a security boundary like `iframe`.

Other options e.g. **injecting in a `<div>` or a custom xml element are a no-no since it would create cascade and inheritance issues in CSS.**

## Pagination

A cross-platform solution should make it a lot easier to manage, which means **[CSS multicolumns](https://www.w3.org/TR/css3-multicol/) are currently the solidest option.**

[It’s been available in all major browsers for a long time](http://caniuse.com/#feat=multicolumn), it’s one of the first modern spec providing responsive options (e.g. columns adapt to the space available or the font-size automatically) and it’s been already tried and tested–once again, it provides CSS authors with some kind of “reliability.”

On the other hand, there is quite a significant amount of issues…

- [`box-shadow` and `outline` are problematic](https://bugs.webkit.org/show_bug.cgi?id=14137);
- fragmentation support is lacking (`break-after|before|inside`);
- `margin-top` may be an issue in some cases;
- [computated values for `height` and/or `width` may be incorrect](http://caniuse.com/#feat=multicolumn) in some cases (rounding);
- tables, especially with vertical padding, can become a huge issue;
- it is currently an hostile environment for the latest layout specs (i.e. flexbox and grid), with quite a lot of bugs we’ll have to document and report;
- it breaks positioning (`position: fixed|absolute|sticky`), which is one reason why the [Financial Times went the JS route](https://labs.ft.com/articles/ft-columnflow/?mhq5j=e3);
- there’s a significant amount of situations in which you can find yourself with text or images cut-off (tables, flexbox, grid, inline-block, float, etc.);
- it was never meant to be used as a pagination mechanism, therefore the spec doesn’t deal with media queries (and there’s no column/container/element queries);
- reflow can be tough;
- historically, you can get corrupted results for offset, position, etc. in JS;
- `column-span` is all or nothing, [authors have been asking for integer values for a while](http://labs.jensimmons.com/2016/examples/multicolumn-2.html);
- there has been some discussion about `:nth-column` at some point in the spec but it disappeared for some reason—now, it could open up the possibility to support `left|right` values for `break-after|before`.

It would be interesting to do some research on the [Opera Reader implementation](http://www.wiumlie.no/2011/reader/) to improve the multicol spec, which development has been stalling since 2011. 

**Paged overflow i.e. `overflow: -webkit-paged-x` could be considered a perfect match for this. Problem is there are negative signals on Chromium’s side.**

[Chrome has been gathering data for -webkit-paged-x|y since March, in case they want to deprecate and remove it at some point.](https://groups.google.com/a/chromium.org/forum/#!topic/chromium-reviews/B5_ePGRmCo8) 

> // Paged overflow is currently done using the multicol implementation.

It **relies on the multicolumn implementation in webkit** so we might think it doesn’t bloat Chrome that much but they’ve been aggressively removing stuff which impacts performance in the source code for a while. Removal includes specs Apple specifically implemented for iBooks from 2009–2012 ([e.g. `-webkit-line-box-contain`](https://groups.google.com/a/chromium.org/forum/#!msg/blink-dev/rKDXtqvgDv4/1Q5ByQllDAAJ)).

Finally, there are issues with nested columns in the current webkit implementation.

**CSS Regions could be seen as another option but developments have been stalling as well, available polyfills lack some important features, etc.**

Performance is also a huge problem. For instance, the [Adaptive Layout JavaScript-based implementation](http://sorotokin.com/adaptive-layout/) takes 3 seconds to “turn a page” on a low-cost-mid-range Android device released in 2016. And you can expect CSS regions to take twice the time columns require for rendering in perfect conditions.

Regions are not ready for prime time, although Microsoft has expressed interest in reviving activity around this spec. Google removed CSS Regions from Blink years ago but is open to discuss a new (and better) spec once the codebase is cleaned up.

## Animation

There has been some discussion about `scroll-snap` [in the pagination strategy issue](https://github.com/readium/readium-2/issues/10) but the spec has changed recently and [we would have to maintain both versions](https://css-tricks.com/introducing-css-scroll-snap-points/).

[Considering support is not great at the moment](http://caniuse.com/#feat=css-snappoints), an alternative will be a better fit as regards our cross-platform goal.