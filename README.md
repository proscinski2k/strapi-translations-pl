# @adrianproscinski/strapi-translations-pl

Polish (pl) admin UI translations for Strapi v5.

Covers ~417 keys missing from Strapi's built-in Polish translation, including:
- Home page widgets
- Guided tour
- API tokens
- Audit logs
- Webhooks
- Marketplace
- Content Manager widgets

## Installation

```bash
npm install @adrianproscinski/strapi-translations-pl
```

## Usage

In `src/admin/app.tsx` (or `app.js`):

```ts
import plTranslations from '@adrianproscinski/strapi-translations-pl';

export default {
  config: {
    locales: ['pl'],
    translations: {
      pl: plTranslations as Record<string, string>,
    },
  },
  register(app) {
    // ...
  },
};
```

## Strapi version

Tested with **Strapi v5**.

## License

MIT
