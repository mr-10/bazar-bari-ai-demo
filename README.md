# Bazar Bari Ai

**বাজার বাড়ি এআই — Bangladesh's friendly online bazaar, reimagined in red.**

Bazar Bari Ai is a mobile-friendly e-commerce demo storefront for Bangladesh. It recreates the layout and shopping flow of a Daraz-style marketplace — header search, categories, flash sale with countdown, product grid, quick view, cart and checkout — rebranded with a red theme and the name Bazar Bari Ai.

> **Demo only.** This is a design recreation built with sample products and prices. It is not affiliated with Daraz, Alibaba, or Lazada, and no real orders or payments happen here.

## Live demo

https://mr-10.github.io/bazar-bari-ai/

## Features

- Header with logo, live search, and cart with item count
- Category navigation: Electronics, Fashion, Home & Living, Beauty, Groceries, Sports, Mobile Phones, Appliances
- Hero banner and benefits strip (cash on delivery, easy returns, fast delivery)
- Flash sale section with a live countdown timer
- Product grid with 12+ sample Bangladeshi products — prices in ৳, discount %, star ratings, sold counts
- Product quick view — tap any product for details
- Working cart — add and remove items, change quantities, live totals
- Checkout — Cash on Delivery, bKash, Nagad (demo, no real payment)
- Tagline reveal, how it works, FAQ, and footer with contact links
- Bangla-first copy with English, fully responsive down to 390px

## Tech

- Single self-contained `index.html` — plain HTML, CSS and JavaScript, no build step, no backend
- Poppins typeface with system Bengali fallback
- Flat red theme (`#E00000`), no gradients, no external images

## Run locally

```bash
# any static server works, for example:
python3 -m http.server 8000
# then open http://localhost:8000
```

Or just open `index.html` directly in a browser.

## Project structure

```text
bazar-bari-ai/
├── index.html    # the whole storefront (self-contained)
├── README.md
├── LICENSE
└── .gitignore
```

## License

MIT — see [LICENSE](LICENSE).
