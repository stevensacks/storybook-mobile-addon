# 📱storybook-mobile-addon

[![npm version](https://img.shields.io/npm/v/storybook-mobile-addon)](https://www.npmjs.com/package/storybook-mobile-addon) [![npm downloads](https://img.shields.io/npm/dm/storybook-mobile-addon)](https://www.npmjs.com/package/storybook-mobile-addon) [![license](https://img.shields.io/npm/l/storybook-mobile-addon)](https://github.com/stevensacks/storybook-mobile-addon/blob/main/LICENSE)

This addon offers suggestions on how you can improve the HTML, CSS and UX of your components to be more mobile-friendly.

<a href="https://storybook-mobile.netlify.app/?path=/story/signup-form--default" alt="screenshot of storybook-mobile addon">
    <img src="./screenshot.png" width="600px">
</a>

[To see all available suggestions, check out a live storybook demo here.](https://storybook-mobile.netlify.app/?path=/story/signup-form--default)

## Versions

The major version of this addon matches the major version of Storybook: use 11.x with Storybook 11, 10.x with Storybook 10, and so on.

## Quick Start

`npm install --save-dev storybook-mobile-addon`

Next, add `storybook-mobile-addon` to your list of addons:

`.storybook/main.js`

```diff
module.exports = {
  // other config goes here
  addons: [
+    'storybook-mobile-addon'
  ],
}
```

This addon works best when you set mobile-sized [viewports](https://storybook.js.org/docs/essentials/viewport) in your `preview.ts`.

## Contributing

If you have any suggestions or find any bugs, please make an issue or a pr!
