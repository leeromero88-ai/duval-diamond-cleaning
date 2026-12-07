# Duval Diamond Cleaning Services LLC — Website
Live Demo: https://duval-diamond-cleaning.vercel.app/

Static one-page site (HTML + CSS + a little JavaScript). No build step.
## Features

- Quote calculator
- Real before / after photos
- Moving testimonials
- Click to call and WhatsApp
- Black & gold design matching the logo

**Business:** Duval Diamond Cleaning Services LLC — residential & commercial cleaning
**Phones:** 954-709-4328 · 754-234-8507
**Email:** infoSertune2003@gmail.com
**Style:** black & gold, matching the logo

## Structure

```
index.html      the whole site (styles and script included)
img/logo.png    header / footer logo
img/logo-full.png  hero logo (with phone + Residential • Commercial)
img/swoosh.png  decorative gold swoosh
```

## Run locally

Open `index.html` in any browser, or:

```
python3 -m http.server 8000
```

## Deploy (Vercel)

1. Push this folder to a new GitHub repository.
2. In Vercel: **Add New → Project → import the repo**.
3. Framework preset: **Other**. Leave build command and output directory empty.
4. Deploy. Add the client's custom domain under **Settings → Domains**.

## To do

- [ ] Confirm services list with the owner
- [ ] Confirm email address
- [ ] Add service area, hours and photos
- [ ] Decide on Spanish version
- [ ] Connect the quote form to a form service (e.g. Formspree) instead of `mailto:`
