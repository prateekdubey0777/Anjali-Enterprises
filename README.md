# Anjali Enterprises

A responsive door and window catalogue built with **Next.js, React, TypeScript and Tailwind CSS**. Customers can search by product name or SKU, compare designs and prepare an enquiry in WhatsApp.

## Try it locally

From the repository root, with Node.js 22 and npm installed, run

```bash
npm ci
npm run dev
```

Open [localhost:3005](http://localhost:3005). The catalogue uses [local product data](./src/lib/mockData.ts), so you can explore it without database credentials.

## Explore the customer journey

| Page | What to try | Source |
| --- | --- | --- |
| Home | Browse featured products and categories | [Home page](./src/app/page.tsx) |
| Catalogue | Search by SKU, filter doors or windows, and sort by rating or recency | [Filtering and sorting](./src/app/catalogue/page.tsx) |
| Product | Inspect an individual design | [Product routes](./src/app/product) |
| Contact | Review how the form prepares a WhatsApp message | [Enquiry flow](./src/app/contact/page.tsx) |

## Development

- `npm run lint` runs ESLint.
- `npm run build` creates a production build.
- `npm start` serves the production build after a successful build.

The [Supabase setup guide](./DATABASE_SETUP.md) describes a possible database schema. The current catalogue reads from the local data module.
