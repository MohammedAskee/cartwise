# Cartwise

Cartwise is a budget-focused shopping companion for creating catalog products, organizing shopping lists, and tracking what has been purchased.

It uses Firebase Authentication and Firestore for account-scoped, synchronized data. A small Vercel serverless function extracts product title, description, image, price, and optional piece count from a public product URL.

## Features

- Email/password sign-in and account creation
- Cloud-synchronized shopping lists and catalog
- Budgets, currencies, and spent/remaining totals
- Item and box pricing
- Automatic item/box price derivation
- Purchase suggestions for a required number of pieces
- Shopping checklist with shop mode
- Product metadata extraction from public URLs
- Image uploads with client-side compression
- Sample shopping data
- JSON export for backup

## Tech stack

- HTML, CSS, and browser JavaScript ES modules
- Firebase Authentication
- Cloud Firestore
- Vercel Serverless Functions
- No package manager or build step

## Project structure

```text
cartwise/
├── api/
│   └── extract.js          # Vercel product metadata endpoint
├── assets/
│   └── favicon.svg
├── css/
│   └── styles.css
├── js/
│   └── app.js              # Application UI and routes
├── lib/
│   ├── firebase-config.js  # Firebase web configuration
│   ├── firebase.js         # Firebase SDK initialization
│   ├── image.js            # Image compression
│   ├── money.js            # Currencies and price calculations
│   └── storage.js          # Firestore data layer
├── index.html
├── firestore.rules
├── vercel.json
└── README.md
```

## Prerequisites

- A Firebase project
- A modern browser
- Optional: a Vercel account for the product extractor

## Firebase setup

The repository already contains a Firebase web configuration in `lib/firebase-config.js`. To use your own project, replace that configuration in the Firebase Console:

1. Open Firebase Console and select **Project settings**.
2. Under **Your apps**, select or add a Web app.
3. Copy the Firebase SDK configuration into `lib/firebase-config.js`.

### Enable Authentication

1. Open **Authentication**.
2. Select **Get started**.
3. Enable **Email/Password**.

### Create Firestore

1. Open **Firestore Database**.
2. Create a database.
3. Open **Rules**.
4. Copy the contents of `firestore.rules` into the editor and publish it.

The rules keep data private to the signed-in account:

- `products`, `trips`, and `items` require authentication.
- A user can only read, create, update, or delete documents whose `userId` matches their Firebase UID.

### Authorize local and deployed domains

In **Authentication → Settings → Authorized domains**, add:

- `localhost`
- Your Vercel deployment domain
- A custom domain, if one is configured

### Firestore indexes

The app filters documents by `userId`. Most first-use queries do not require a manual composite index. If Firestore provides an index creation link in the browser console, open it and create the suggested index.

## Local development

Cartwise uses browser ES modules, so do not open `index.html` through a `file://` URL.

From the repository root, start any static server. For example:

```bash
npx --yes serve .
```

Then open the local URL shown by the server, typically `http://localhost:3000`.

The product extractor runs as `/api/extract` and requires Vercel or a compatible serverless environment locally. If you only use the static app, product URLs can still be entered manually.

## Vercel deployment

1. Push the repository to GitHub.
2. In Vercel, choose **Add New Project**.
3. Import the repository.
4. Choose **Other** as the framework preset.
5. Leave the build command empty.
6. Set the output directory to `.` or leave it at the project root.
7. Deploy.

Vercel exposes `api/extract.js` as the `/api/extract` endpoint. After deployment, add the Vercel domain to Firebase's authorized domains.

Example endpoint usage:

```text
GET /api/extract?url=https://example.com/product
```

The endpoint accepts `http://` and `https://` URLs. Private, loopback, link-local, and metadata addresses are rejected.

## Usage

1. Create an account or sign in.
2. Create a shopping list and set its budget and currency.
3. Add products manually or paste a public product URL to attempt extraction.
4. Add catalog products to a list.
5. Choose item or box quantities and check items off as they are purchased.
6. Use the Export action to download a JSON backup.

For products sold in boxes, enter pieces per box. Cartwise derives the missing item or box price:

- Per-item price plus pieces per box derives box price.
- Per-box price plus pieces per box derives item price.

## Product extraction

The Vercel endpoint fetches public HTML and reads:

- Open Graph metadata
- Twitter metadata
- JSON-LD product nodes
- Common HTML price patterns
- Piece-count text

The extractor is limited by the source store. Some sites return JavaScript-rendered pages, bot challenges, or incomplete metadata. In those cases, enter the name, price, image, and package information manually.

## Data model

Firestore collections use this basic shape:

```text
products/{id}
  userId
  name
  description
  sourceUrl
  imageUrl
  pricePerItem
  pricePerBox
  pcsPerBox
  defaultUnit
  createdAt
  updatedAt

trips/{id}
  userId
  name
  budget
  currency
  status
  createdAt
  updatedAt

items/{id}
  userId
  tripId
  productId
  name
  description
  imageUrl
  unit
  quantity
  pricePerItem
  pricePerBox
  pcsPerBox
  checked
  sortOrder
  createdAt
```

## Troubleshooting

### Firestore is blocked or reports connection errors

Ad blockers or privacy extensions may block `firestore.googleapis.com`. Allow the app and Firebase domain, or temporarily disable the blocker to confirm.

### Authentication is unauthorized

Verify that:

- Email/Password authentication is enabled.
- The current domain is listed under Firebase authorized domains.
- `lib/firebase-config.js` belongs to the intended Firebase project.

### Product URL extraction fails

Redeploy after changing `api/extract.js`. Store pages can block automated requests or omit metadata. Use manual product entry when extraction is unavailable.

### Permission denied in Firestore

Check that `firestore.rules` has been published and that the signed-in user's UID matches the `userId` stored on the document.

### Browser module or CORS errors

Serve the app with HTTP(S), not by opening the HTML file directly. Restart the static server if module cache state appears stale.

## Security

Firebase web API keys are identifiers for client configuration, not secrets. Protect application data with Firebase Authentication and the Firestore rules in this repository.

The product extraction endpoint validates and normalizes URLs and blocks private-network targets. Application operators should also consider adding upstream request limits and provider-specific protections for high-traffic deployments.
