# Acadia Canine Academy: public static site

Fee-free public website for **acadiacanineacademy.com**.

Plain HTML + CSS (+ minimal JS for mobile nav and mailto contact form). No build step, no Node server, no Stripe, no auth, no client portal.

## Preview locally

From this folder:

```bash
cd ~/Desktop/aca/site
python3 -m http.server 8080
```

Then open: http://127.0.0.1:8080/

Any free port works (`python3 -m http.server 5500`, etc.). You can also open `index.html` directly in a browser; relative asset paths are used throughout.

## Pages

| File | Nav |
|------|-----|
| `index.html` | Home |
| `about.html` | About |
| `training.html` | Training |
| `puppy-foundation.html` | Training > Puppy Foundations |
| `functional-obedience.html` | Training > Functional Obedience |
| `basic-obedience.html` | Redirects to Functional Obedience |
| `advanced-obedience.html` | Training > Advanced Obedience |
| `behaviour-modification.html` | Training > Behaviour Modification |
| `board-and-train.html` | Training > Board and Train |
| `rehabilitation.html` | Training > Rehabilitation |
| `store.html` | Store |
| `contact.html` | Contact |

Assets live in `assets/` (copied from `../airo-assets/`; originals untouched).

## Hosting

Point the domain (or GitHub Pages / Netlify / Cloudflare Pages / any static host) at **this folder** as the site root. Upload or push the contents of `site/`, not the parent `aca/` folder.

Recommended: set the document root so `index.html` is the homepage and paths like `/about.html` resolve.

## Notes for Ryan

- Public contact address is info@acadiacanineacademy.com (contact page and footer). Inquiry forms deliver to acadiacanineacademy@gmail.com via the mailto in `js/main.js` and the contact form action. Do not list a personal Gmail, and do not send forms to ryan@acadiacanineacademy.com or info@.
- Social: Facebook, Instagram, YouTube, X. See `../SOCIAL_LINKS.md`.
- Puppy Foundations, Functional Obedience, Advanced Obedience and the Monday to Sunday Board and Train Bootcamp are available. Behaviour Modification is still marked Coming Soon. No session prices are posted. Contact us for pricing. Walk-in consultations welcome; in-home sessions anywhere in the Municipality of Clare (farther by request).
- Choosing "Home visit" on the contact form (or opening `contact.html?program=home-visit`) reveals a required home-visit intake. The answers go into the pre-filled email (subject "Home visit request: <dog>, <community>"), kept under about 1800 characters.
- Four paperback books by Ryan R. McKenzie, with free preview PDFs. No Apex Protocol.
