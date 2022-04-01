The banner text is divided into two parts: the description and a reference to the privacy policy.
You can overwrite both of them.

To replace the **description**, make a div and use this id: `jgc-banner-text`

```html
<div id="jgc-banner-text" class="hidden">
  This is custom text and I can also use <a href="google.com">Links!</a> and
  other <strong>html</strong>. How cool is this'
</div>
```

To replace the part about the **privacy policy**, make another div with the id: `jgc-banner-link`

```html
<div id="jgc-banner-link" class="hidden">
  Hey click <a href="yourlink">here</a> to read our privacy policy.
</div>
```

If you want to hide this second block just make an empty div.

```html
<div id="jgc-banner-link" class="hidden"></div>
```

> Remember to hide those blocks using the class _hidden_ (or _prefix-hidden_ if you use a custom prefix)