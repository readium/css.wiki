Here is a list of open issues related to CSS and layout in Readium (`Readium-shared-js` and `Readium-js-viewer` repos).

We’d better take those issues into account during development since they may be relevant at some point (we’ll probably come across some of those issues too, even though they’re sometimes related to JS in R1).

## Layout

- [Multi-Column Layout Pagination is Broken #283](https://github.com/readium/readium-shared-js/issues/283)
- [Reflowable document viewport gets clipped when enlarged (CSS columns) #181](https://github.com/readium/readium-shared-js/issues/181)
- [Extra blank pages appear in some spine items #199](https://github.com/readium/readium-shared-js/issues/199)
- [CSS border clipping with some column-paginated reflowable documents #80](https://github.com/readium/readium-shared-js/issues/80)
- [In 2 pages mode, the second page may not show up entirely #37](https://github.com/readium/readium-shared-js/issues/37)
- ~~[IE11 Single page continuous scroll height keeps growing for unexploded epubs #620](https://github.com/readium/readium-js-viewer/issues/620)~~
- ~~[Short pages on IE11 -- readium thinks this is two pages, rather than one #470](https://github.com/readium/readium-js-viewer/issues/470)~~
- ~~[Single page is considered two pages on IE 11 #465](https://github.com/readium/readium-js-viewer/issues/465)~~
- [Text is not renderered completely (cut off) #375](https://github.com/readium/readium-js-viewer/issues/375)

## Typography

- ~~[Inconsistent word-spacing across platforms (font metrics?) #51](https://github.com/readium/readium-shared-js/issues/51)~~

## RTL

- ~~[RTL Hebrew books do not render properly - columns are split #282](https://github.com/readium/readium-shared-js/issues/282)~~
- ~~[Arabic right-to-left page progression direction fails in Firefox (okay in Internet Explorer, WebKit / Chrome) #152](https://github.com/readium/readium-shared-js/issues/152)~~
- ~~[Layout corruption in Arabic Right-To-Left #516](https://github.com/readium/readium-js-viewer/issues/516)~~

## MathML

- [Long lines of MathML are not always broken correctly #279](https://github.com/readium/readium-shared-js/issues/279)
- [MathML styling fails in EPUB TestSuite tests with MathJax #125](https://github.com/readium/readium-shared-js/issues/125)
- [MathML rendering layout errors #482](https://github.com/readium/readium-js-viewer/issues/482)
- [MathML rendering issues in Firefox #396](https://github.com/readium/readium-js-viewer/issues/396)
- [MathML in Readium does not render some constructs correctly #307](https://github.com/readium/readium-js-viewer/issues/307)

## Images

- ~~[Cover image on Chrome is not correctly sized #342](https://github.com/readium/readium-shared-js/issues/342)~~
- [Pages are incorrectly scaled when SVG height and width are specified - SDK #328](https://github.com/readium/readium-shared-js/issues/328)
- ~~[Images split #267](https://github.com/readium/readium-shared-js/issues/267)~~
- ~~[Chrome/Opera/Chromium-only bug (not Safari WebKit): cover image "fit" overflows in next column #144](https://github.com/readium/readium-shared-js/issues/144)~~
- ~~[Large images are clipped when rendered in two-column mode #138](https://github.com/readium/readium-shared-js/issues/138)~~
- ~~[Images not resizing to fit the screen in scrollview #64](https://github.com/readium/readium-shared-js/issues/64)~~
- [Global styles are not applied to SVG #52](https://github.com/readium/readium-shared-js/issues/52)
- ~~[Cover image shows too large on Chrome, Firefox #464](https://github.com/readium/readium-js-viewer/issues/464)~~

## CSS Support

- ~~[vh and vw CSS styles are ignored #337](https://github.com/readium/readium-shared-js/issues/337)~~
- [CSS page-break-after / before / inside (avoid / always / etc.). #127](https://github.com/readium/readium-shared-js/issues/127)
- [Support for alternate style tags #71](https://github.com/readium/readium-shared-js/issues/71)
- [Night mode should be bound to alternate tagged stylesheet #111](https://github.com/readium/readium-js-viewer/issues/111)

## Settings

- ~~[Line height and word spacing settings (in addition to font-size, margins) #72](https://github.com/readium/readium-shared-js/issues/72)~~
- ~~[Current "themes" system only supports global background and foreground color #594](https://github.com/readium/readium-js-viewer/issues/594)~~
- ~~[Cannot change margins in Continuous mode #405](https://github.com/readium/readium-js-viewer/issues/405)~~
- [allow users to inject custom CSS #208](https://github.com/readium/readium-js-viewer/issues/208)
- ~~[add setting to configure text justification #206](https://github.com/readium/readium-js-viewer/issues/206)~~

## a11y 

- [Text Color contrast issues with different themes #363](https://github.com/readium/readium-js-viewer/issues/363)
- [Screen reader issues in Firefox + NVDA #308](https://github.com/readium/readium-js-viewer/issues/308)
- [MathML is not spoken by screen readers #228](https://github.com/readium/readium-js-viewer/issues/228)
- [MO High Contrast Issues #170](https://github.com/readium/readium-js-viewer/issues/170)
- [high contrast mode issues #73](https://github.com/readium/readium-js-viewer/issues/73)