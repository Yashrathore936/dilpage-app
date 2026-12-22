# Digital Gift Website — Total Blueprint
*(Cutiepage.in ke public pages + Yash ke login screenshots se analyze karke banaya gaya. Hamari website original naam, original templates, original artwork aur original text ke saath same-style me banegi — unka brand/design copy nahi hoga.)*

## 1. Business model
- User ready-made template choose karta hai, photos/naam/message/music add karta hai, one-time payment karta hai, private link milta hai jo WhatsApp par share hota hai.
- Occasions: birthday, anniversary, love, festival, invites, wedding, apology, friendship, thank you, new year, Christmas, farewell, proposal, Rakhi, Bhai Dooj, Valentine's, Durga Puja, Navratri.
- Prices: templates Rs 29–499 one-time; mini pages Rs 49; typical Rs 99–199; 3D worlds Rs 149–199; wedding invite Rs 499; bundles (logged-in): Cutie Pack Rs 1,499, Mini Pack Rs 349.
- Plus subscription: Rs 99/3 months — 30% off pages, 1 free AI song/month, add-ons free, no auto-renewal, non-refundable. Plus Pro Rs 999/year (coming soon).

## 2. Public website (marketing site)
- Announcement bar (users/orders claim), sticky header (logo, Get Plus, menu), hero (rotating recipient words, live counter, BOGO offer, CTA + template carousel).
- Featured products carousel, template rail (card: preview, New badge, rating, price + Plus price, Explore / Make buttons), sister-products grid, how-it-works (3 steps), creators/reviews, password + own-domain cards, FAQ accordion, final CTA, just-added, newsletter, footer (Product/Company/Support/Resources), floating Spin wheel + AI chat mascot.
- Pages: home, /products (category/product toggle, filters, pagination), category pages (8), SEO landing pages (~25), template detail (~65), pricing, how-it-works/help + tutorials, reviews, about, collab/earn (creator marketplace), careers, corporate gifting, contact, blog (~23), guides (~21), legal (privacy, terms, refund, copyright, creator terms).
- Design: cream background #FFF8EC, navy text #1E1650, violet primary #7C4DFF, yellow #FFC93C, pink #FFD9E8, pastel cards; rounded bold sans font; big-radius cards (24–32px), pill buttons, sticker shadows, badges; kawaii illustrations; rotating hero text, carousels, live counter, accordions.

## 3. Login system
- Options: Google, WhatsApp number, email OTP code, email+password. Alag signup nahi — first login par account banta hai.
- Editor + preview bina login ke; login mandatory: checkout/go-live, dashboard, Plus purchase, creator area.

## 4. Dashboard (login ke baad) — screenshots se verified
- Alag subdomain (dash.) par app-jaisa dashboard, white/light-grey design, purple accent.
- Bottom nav: Your pages, Templates, Invites, Orders, More.
- Your pages: drafts + live pages list; empty state card + Explore templates button.
- Templates: search bar, All categories dropdown, Featured sort dropdown, 81 results (bundles included), bundle cards with savings claim.
- Invites: guest-tier pricing + personal link per guest + RSVP headcount management. Navratri Rs 149/5 guests, Rs 399 unlimited; Party Rs 149/15, Rs 349 unlimited; Wedding Rs 499/50, Rs 999 unlimited; Corporate Rs 299/50, Rs 699 unlimited. Proposal aur invite alag flows. Festive maroon/gold card design.
- More menu: CutieCoins, Refer & earn, Account, BioMochi (external), Delete account, Logout.
- Refer & earn: Rs 25 per friend purchase; friend ko 20% off + 10 coins (Rs 99+ orders, no friend limit); personal link + code (checkout par bhi kaam karta hai); stats cards — Clicks, Joined, Bought, Earned.
- AI chat mascot dashboard me bhi floating.

## 5. Editing system
- Wizard (bina login): kiske liye hai (naam) -> tumhara naam -> photo upload slots -> personal message; har step Skip, progress bar, "Edit everything myself" + Advanced editor options.
- Preview watermark ke saath; change design/content options.
- Make-your-own editor: 250+ drag-and-drop blocks (claim).
- AI maker: Website/Song toggle, For/From naam, memory/prompt, occasion/style, free preview.

## 6. Payment system
- Checkout sheet: order summary, BOGO (Rs 149+ page par dusra free), Plus upsell, add-ons — custom link naam, digital bouquet Rs 2, Instagram flex Rs 19, unlock all designs Rs 69 + coins, template protection Rs 40, 3D QR Rs 10 (pre-ticked), scheduled open Rs 9, send-for-me Rs 15, song Rs 30.
- Fields: naam, email, WhatsApp number, coupon code. Example: Rs 179 + Rs 10 QR = Rs 189.
- Methods: UPI, Visa/Mastercard/RuPay, PayPal (international). Prices tax-inclusive lagte hain.
- Password protection har page me included; own domain Rs 20 one-time setup, HTTPS handled.

## 7. Sister products
AI song (Rs 49 se), digital book (Rs 299 se), AI video editor, link-in-bio, notes/photos space, business website builder, free games, choose-the-ending stories, free digital bouquet, QR studio, corporate gifting, creator marketplace, physical gifts (coming soon).

## 8. Extras
Daily spin-and-win (Rs 10–50 off codes, Rs 99+ templates, 2 din valid), sale/BOGO banners, live counter, newsletter, Android app, Instagram/LinkedIn.

## 9. Policies (clone ke liye notes)
- Live page link jiske paas ho wo khol sakta hai; page password hashed store.
- Kharida template dobara use ho sakta hai; mini pages sirf Plus active rehne tak live.
- Digital goods / Plus generally non-refundable.

## 10. Abhi verify karna baki hai (screenshots/test payment se)
- Orders page, Account page, CutieCoins page (coins earn/spend rules), Refer page ka neeche wala hissa.
- Templates ke category/sort dropdown options.
- Editor ke har step ke fields, Advanced editor ke tools (fonts/colors/stickers/blocks/music), make-your-own canvas.
- Draft banne ke baad Your pages card + uske options (edit/share/delete/analytics).
- Logged-in checkout + Plus page, AI chat screen.
- Payment ke baad: gateway page, success page, link delivery (WhatsApp/email/dashboard), invoice, BOGO claim, edit-after-purchase, refund flow. (Chhota test payment, Yash ki permission se.)

## 11. Build order (hamari original website)
1. Brand + design system + marketing site (home, pricing, help, blog/guides, legal)
2. Template gallery + detail/demo + category/SEO pages
3. Wizard editor + preview + public gift page (slug, password, scheduled open, QR)
4. Auth (Google, WhatsApp OTP, email OTP/password) + dashboard (bottom nav, your pages, orders, account)
5. Checkout (UPI/cards/PayPal, add-ons, coupons, BOGO, Plus, coins) + referral system
6. Invites system (guest tiers, RSVP headcount)
7. Media upload/storage/CDN + music; admin CMS (templates, prices, sales, spin codes, reviews)
8. Creator marketplace + payouts; AI maker/song/video; chat widget; spin promo; newsletter; analytics
9. Sister products subdomains par; mobile app

## 12. Suggested tech stack
Next.js/React + Tailwind; Node API; PostgreSQL (Prisma); Redis (counters/queues); S3-compatible storage + CDN; Razorpay/Cashfree + PayPal; Auth.js/Firebase + WhatsApp OTP provider; Three.js (original 3D scenes); wildcard domains + automated HTTPS; Vercel/Cloudflare hosting.

## 13. Screen recording se verified (22 Dec 2026, desktop view)
- Seasonal hero theme (Christmas: snow, animated Santa sleigh, decorated tree, gifts); announcement bar ke messages rotate hote hain (sale, new product, users/orders, launch, ready-in-30-seconds); hero recipient words rotate (anyone/her/him/sister/brother); live counter badhta rehta hai.
- Desktop layout: top nav (Home, All products dropdown, How it works, Reviews, Contact, Get Plus, Login, Make yours); featured products 2-column bade pastel cards with 3D mascots; Plus benefits expandable rows; template grid 4-column; sister products 4-column; stats section animated counters (4.94/5 rating, 1,00,000+ users, 30,000+ pages/orders) with floating phone mockup + feature chips (password lock, plays your song).
- How it works = 6 steps, har step par Hindi vertical video tutorial modal (Back/Next, progress): 1 Pick a template, 2 Make it yours, 3 Sign in, 4 Pay, 5 Make it live, 6 Share it. Alag se custom video (29 sec) aur custom song (33 sec) tutorials.
- Editor structure (tutorial se): template draft screen with sections — Music, Shared Media, Intro, Song Card; fields (naam, message, final heading/message, extra paragraph, salutation); photo crop/choose; live phone preview saath-saath update; bottom bar: page ready to share + price + Make it live button; draft device par saved.
- Sign in sheet: Google, WhatsApp, email + send code, password option, captcha (verify you are human); signed-in success state.
- Payment sheet: order summary (template, one-time payment, lifetime link, unlimited edits, password lock), method choice — UPI/Indian cards & netbanking vs International card, "Slide to pay" slider button, Change option; payment successful screen with unlimited-edits note.
- Make it live (payment ke BAAD): custom address/slug choose karo (subdomain-style link), page password set karo, More options expandable, Make it live button, "You're live" success card.
- Share screen: QR code + Download QR, live link, Copy link, Share button, WhatsApp + Open page buttons; password saath me batana hota hai.
- Custom video flow: occasion choose, who is it for (relation + dono ke naam), up to 28 photos, style choose, preview with timeline editor (Simple/Advanced, photo/size change, aspect options), Get my video + pay, watermark-free download.
- Video studio subdomain: template gallery with search, categories (e.g. Lyric edits), free templates, Make it free.
- Custom song flow: story voice (up to 2 min) ya type, kisi bhi language me; naam + mood (Romantic/Happy/Soft/Party/Emotional/Funny); lyrics free me generate, lines editable; phir song banane ka payment.

## 14. Dusri recording se verified (22 Dec 2026, mobile dashboard)
- Dashboard bottom nav har screen par: Your pages, Templates, Invites, Orders, More; AI chat mascot bubble har screen par.
- Templates (dashboard): search, category + sort dropdown, 2-column grid, bundle cards pehle (pack Rs 1,499, mini pack Rs 349), phir templates price + category ke saath.
- Orders: empty state — trust line, "order something" card, Explore templates button.
- More sheet: Your pages, Templates, Invites, Orders, Coins, Refer & earn, Account, link-in-bio (external), Delete account, Logout.
- Coins page: balance hero (gift illustration, 0 coins), Earn list — mobile number add 10 coins, email add 10, refer friends 10 (first purchase par), first page banao 5, review likho 5, Instagram follow 5. Redeem: 100 coins = Rs 10 off, 500 = Rs 50, 1,000 = Rs 100; steps — earn karo, 100 coins minimum, checkout par apply. Start earning button.
- Refer & earn poora page: Rs 25/purchase, friend 20% off + 10 coins, Rs 99+ orders, personal link + code copy/share, stats (Clicks/Joined/Bought/Earned), How it works 3 steps (share link, friend buys, you earn — withdraw ya next page me use), Your referrals list empty state.
- Account page: profile photo + naam + edit, "No Plus yet" upsell card + Get Plus, Details card (display name, email verified badge, Save changes), WhatsApp number for updates + Add, Security (change password), referral code + Copy.
- Delete account: confirmation sheet, permanent warning, DELETE type karke confirm, Cancel / Delete buttons. Logout sheet: naam/email, Log out / Stay signed in.
- AI chat assistant: greeting, message input + image attach + send, quick chips (Birthday gift, Anniversary, I'm sorry, Just because), phir guided flow — occasion, website ya song, kiske liye hai (naam), kiski taraf se hai; chips se jawab.
- Editor (mobile): interactive gift-page preview (tap-to-open envelope/letter, confession screens, final question Yes/No), sections list (Intro, Reasons, Final Question, Song, Shared Media), har section ke fields, song library se choose ya upload, photo grid add, preview + make-it-live price bar.
