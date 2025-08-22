# ShopEase — SWA Package (v4)

Fixes the blank page by removing the accidental backslash-escaped backticks (\`) inside the inline Babel script.
Open `index.html` directly or serve it with a local web server:

```bash
npx serve . -p 5500
# or
python -m http.server 5500
```

Deploy to SWA:
```bash
npm i -g @azure/static-web-apps-cli
swa deploy ./site --env production --api-language none
```