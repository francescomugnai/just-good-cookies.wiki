## How to fire the preference panel

Create a button with the attribute `data-jgc-preferences` at the desired location and...that's it! 😄

```html
<button data-jgc-preferences>Open cookie preferences</button>
```

Remember that you can automatically open the panel when the page loads by adding the following key to the panel object:

```js
panel: {
  open: true,
}
```