Since version `0.8.7` you can define an object (with custom translations) for almost all JGC strings.
Example: Suppose you have "en" and "it". You can change the description of the cookies in this way:
```js
necessary: {
  title: {
    it: "Cookie necessari",
    en: "Necessary cookies"
  },
  description: {
    it: "Qui la descrizione...",
    en: "Here the description..."
  }
}
```
Another example? Change the label of the `acceptText` button:
```js
text: {
  acceptText: {
    it: "Qui la descrizione...",
    en: "Here the description..."
  },
},
```
After that, all you have to do is dynamically change the `locale` parameter and you are done!