# Kamau Shop — Marketplace Upgrade

This is the upgraded account-first Kamau Shop website, built on the supplied 20-product GitHub Pages website and original product photos.

## Main files

- `index.html` — customer shopping homepage (login-first gate).
- `product.html` — product detail page.
- `my-orders.html` — customer order history.
- `admin-login.html` — separate private owner sign-in (no customer link on the storefront).\n- `admin.html` — private owner dashboard.
- `auth.js` — Supabase customer authentication and access checks.
- `admin.js` — customer, activity, order and product administration.
- `app.js`, `product.js`, `styles.css` — storefront and shopping interactions.
- `products.json` — supplied 20-product catalogue.
- `assets/products/` — all 20 supplied product images.
- `supabase/schema.sql` — database tables, RLS policies, signup trigger and product seed.
- `supabase-config.js` — add your own Supabase Project URL and public anon/publishable key here.
- `SUPABASE_SETUP.md` — step-by-step setup and deployment guide.

## Important

The website is not connected to a live Supabase project until you complete `SUPABASE_SETUP.md`. Never put a Supabase service-role/secret key in browser code. Email/password sign-in is included; phone login needs an SMS provider configuration. Checkout saves an order to Supabase and then opens WhatsApp. No online payment gateway is connected.


## Email confirmation link

Signup uses Supabase email confirmation links (not numeric OTP codes). The customer sees a confirmation popup after account creation. In Supabase, open **Authentication → Emails → Confirm sign up** and use `Confirm your Kamau Shop account` as the subject. Copy the HTML from `supabase/email-templates/confirm-signup.html` into the template body and save it. The template must use `{{ .ConfirmationURL }}`, not `{{ .Token }}`.
