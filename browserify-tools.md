This page lists various tools that either use browserify or add features to it.

## Compiling for Development

There are two main ways that people like to recompile browserify bundles automatically as the files change. One way is to generate bundles on the fly attached to an existing web server. Another way is to run a standalone command or module that will only watch for changes and write to disk with the latest output.

### Web Server Tools

- [beefy] a local development server designed to work with browserify which creates bundles on demand
- [appup] launch apps that use an express main server and an optional restify api server and bundle with browserify
- [enchilada] host your bundles as middleware via express or connect
- [browserify-middleware] host your bundles as middleware via express or connect

### Standalone Tools

- [watchify] efficiently re-compile the bundle automatically when you edit files

## Compiler Pipeline

These tools fit somewhere into the pipeline of `module-deps | insert-module-globals | browser-pack` that browserify sets up internally or deal with `module-deps` json output or input directly. You can use these tools to build your own browserify more suited to your specific needs.

- [module-deps] - create json output from entry files that can be fed into browser-pack
- [insert-module-globals] - transform [module-deps] input to insert browser shims for `Buffer`, `__filename`, `__dirname`, and `global`
- [browser-pack] - generate a bundle of javascript from [module-deps] json input
- [browser-unpack] - create [module-deps]-formatted output from an existing bundle file
- [factor-bundle] - consume [module-deps] input, splitting out each entry file into a separate bundle and factoring out the modules held in common by multiple bundles

## Post

- [exorcist] pull the source map found inside a stream into an external `.js.map` file

## Testing

- [testling] run [testling-ci] tests locally.
- [zuul] run your test suite in many browsers without having them installed locally
- [proxyquireify] proxy browserify's require in order to override dependencies while testing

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
[module-deps]:https://github.com/substack/module-deps
[browser-pack]:https://github.com/substack/browser-pack
[browser-unpack]:https://github.com/substack/browser-unpack
[insert-module-globals]:https://github.com/substack/insert-module-globals
[factor-bundle]:https://github.com/substack/factor-bundle