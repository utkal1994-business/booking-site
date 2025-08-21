Service Booking & Payment (Static Site)
=====================================

What this zip contains
----------------------
- index.html  : Single page app (no frameworks)
- style.css   : Minimal clean styles
- qrcode.min.js : Small embedded QR generator (MIT)
- app.js      : Logic for form, UPI link, WhatsApp deep-link, QR

Features
--------
- Booking form: name, phone (E.164), service, amount, business name, UPI ID
- UPI deep link + on-page QR for quick payment
- WhatsApp confirmation message prefilled (works without backend)
- Copy preview message

How to use
----------
1) Open `index.html` in any modern browser.
2) Fill the form fields.
3) Click:
   - "Open in WhatsApp" to send the confirmation text.
   - "Pay via UPI" or scan the QR to pay.
4) To customize defaults, edit text inside the inputs in `index.html` or change logic in `app.js`.

Notes
-----
- Customer phone must be in E.164 format (e.g., 919812345678) for wa.me links.
- UPI apps may ignore the amount on some devices; always verify.
- No backend is required.
