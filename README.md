
# 🔐 Muskan Fashion — Admin Panel

Admin dashboard for managing the Muskan Fashion affiliate website using Firebase.

## ✨ Features

- Secure Admin Login
- Firebase Authentication
- Add new fashion products
- Edit product details (if implemented)
- Delete products
- Add product image URLs
- Add affiliate shopping links
- Manage product prices and descriptions
- Firebase Firestore integration
- Responsive mobile-friendly interface
- Website traffic reports through Firebase Analytics

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript
- Firebase Authentication
- Firebase Firestore
- Firebase Analytics

## 📁 Repository Structure

```text
muskan-fashion-admin/
├── index.html
├── admin.html
├── firebase-config.js
├── firestore.rules
└── README.md
```

*Adjust the file structure above to match your actual repository.*

## 🔥 Firebase Configuration

Firebase Project ID:

`muskan-fashion-9000c`

Configure your Firebase project:

1. Enable Email/Password Authentication.
2. Create a Firestore Database.
3. Add an authorized administrator account.
4. Add the administrator's UID to the `admins` collection.
5. Configure and publish Firestore Security Rules.
6. Connect the Admin Panel to your Firebase project.

## 🛍️ Product Management

The Admin Panel is intended to manage:

- Product Name
- Product Price
- Product Description
- Product Image URL
- Affiliate Link

Only authenticated and authorized administrators should be able to create, update, or delete products.

## 🔐 Security

- Use Firebase Authentication for admin login.
- Restrict database write permissions using Firestore Security Rules.
- Never store passwords directly in source code.
- Do not expose private service-account credentials.
- Do not allow unauthorized users to modify products.
- Use only trusted administrator accounts.

## 🚀 Deployment

You can deploy the Admin Panel using Firebase Hosting.

Install Firebase CLI:

```bash
npm install -g firebase-tools
```

Log in to Firebase:

```bash
firebase login
```

Initialize Hosting:

```bash
firebase init hosting
```

Deploy the website:

```bash
firebase deploy --only hosting
```

## 📊 Analytics

Firebase Analytics can provide website usage reports when configured correctly.

For visitor statistics, open Firebase Console and navigate to Analytics → Reports.

## 🎯 Project Goal

To provide a simple and secure dashboard for managing fashion products and affiliate links for Muskan Fashion.

## 👗 Brand

**Muskan Fashion — Your Style, Your Story.**

© Muskan Fashion. All rights reserved.
