# ShopEase - E-commerce Demo

A responsive front-end e-commerce storefront made with **HTML, CSS and vanilla JavaScript**. It is suitable for a beginner project and can be deployed directly to Vercel.

## Features
- Product listing with 8 sample products
- Category filters and product search
- Add products to cart
- Increase/decrease cart quantities and remove items
- Automatic cart count and subtotal calculation
- Responsive layout for mobile and desktop
- Demo checkout message (no real payment processing)

## Run locally
1. Extract the ZIP file.
2. Open the `ShopEase-Ecommerce` folder in VS Code.
3. Open `index.html` in a browser, or use the VS Code **Live Server** extension.
4. No npm install or build command is required.

## Deploy to Vercel
### Option 1: Import from GitHub
1. Create a new GitHub repository, for example `shopease-ecommerce`.
2. Upload/push all files and folders from this project to the repository. Make sure `index.html` is at the repository root.
3. Sign in to [Vercel](https://vercel.com/).
4. Select **Add New → Project**, then import your GitHub repository.
5. In project settings, use:
   - Framework Preset: **Other**
   - Root Directory: `./`
   - Build Command: leave empty
   - Output Directory: leave empty (or `.` if Vercel asks for a value)
   - Install Command: leave empty
6. Click **Deploy**. Vercel will provide a public URL.

### Option 2: Deploy with Vercel CLI
Install Node.js first, then run these commands in the project folder:
```bash
npm install -g vercel
vercel
```
Follow the prompts. For a production deployment, run:
```bash
vercel --prod
```

## Project structure
```text
ShopEase-Ecommerce/
├── index.html
├── vercel.json
├── README.md
├── css/
│   └── style.css
└── js/
    └── script.js
```

## Important
This is a front-end demo. Products and cart data are stored in JavaScript memory and reset when the page reloads. There is no backend, database, user login, order storage or real payment gateway.
