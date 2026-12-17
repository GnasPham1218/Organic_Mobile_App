<p align="center">
  <img src="assets/logo_organic.png" alt="Organic Food" width="260">
</p>

<h1 align="center">Organic Food – Mobile App</h1>

<p align="center">
  Customer app for an organic grocery store, built with React Native and Expo.<br>
  Browse products, apply vouchers, pay by QR bank transfer or on delivery, and track orders.
</p>

<p align="center">
  <a href="#screenshots">Screenshots</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="https://github.com/vudev1412/Organic-Food">Web &amp; backend repo</a>
</p>

This app is the mobile part of our graduation project. It uses the same Spring Boot REST API as the customer and admin websites.

## Screenshots

### Shopping

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/screenshots/home.jpg" alt="Home screen" width="200"><br><sub>Home</sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/categories.jpg" alt="Categories screen" width="200"><br><sub>Categories</sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/category-products.jpg" alt="Filter and sort screen" width="200"><br><sub>Filter and sort</sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/product-detail.jpg" alt="Product detail screen" width="200"><br><sub>Product detail</sub></td>
  </tr>
</table>

### Cart and payment

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/screenshots/cart.jpg" alt="Cart screen" width="200"><br><sub>Cart</sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/checkout.jpg" alt="Checkout with voucher screen" width="200"><br><sub>Checkout with voucher</sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/qr-payment.jpg" alt="QR bank transfer screen" width="200"><br><sub>QR bank transfer</sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/order-success.jpg" alt="Order placed screen" width="200"><br><sub>Order placed</sub></td>
  </tr>
</table>

### Account

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/screenshots/sign-in.jpg" alt="Sign in screen" width="200"><br><sub>Sign in</sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/sign-up.jpg" alt="Sign up screen" width="200"><br><sub>Sign up</sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/verify-otp.jpg" alt="Email OTP screen" width="200"><br><sub>Email OTP</sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/reset-password.jpg" alt="Reset password screen" width="200"><br><sub>Reset password</sub></td>
  </tr>
</table>

### Orders and profile

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/screenshots/current-orders.jpg" alt="Current orders screen" width="200"><br><sub>Current orders</sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/order-detail.jpg" alt="Order detail screen" width="200"><br><sub>Order detail</sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/profile.jpg" alt="Profile screen" width="200"><br><sub>Profile</sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/forgot-password.jpg" alt="Forgot password screen" width="200"><br><sub>Forgot password</sub></td>
  </tr>
</table>

<sub>Emails, phone numbers and payment details are hidden in these screenshots.</sub>

## Features

- **Account:** sign up with an email OTP, sign in by email or phone number, reset a password, edit the profile
- **Products:** search, browse by category, filter and sort, view images and certificates, write and edit reviews
- **Cart and checkout:** change quantities, choose a delivery address, apply a voucher, see VAT and shipping fees before paying
- **Payment:** cash on delivery, or a payOS QR code with a 10-minute countdown. The app checks the payment every 5 seconds and opens the success page once it is paid
- **Orders:** follow the current status, view past orders, cancel an order, buy the same items again
- **Promotions:** list of promotions with their products, and available vouchers

## Tech stack

| Area | Technology |
|---|---|
| App | React Native 0.81, Expo SDK 54, TypeScript |
| Navigation | Expo Router (file-based routes) |
| Styling | NativeWind (Tailwind CSS) |
| API calls | Axios, with the access token added to every request |
| State | React Context for cart, address, toast and confirm dialogs |
| Local storage | AsyncStorage |
| Backend | Spring Boot and MySQL, in the [Organic-Food](https://github.com/vudev1412/Organic-Food) repo |

## Getting started

You need Node.js 20.19 or newer, a phone with Expo Go (SDK 54) or an emulator, and the [backend](https://github.com/vudev1412/Organic-Food) running.

1. Clone the repo and install the packages:

   ```bash
   git clone https://github.com/GnasPham1218/Organic_Mobile_App.git
   cd Organic_Mobile_App
   npm install
   ```

2. Set the backend address in `constants/AppConfig.ts`:

   | `MODE` | When to use it | Value to change |
   |---|---|---|
   | `LAN` | The phone and the computer are on the same Wi-Fi | `LAN_IP`: the computer's IP address |
   | `TUNNEL` | The backend is exposed through ngrok | `NGROK_URL`: your ngrok address |

   Do not use `localhost`: on a phone it means the phone itself.

3. Start the app and scan the QR code with Expo Go:

   ```bash
   npm start
   ```

   `npm run android` and `npm run ios` open an emulator or simulator instead.

## Project structure

```text
app/            screens and routes (Expo Router)
  (auth)/       sign in, sign up, OTP, password reset
  (tabs)/       home, categories, orders, profile
components/     shared components and components for each screen
context/        cart, address, toast and confirm providers
service/api.ts  all API calls
constants/      backend address and app settings
type/           shared TypeScript types
theme/          colors and global styles
```

## Known limitations

- Return requests, chat, notifications and home banners still use sample data.
- The Google and Facebook sign-in buttons are not connected yet.

## Author

**Pham Thanh Phuoc Sang** – [GitHub](https://github.com/GnasPham1218) · [Portfolio](https://gnaspham1218.dev)
