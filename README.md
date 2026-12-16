# Carla's Heavenly Salon website

A one-page booking website for Carla's Heavenly Salon (GA maja matshelapata). Customers pick their hairstyle, see the total update live, and send their booking to the salon on WhatsApp.

The whole site is a single file, `index.html`. It has no build step, no server and no database.

## What the site does

- **Price list and live total:** braids, twists and the extra styles, with the R20 goddess option and the R80 booking fee added to the total.
- **WhatsApp booking:** the **Submit booking on WhatsApp** button opens a chat to **+27 76 563 4349** with the customer's name, phone number, date, time, chosen styles, total and payment reference already typed in. The customer still has to press send in WhatsApp.
- **Checks before sending:** the button asks for at least one style, a name, a phone number, a date from today onwards, a time and the tick box for the non-refundable booking fee.
- **Style gallery:** photos of the salon's work, each with a **Book this look** button that selects that style.
- **Look of the month**, **style finder**, **before and after slider**, **booking card with countdown**, **preparation checklist**, **hair care tips**, **opening hours**, **directions with map**, **client reviews** and **refer a friend** (shares the salon on WhatsApp).
- **Booking policy and bank details** (Capitec) with a copy button for the account number.
- **Navigation bar** at the top, a footer with contact details, and light animations. Animations switch off for people whose device is set to reduce motion.
- Works on phones and large screens, with a small gap on the left and right sides.

## Putting the website online

1. Upload `index.html` to any web host (for example GitHub Pages, Netlify or your own hosting).
2. Open the address and test one booking on your phone.

The page loads its fonts from Google Fonts, so customers need an internet connection to see the intended fonts. Without it, the page falls back to similar fonts.

## Changing things

Open `index.html` in a text editor (not a word processor) and search for the text below.

| To change | Search for | Notes |
|---|---|---|
| Prices and style names | `const S=` | Each entry is `['Name', price]`. Remember that the price list on the poster should match. |
| Booking fee and goddess extra | `const FEE=80,EXTRA=20` | Amounts are in rand. |
| WhatsApp number | `27765634349` | It appears in several places (submit button, footer, reviews and refer links). Replace all of them. Use the international format without `+` or spaces. |
| Bank details and policy text | `Booking policy` | Edit the text in the policy box. |
| Photos, look of the month, opening hours, reviews | `const SALON=` | See below. |
| Contact numbers and location text | `<footer>` | Also check the **Visit us** section. |
| Map pin | `-24.1812858` | Latitude and longitude of the pin, in the map link, the directions link and the live map. |

### The `SALON` settings

Near the bottom of the file there is a block like this:

```js
const SALON={
 look:'more0',   // style shown as Look of the month
 photos:{ ... }, // photos for the gallery
 before:'...', after:'...', // before and after pictures
 hours:'Message us on WhatsApp for available days and times.',
 reviews:[]      // real client reviews
};
```

- **`look`** is a style code: `braids0` to `braids3` (short, medium, butt length, extensions), `twists0` to `twists3` (the same four lengths), and `more0` to `more3` (Fulani Braids, Straight Back, Straight Up, Small Lines).
- **`photos`** maps a style code to a picture, for example `braids1:'photos/medium-braids.jpg'`. Put the picture files in a `photos` folder next to `index.html`. A style without a photo shows "Photo coming soon".
- **`hours`** is the opening hours text.
- **`reviews`** takes real client comments, for example `[{name:'Thandi', text:'Love my braids!'}]`. Only add reviews that clients have agreed to.

### Photos

The photos currently in the file are embedded inside `index.html`, which keeps it to one file but makes it large. When you replace them, use separate picture files in a `photos` folder as above. Keep each picture under about 500 KB so the page loads quickly on mobile data.

Get permission before putting a client's face on the website. If a client is under 18, ask a parent or guardian.

## Good to know

- **The booking fee is not paid on the website.** Customers pay by bank transfer using the details shown, then send proof of payment on WhatsApp. Check payments before confirming a booking.
- The **goddess** option adds R20 to each braids or twists length chosen. It does not apply to Fulani Braids, Straight Back, Straight Up or Small Lines.
- Messages sent through WhatsApp are not stored anywhere on the website. Keep your own record of bookings.
- Opening hours, reviews and some photos are still placeholders until you add your own.

Created by: Panda.M
