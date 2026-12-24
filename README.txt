PEDRO Premium Skin for Men - website project
Open index.html in a browser. Keep the folders next to it:
  images/                      product + hero images
  assets/testimonials/        customer photos used in the testimonial carousel (customer-01.jpg ... customer-16.jpg)
Customer showcase: two-row infinite testimonial carousel on the Home page. Edit names/quotes in the TESTIMONIALS list in index.html.
To swap a photo, overwrite the matching file in assets/testimonials/ (480x600 recommended).

FDA notification documents: assets/fda/ (official scans supplied by the owner, unaltered). Opened from 'View FDA notification' on each product page.

Review avatars: assets/reviews/ (cropped from the customers' own screenshots). Edit review text/stars in the REVIEWS array.

Videos: assets/videos/ (your 4 MP4 files, unchanged apart from fast-start packaging, plus a poster frame each). Edit captions in the PV_VIDEOS array.

MOBILE APP REDESIGN (v24)
Phones (<=640px) now get a shopping-app layout: sticky header with search, hero banner, category rail, Buy 1 Take 1 deal card,
2-column product grid, product-page sticky buy bar, cart/checkout polish and a fixed bottom nav (Home, Shop, How to Use, Cart, Messenger).
Desktop/tablet layout is unchanged. Cart, checkout, shipping, prices, promo rules, email endpoint and testMode were not modified.
index.html now has a proper doctype, charset and viewport tag, and the product photos moved out of the HTML into images/products/
(640px copies are used on phones). images/hero-set.webp and images/full-routine-set.webp are optimised copies; the original .jpg files are kept.
Mobile CSS is the block starting "v24 MOBILE SHOPPING APP SHELL" at the end of the <style> section.

COMPACT SHOP GRID (v25)
Shop page on phones: small square product images, 3 per row (2 per row under 360px); tablets 4 per row. Full Set is a wide tile, Buy 1 Take 1 stays full-width. Desktop unchanged. CSS block: "v25 COMPACT SHOP GRID" at the end of <style> in index.html.

PROMO IMAGES (v26)
The Buy 1 Take 1 box, the Full Set card and the Full Set product page use your uploaded Rejuvenating Set photo:
images/products/setp.webp (portrait, whole shot) and images/products/set.webp / set-640.webp (same photo on a dark blurred 4:3 backdrop so nothing is cropped).
The old photo is kept as setold.webp; the Home mobile hero banner still uses it.

BUY 1 TAKE 1 TEXT (v27)
The promo copy is built in offerCard() in index.html; styles are in the "v27 BUY 1 TAKE 1 PROMO TEXT" CSS block. Prices are not typed in: they come from the offer price (805) and the Full Set price (470).

v28: the "PEDRO BUY 1 TAKE 1 BOX" title is hidden visually (kept for screen readers/cart name); the headline is BUY 2 BOXES FOR ONLY P805!

Removed the BUY 1 TAKE 1 badge and the 1 PAID / 1 FREE labels from the offer card (Home Featured Offers and Shop).

v29: mobile hero banner on Home now uses images/hero-set.webp (same photo as desktop).

v30: WHAT CUSTOMERS SAY has a language switch (English / Tagalog / Taglish / Original Bisaya). Translations and labels: REVIEWS[].tr and RVT in index.html. Choice is remembered (localStorage pedro_lang). Remove the Original chip by deleting the "orig" entry from LANGS.

v31: Tagalog rewritten in plainer, more Filipino wording (REVIEWS[].tr.tl and RVT.tl in index.html).

ORDER MANAGEMENT (admin.html)
- Upload this WHOLE folder to your GitHub repo (index.html, admin.html, vercel.json, images, assets). Vercel redeploys automatically.
- Admin page: https://pedroskincareformen.vercel.app/admin.html  (password is set in Apps Script > Script properties > ADMIN_PASSWORD).
- Backend and full setup steps: see pedro-email-setup/SETUP-EMAIL.md (separate download; do not upload it to the website).
