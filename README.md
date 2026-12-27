# DEP QR

Inventory web app that gives every item its own QR code. Scan the label with your phone and the app opens that item's details.

[Live site](https://dep-qr.vercel.app) (the interface is in Spanish)

## Features

- Search items by name, model, serial number or import number.
- Get a QR code for each item and download it as a PNG label.
- Scan a label with the camera to open the item.
- Avoid duplicates: the app checks serial and import numbers before saving.
- Two roles: every user can view and scan, and only admins can add, edit or delete.

## Built with

Vue 3, Vite, Pinia, Vue Router, Supabase and Bootstrap. QR codes use `vue-qrcode` and `html5-qrcode`.

## Run it locally

You need Node.js 20.19 or later in version 20, or 22.12 or later.

```bash
git clone https://github.com/IranEme/DEP-QR.git
cd DEP-QR
npm install
npm run dev
```

Open the address shown in the terminal. The camera only works on `localhost` or over HTTPS.

## Use your own database

Create a project in [Supabase](https://supabase.com) and put its URL and public (anon) key in `src/lib/supabaseClient.js`. The app uses two tables:

| Table | Columns |
| --- | --- |
| `inventario` | `id`, `nombre_articulo`, `modelo`, `numero_serie`, `numero_importacion`, `user_id`, `created_at` |
| `profiles` | `id` (the user's ID), `role` (`admin` for administrators) |

Turn on Row Level Security in both tables, so the database enforces the roles too.
