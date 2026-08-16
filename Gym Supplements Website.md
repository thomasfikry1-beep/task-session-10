# Gym Supplements Website

## 1. Project Description

Gym Supplements Website is an online store for gym and fitness supplements.

Users can create an account, login, browse products, add products to their cart, and place orders.

There are different types of users. Admins can manage the website, sellers can manage their products, and customers can buy products.

---

## 2. User Roles

### Admin

- Manage users
- Add, edit, and delete products
- Manage categories
- View and manage orders
- Access the admin dashboard

### Seller

- Add products
- Edit products
- Delete their products
- Update product stock
- Upload product images
- View their orders

### Customer

- Register and login
- View products
- Search for products
- Add products to cart
- Place orders
- View previous orders
- Edit profile

---

## 3. Authentication

The website will have:

- Register
- Login
- Logout
- Password protection

After login, the user will be redirected depending on their role.

For example:

```text
Admin → Admin Dashboard
Seller → Seller Dashboard
Customer → Home Page
```

---

## 4. Authorization

Each user will have different permissions.

For example:

- Only Admins can manage users.
- Admins and Sellers can manage products.
- Customers can only buy products and manage their own orders.
- Customers cannot access the Admin Dashboard.

---

## 5. CRUD Operations

### Products

**Create**
- Add new product

**Read**
- View all products
- View product details

**Update**
- Edit product information
- Update price and stock

**Delete**
- Delete product

### Categories

- Add category
- View categories
- Edit category
- Delete category

### Users

Admin can:

- View users
- Add users
- Edit users
- Delete users

### Orders

- Create order
- View orders
- Update order status
- Cancel orders

---

## 6. Image Upload

### Product Images

- JPG
- PNG
- WEBP
- Maximum size: 5 MB
- Uploaded by Admin or Seller

### Profile Image

- JPG
- PNG
- WEBP
- Maximum size: 5 MB
- Uploaded by all users

---

## 7. Database

The project will use MongoDB.

Main collections:

```text
Users
Products
Categories
Orders
Cart
```

### Users

```text
name
email
password
role
profileImage
```

### Products

```text
name
description
price
category
stock
image
seller
```

### Orders

```text
user
products
totalPrice
status
createdAt
```

---

## 8. Main Pages

### Public Pages

- Home
- Products
- Product Details
- Login
- Register

### Customer Pages

- Profile
- Cart
- Checkout
- My Orders
- Order Details

### Admin Pages

- Admin Dashboard
- Users
- Products
- Categories
- Orders
- Add Product
- Edit Product

### Seller Pages

- Seller Dashboard
- My Products
- Add Product
- Edit Product
- Orders

---

## 9. UI Design

The UI will be designed using Figma.

The design will include:

- Navigation bar
- Product cards
- Search bar
- Categories
- Shopping cart
- Login and Register forms
- Admin dashboard
- Seller dashboard
- Product tables
- Add/Edit forms

### Figma Link

`Add your Figma link here`

---

## 10. Technology

The project can be developed using:

- HTML
- CSS
- JavaScript
- React.js
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- Multer
- Figma

---

## 11. Project Status

**Planning and UI Design**

The project will be developed after finishing the planning and UI design.