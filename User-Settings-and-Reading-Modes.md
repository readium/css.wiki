We’ll probably have to **build an “interceptor” CSS to sanitize CSS authors before applying user styles.**

**Ideally, it could be done using selectors’ specificity and the cascade** (loading interceptor and overriding styles after the author’s stylesheets), but it will be up to authors to play nicely since everything will be documented.

**Adding classes or attributes in the DOM might prove problematic** since authors may find and use them to design all kind of weird hacks. It would be more reasonable to let future implementers decide if they want to do that, without imposing something which could become a technical debt at some point.

Managing settings with CSS custom properties (a.k.a. CSS variables) would have been a great option since it solves many issues with little effort… but [IE and Android are problematic](http://caniuse.com/#feat=css-variables).

Another possibility is to create a random class on the fly, so that we can scope stricter rules for stuff we must enforce, especially when it comes to a11y (Open Dyslexic, etc.).

**As for reading modes, we can’t use a global `filter`, for various reasons (performance, mediocre text rendering, etc.).**

Borders and colors will be challenging (it’s all or nothing) but we can at least try to manage images’ backgrounds. Nonetheless, maybe it’s time we publicly acknowledge **there are some complex issues we can’t manage efficiently on the RS side so, some kind of “API” could be a reasonable compromise.**