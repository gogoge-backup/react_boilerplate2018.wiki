
* [x] Coding Style
  * [x] eslint
  * [x] prettier
  * [x] .editorconfg
  * [x] [stylelint](https://github.com/stylelint/stylelint-config-standard)
* [x] Filter unnecessary file from git: .gitigonre
* [x] dev server
  * [x] Koa
  * [x] ~~HTTPS / HTTP2~~ `TBD if SSR`
  * [x] HMR
  * [ ] React Hot Loader 4
* [x] CSS Preprocessor, and scope localize
  * [x] PostCSS,
  * [x] React CSS Module
  * [x] CSS import
  * [x] CSS simple var
  * [x] NextCSS
  * [ ] CSS mixin
* [x] Webpack config separation: common, dev, prod merge by webpack-merge
  * [x] Replace relative path import by resolve.alias of webpack
* [x] [Webpack monitor](http://webpackmonitor.com/) to monitor build result ( bundle size, recommend solution ...etc, )
* [x] Separate CSS file from bundle.js
  * [x] ExtractTextPlugin
* [x] Mapping bundle.js pc to Source map
* [x] Babel 7
  * [x] decorator symbol
  * [x] babel-plugin-transform-class-properties: writing react component using es6 class
  * [x] auto add polyfill: preset-env
  * [x] add @babel/plugin-proposal-object-rest-spread to support object spread syntax
* [x] Production mode
  * [x] production environment
  * [x] webpack ugilify plugin
* [x] Compress asset to gzip
  * [x] compression-webpack-plugin
* [x] React
* [x] Redux
* [x] [Redux devTool](https://github.com/gaearon/redux-devtools/blob/master/docs/Walkthrough.md)
* [x] [react-router](https://reacttraining.com/react-router/web/example/no-match)
  * [x] [react-redux-router](https://github.com/ReactTraining/react-router/tree/master/packages/react-router-redux) `integrate react-router with redux`
* [x] [reselect](https://github.com/reactjs/reselect)
* [x] immutable.js
* [x] Redux-saga
* [x] Code-splitting
  * [x] separate vendor module from bundle
* [ ] PWA
  * [ ] Offline cache
  * [ ] Push notification
* [ ] CI/CD
  * [ ] add travis-ci
  * [ ] add unit-test
  * [ ] add e2e test
  * [ ] integrate [lighthouse](https://github.com/ebidel/lighthouse-ci)
# Survey list
* [ ] [Parcel](https://github.com/parcel-bundler/parcel) zero configuration build tool
* [x] Webpack 4.0 [1](https://medium.com/webpack/webpack-4-mode-and-optimization-5423a6bc597a) [2](https://medium.com/webpack/webpack-4-released-today-6cdb994702d4)
  * [ ] code-splitting [1](https://medium.com/webpack/webpack-4-code-splitting-chunk-graph-and-the-splitchunks-optimization-be739a861366)  [2](https://survivejs.com/webpack/building/code-splitting/)  [3](https://webpack.js.org/guides/code-splitting/)