# StudioPilot Cafe Content

> A static public landing page plus browser-local admin prototype for a café / restaurant social-media content service.

---

## What This Is

StudioPilot is a **concept project** for delivering polished social-media content (post designs + captions) to cafés and restaurants.
The site consists of:

- **`index.html`** – a public-facing, static landing page describing the service.
- **`admin/index.html`** – a browser-local admin prototype (the "StudioPilot Admin Order Desk") that runs entirely in your browser with no server.
- **`docs/DEMO_PORTFOLIO.md`** – fictional demo campaign work for a sample café.
- **`docs/OPERATIONS.md`** – honest description of the order lifecycle, intake, QA, channels, and prototype limitations.

---

## What This Is NOT

| Item | Status |
|---|---|
| Live backend | ❌ No server, no API, no cloud |
| Shared database | ❌ `localStorage` only |
| Authentication | ❌ No login, no auth |
| Real AI / automated content generation | ❌ Template-based drafting only |
| Automated lead acquisition | ❌ Manual inquiry entry |
| Payment processing | ❌ Test pricing only |
| Published Fiverr gig or live storefront | ❌ Repository code only |
| Client results or testimonials | ❌ Demo content is entirely fictional |

---

## Project Structure

```
studiopilot-cafe-content/
├── index.html              # Public landing page
├── admin/
│   └── index.html          # Browser-local admin order desk
├── docs/
│   ├── DEMO_PORTFOLIO.md   # Fictional demo campaign for "Ember & Bean"
│   └── OPERATIONS.md       # Honest ops guide & prototype limitations
├── robots.txt
└── README.md
```

---

## Links

| Page | Description |
|---|---|
| [Landing Page](index.html) | Public-facing service page |
| [Admin Desk](admin/index.html) | Browser-local inquiry & order tracker |
| [Demo Portfolio](docs/DEMO_PORTFOLIO.md) | Fictional sample campaign (Ember & Bean) |
| [Operations](docs/OPERATIONS.md) | Honest lifecycle, QA, channels, limitations |

---

## Admin Desk

The admin panel (`admin/index.html`) is **browser-local only**:

- All data lives in `localStorage`. It is **not shared** with any server.
- There is no secure login, no real AI, no payment processing.
- **Do not enter sensitive customer data.** This is a local management prototype only.

Owner must **authorize API keys and third-party services** before any real integrations.
Payment integration is planned for **last** — after content pipeline, QA, and acquisition channels are verified.

---

## Pricing

The prices shown on the landing page and in the admin desk are **test/demo pricing** only and have no connection to any live billing system.

---

## Demo Content

All sample content, testimonials, portfolio items, and campaign copy within this repository are **fictional demo work**. They are not results for any actual client.

---

## Getting Started

1. Clone this repository.
2. Open `index.html` in a browser for the public landing page.
3. Open `admin/index.html` in a browser for the admin prototype.
4. Read `docs/DEMO_PORTFOLIO.md` and `docs/OPERATIONS.md` for full context.

---

Use Control + Shift + m to toggle the tab key moving focus. Alternatively, use esc then tab to move to the next interactive element on the page.
