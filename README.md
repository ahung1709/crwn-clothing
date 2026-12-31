# CRWN Clothing

CRWN Clothing is a single-page clothing storefront built with React and TypeScript. Visitors can browse shop categories, create an account or sign in with Google, add products to a cart, and complete a card payment through Stripe.

The project uses Firebase Authentication and Cloud Firestore for user accounts and category data. Redux manages application state, with Redux Persist saving the cart and other persisted state in the browser.

## Table of Contents

- [Live Demo](#-live-demo)
- [Screenshots](#-screenshots)
- [Core Features](#-core-features)
- [Authentication & Authorization](#-authentication--authorization)
- [Application Architecture & Data Flow](#-application-architecture--data-flow)
- [Example Feature Flow: Shopping & Checkout](#-example-feature-flow-shopping--checkout)
- [Tech Stack](#-tech-stack)
- [Getting Started (Local Development)](#-getting-started-local-development)
- [Environment Variables](#️-environment-variables)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [What This Project Demonstrates](#-what-this-project-demonstrates)
- [License](#-license)

---

## 🌐 Live Demo

🔗 [https://majestic-gumption-db6ff5.netlify.app/](https://majestic-gumption-db6ff5.netlify.app/)

### Demo Account

Use this demo account to explore the account features:

- **Email:** `demo@example.com`
- **Password:** `demo123`

Google OAuth sign-in is also available.

### Test Payments

Use Stripe's test card details when trying the checkout flow. Payments are for testing only; do not enter real card information.

- **Card number:** `4242 4242 4242 4242`
- **Expiry date:** Any future date
- **CVC:** Any 3 digits
- **ZIP/postal code:** Any valid format

---

## 📸 Screenshots

Screenshots below can showcase the key user flows of the application.

- **Home Page** — storefront directory and featured categories
  ![CRWN Clothing home page](docs/screenshots/home.png)
- **Shop Category** — products in a selected category
  ![Shop category](docs/screenshots/shop-category.png)
- **Cart Dropdown** — cart items and order total
  ![Cart dropdown](docs/screenshots/cart-dropdown.png)
- **Sign In** — account sign-in form
  ![Sign-in page](docs/screenshots/sign-in.png)
- **Checkout** — cart review and payment form
  ![Checkout page](docs/screenshots/checkout.png)

---

## 🧩 Core Features

### 🛍️ Storefront

- Browse the home page directory and shop categories
- View category product previews and individual product listings
- Navigate between shop, authentication, and checkout pages
- Load route components on demand with React lazy loading

### 🛒 Cart and Checkout

- Add products to the cart and adjust quantities
- Review cart items in the navigation dropdown
- View the cart total on the checkout page
- Persist Redux state in browser storage across reloads

### 🔐 Accounts

- Register and sign in with email and password
- Sign in with a Google account
- Store user profile documents in Cloud Firestore
- Restore the current authentication session on app startup

### 💳 Payments

- Enter card details using Stripe Elements
- Create a Stripe PaymentIntent through a Netlify Function
- Confirm card payments with Stripe.js

---

## 🔐 Authentication & Authorization

Firebase Authentication handles email/password and Google sign-in. When a new account is created, the app writes a corresponding user document to the `users` collection in Cloud Firestore. Shop category data is read from the `categories` collection.

The app restores the current Firebase user session on startup. Firestore data access depends on the rules configured for the Firebase project.

---

## 🏗 Application Architecture & Data Flow

Redux organizes user, category, and cart state. Redux Saga handles asynchronous authentication and category-loading flows, and Redux Persist stores configured state in browser local storage.

Card payments use Stripe Elements in the browser. The Netlify Function at `netlify/functions/create-payment-intent.js` creates a PaymentIntent using the server-side `STRIPE_SECRET_KEY`; the client confirms the payment using the publishable key.

---

## 🔄 Example Feature Flow: Shopping & Checkout

1. The app restores the Firebase user session and loads category data.
2. The visitor browses the storefront and adds products to the cart.
3. Cart and configured application state are persisted in browser storage.
4. At checkout, the customer enters card details through Stripe Elements.
5. The client requests a PaymentIntent from the Netlify Function.
6. Stripe.js confirms the payment with the returned client secret.

---

## 🛠 Tech Stack

### Frontend

- React 18
- TypeScript
- React Router
- styled-components
- Sass

### State Management

- Redux and React Redux
- Redux Saga
- Redux Persist
- Reselect

### Services and Payments

- Firebase Authentication
- Cloud Firestore
- Stripe Elements and Stripe.js
- Stripe Node SDK
- Netlify Functions

### Testing and Tooling

- Create React App (`react-scripts`)
- Jest and React Testing Library
- TypeScript

---

## 🚀 Getting Started (Local Development)

### Prerequisites

- Node.js (v24+ recommended) and npm
- A Firebase project with Authentication and Cloud Firestore enabled
- A Stripe account for payment testing
- Netlify CLI if you want to run the payment function locally

### Installation

Clone the repository and install its dependencies:

```bash
git clone https://github.com/ahung1709/crwn-clothing.git
cd crwn-clothing
npm install
```

Copy `.example-env` to `.env` in the project root, then replace its example values with your Stripe keys. Refer to [Environment Variables](#️-environment-variables) below for details. Firebase project settings are currently configured in `src/utils/firebase/firebase.utils.ts`.

```bash
cp .example-env .env
```

Start the React development server:

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Netlify CLI

`npm start` runs the React frontend only. To submit test payments locally, use `netlify dev` to run the Netlify payment function alongside the app.

Install and log in to the Netlify CLI once:

```bash
npm install -g netlify-cli
netlify login
```

Then, from the project directory, run the site and function together:

```bash
netlify dev
```

### Available Scripts

| Command         | Description                                                     |
| --------------- | --------------------------------------------------------------- |
| `npm start`     | Start the React development server                              |
| `npm test`      | Run the Jest and React Testing Library test suite in watch mode |
| `npm run build` | Create an optimized production build in `build/`                |
| `npm run eject` | Eject the Create React App configuration (one-way operation)    |

---

## ⚙️ Environment Variables

### Stripe

Create a [Stripe account](https://stripe.com/) and get your publishable and secret keys from **Developers → API keys**. Set the keys in `.env` at the project root:

```env
REACT_APP_STRIPE_PUBLISHABLE_KEY=pk_test_your_publishable_key
STRIPE_SECRET_KEY=sk_test_your_secret_key
```

`REACT_APP_STRIPE_PUBLISHABLE_KEY` is read by the browser app. `STRIPE_SECRET_KEY` is used by the Netlify Function and must remain server-side. Use Stripe test-mode keys during development. Never commit `.env` or expose the secret key in client-side code.

### Firebase

The Firebase configuration is currently defined directly in `src/utils/firebase/firebase.utils.ts`. Configure the Firebase Authentication sign-in methods and Firestore security rules in the Firebase console for the project you use.

### Production Environment Variables

In Netlify, add `REACT_APP_STRIPE_PUBLISHABLE_KEY` and `STRIPE_SECRET_KEY` under **Project configuration → Environment variables**. The default scope makes both available where needed. Redeploy after changing the values.

Use matching Stripe test keys for a demo. For live payments, use matching live keys. The Firebase web configuration remains in the source file above.

---

## 🧪 Testing

The project uses Jest and React Testing Library, configured through Create React App. Tests cover selected Redux reducers, selectors, sagas, navigation, product cards, cart icon, and buttons.

Run the test runner with:

```bash
npm test
```

---

## 🚀 Deployment

The storefront and payment function can be deployed on [Netlify](https://www.netlify.com/).

1. In Netlify, add a project and import this GitHub repository.
2. Select `main` as the production branch, set the build command to `CI= npm run build`, and set the publish directory to `build`. Netlify detects the function in `netlify/functions/`.
3. Configure the environment variables in Netlify as described in [Environment Variables](#️-environment-variables).
4. Add the deployed Netlify domain to Firebase Authentication's authorized domains in the [Firebase Console](https://console.firebase.google.com/) for Google sign-in.
5. Deploy the project. Future pushes to `main` can trigger new deploys automatically.

`CI= npm run build` runs the production build with `CI` set to an empty value. This prevents Create React App from treating build warnings as errors on Netlify.

The existing `public/_redirects` file routes storefront URLs to `index.html` so React Router can handle them.

---

## 🎯 What This Project Demonstrates

- Building a multi-page storefront as a React single-page application
- Organizing shared app state with Redux and Redux Saga
- Persisting shopping state in the browser
- Integrating Firebase Authentication and Firestore
- Implementing a card checkout flow with Stripe Elements and PaymentIntents
- Serving a server-side payment endpoint with Netlify Functions
- Writing component and state-management tests with Jest and React Testing Library

---

## 📄 License

This project is intended for educational purposes.
