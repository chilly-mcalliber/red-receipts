# Red Receipts

The website for Red Receipts, a live cover band for company events and weddings. It is one page with no build step.

## Files

- `index.html`: the whole page, including its styles and script
- `soft/`: black and white photos, shown by default
- `img/`: the same photos in color, shown on hover and in the photo viewer
- `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`: the icon for browser tabs and phone home screens
- `CNAME`: the web address. GitHub Pages needs this file.

## Changing things

All of these are in `index.html`:

- **Songs:** the `songs` list in the script
- **Photos:** the `pics` list in the script. Each photo needs a file with the same name in both `soft/` and `img/`.
- **Price and other facts:** the Planning section
- **Past events and email address:** the Book us section. The address is also in `BOOKING_EMAIL` in the script.

## Booking form

Requests are emailed to the band by [Web3Forms](https://web3forms.com). The key in the script is meant to be public. If the site moves to a new address, update the website in Web3Forms.

## Showing up on Google

Search engines are allowed to list the page. Keep the `googlec5438654ce859f40.html` file: Google Search Console uses it to confirm who owns the site.

## Running it on your computer

```
python3 -m http.server 8000
```

Then open http://localhost:8000.
