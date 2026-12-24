# TintCheck

Check text contrast in a browser without uploading your palette or installing dependencies.

Open **index.html** and choose a text colour and a background. Swap them to compare both layouts. The preview shows the contrast ratio alongside AA and AAA results for normal and large text.

Try #777777 on white. It falls just below AA for normal text. Switch to #767676 to pass.

## Scope

Uses [WCAG relative luminance](https://www.w3.org/TR/WCAG22/#dfn-relative-luminance) for opaque sRGB colours. This tool cannot assess images, gradients, transparency or overall page accessibility.

## Contribute

Run `node test.js` with Node.js 18 or newer. Open index.html and verify that swapping colours preserves the score. Include both hex values and the expected result when reporting a bug.

MIT licensed.
