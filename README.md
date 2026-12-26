# grocery-
# Grocery Desk

An owner-only order, credit and payment manager for a small grocery shop. It is a single HTML file with no server or build step.

## Features

- **Owner PIN lock:** auto-locks when idle or when you switch tabs, with increasing lockouts after wrong PINs.
- **Orders:** pickup or delivery, customer details, item list, delivery charge and advance payment.
- **Built-in price list:** common grocery items with reference prices (snapshot dated 8 December 2026) and an adjustable margin.
- **Order stages:** New, Packed, Delivered. Orders move to Complete once delivered and fully paid.
- **Payments and credit:** record part or full payments and see which customers owe money.
- **UPI QR:** show or share a QR with the balance amount filled in, or upload your own QR image.
- **WhatsApp:** send the bill to the customer and delivery details to the delivery person.
- **Daily summary:** open orders, orders to pack, money collected today and money to collect.

## Tech

HTML, CSS and JavaScript. Data is stored in the browser (`localStorage`). QR codes use [qrcodejs](https://github.com/davidshimjs/qrcodejs), loaded from cdnjs.

## How to run

Open `index.html` in a browser, or host it with GitHub Pages. On first use, set your owner PIN.

## Limitations

- Data stays in one browser on one device and is not synced or backed up.
- Stored data is not encrypted. The PIN is a convenience lock, not strong security.
- Payments are not verified automatically. Check your bank or UPI app before recording one.
- Prices do not update automatically. Some are unverified, so check them against your supplier's rates.# grocery-
