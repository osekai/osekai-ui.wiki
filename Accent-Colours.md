This part is really simple. At the top of the css file are these lines.

```css
--accent: #aa66ff;
--accenttrans: #aa66ffee;
--accenttranser: #aa66ffaa;
```

you can either just edit these in the osekai ui css file, or if your including the raw github file, add this into another css file:
```css
html,
body {
    --accent: #66498a;
    --accenttrans: #66498aee;
    --accenttranser: #66498aaa
}
```