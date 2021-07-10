vue.config.js
- import type definition of vue configuration 
- load global scss
- specify launch port
```js
//
/**
 * @typedef { import("@vue/cli-service").ProjectOptions } Options
 */

/** @type {Options} */
const config = {
  configureWebpack: {
    devtool: "source-map",
  },
  css: {
    loaderOptions: {
      scss: {
        prependData: '@use "@/assets/sass/prepend.scss" as global;',
      },
    },
  },
  devServer: {
    port: 3000,
  },
};

module.exports = config;
```