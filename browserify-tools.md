This page lists various tools that either use browserify or add features to it.

## Launching

- [beefy] a local development server designed to work with browserify which creates bundles on demand
- [appup] launch apps that use an express main server and an optional restify api server and bundle with browserify
- [enchilada] host your bundles as middleware via express or connect
- [browserify-middleware] host your bundles as middleware via express or connect

## Testing

- [testling] run [testling-ci] tests locally.
- [zuul] run your test suite in many browsers without having them installed locally
- [proxyquireify] proxy browserify's require in order to override dependencies while testing

## Features

- [exorcist] pull the source map found inside a stream into an external `.js.map` file
- [watchify] efficiently re-compile the bundle automatically when you edit files

## Misc

- [browserify-ftw] refactor requirejs AMD projects to work with browserify
- [browserify-transform-tools] a library of handy functions for loading configuration and generating transforms

[beefy]:https://github.com/chrisdickinson/beefy
[appup]:https://github.com/thlorenz/appup
[testling]:https://github.com/substack/testling
[zuul]:https://github.com/defunctzombie/zuul
[proxyquireify]:https://github.com/thlorenz/proxyquireify
[testling-ci]:http://ci.testling.com
[exorcist]:https://github.com/thlorenz/exorcist
[browserify-ftw]:https://github.com/thlorenz/browserify-ftw
[watchify]:https://github.com/substack/watchify
[enchilada]:https://github.com/defunctzombie/node-enchilada
[browserify-middleware]:https://github.com/ForbesLindesay/browserify-middleware
[browserify-transform-tools]:https://github.com/benbria/browserify-transform-tools/