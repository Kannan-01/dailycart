# Daily Cart

An Angular e-commerce web application for everyday shopping. Users can browse products, view product details, register and log in, manage a wishlist and cart, and check out. It consumes a separate Node.js backend API (`dailycart-server`) running on `http://localhost:3000`.

## Features

- Browse all products on the home page
- View a single product's details (`/view/:id`)
- User registration and login
- Wishlist: add, view, and remove products (login required, token-based)
- Cart: add products, increment/decrement quantity, remove items, and empty the cart
- Checkout page
- Toast notifications for user feedback

## Tech Stack

- **Framework:** Angular 16 (TypeScript)
- **UI:** ngx-toastr
- **Reactive programming:** RxJS
- **Backend:** Node.js/Express API (separate repository: `dailycart-server`)

## Project Structure

```
dailycart/
└── src/
    └── app/
        ├── all-products/   # Product listing (home)
        ├── view-products/  # Single product view
        ├── register/       # User registration
        ├── login/          # User login
        ├── wishlist/       # Wishlist page
        ├── cart/           # Cart page
        ├── checkout/       # Checkout page
        ├── header/         # Header component
        ├── footer/         # Footer component
        ├── services/       # API and toaster services
        ├── app-routing.module.ts
        └── app.module.ts
```

## Getting Started

### Prerequisites

- Node.js and npm installed
- Angular CLI 16 (`npm install -g @angular/cli@16`)
- The `dailycart-server` backend running on `http://localhost:3000`

### Installation

```bash
git clone https://github.com/Kannan-01/dailycart.git
cd dailycart
npm install
```

### Run

```bash
npm start
```

The app runs at `http://localhost:4200`.

### Build

```bash
npm run build
```

## API Used

The frontend calls the backend at `http://localhost:3000`, including endpoints such as `/products/all`, `/product/get/:id`, `/user/register`, `/user/login`, `/wishlist/add`, `/cart/add`, and `/cart/get-all-products`. Wishlist and cart requests send the login token in the request header.

## Author

**Kannan** — [github.com/Kannan-01](https://github.com/Kannan-01)
