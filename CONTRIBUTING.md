# Contributing

Thanks for helping. This starter is for small local businesses, so the bar is: simple to edit,
fast to load, works on cheap hosting.

## Good first contributions
- A transliteration edge case that comes out wrong (add it to `lib/translit.ts` with a test)
- Accessibility fixes (contrast, focus, screen reader labels)
- A preset for another business type (salon, workshop, clinic): new copy and `menuBackdrop: "plain"`
- Bosnian, Croatian or Montenegrin labels

## Before you open a PR
```bash
npm install
npm test
npm run build
```
Keep `site.config.ts` the only file a business owner needs to touch. No new runtime dependencies
without a good reason.

## Reporting a bug
Open an issue with the page (Latin or `/cir/`), the browser and phone, and a screenshot.
