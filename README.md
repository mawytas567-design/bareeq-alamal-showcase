# Bareeq Al-Amal (بريق الأمل) — Electronics Repair & Phone Accessories Website

A real, live website built for a repair and accessories shop in Wad Abu Zeit, Gedaref, Sudan. Customers can browse products, place orders and request device repairs. The shop owner manages everything from an admin dashboard.

🔗 **Live site:** https://alama-breeq.web.app

![Home](assets/home.png)

![Screens](assets/screens.png)

## Features

**For customers**
- Browse and search products by category, add to cart and place an order without an account
- Request a repair for any device (phone, laptop, home appliance) with a description of the fault
- Optional account: follow orders and the status of a device in repair
- One-tap WhatsApp to confirm an order or a repair request
- Arabic, right-to-left, mobile-first design in the shop's own brand colors

**For the shop owner (admin dashboard)**
- Add, edit, hide and delete products, with images, prices and stock status
- Follow orders and repair requests and update their status
- Write a note to the customer for each repair
- Contact the customer on WhatsApp with a ready message

## Tech

- **Frontend:** HTML, CSS, vanilla JavaScript (no build step)
- **Backend:** Firebase Authentication and Cloud Firestore
- **Hosting:** Firebase Hosting
- **Security:** Firestore security rules. Customers can only read their own orders, only the owner can write products or change statuses, and order totals are computed from current product prices instead of values sent by the browser.

## Notes

The source code is private because this is client work. This repository only shows the project.

Built by **Muawia Sulaiman**.
