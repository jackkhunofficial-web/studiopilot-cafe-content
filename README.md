# StudioPilot Cafe Content

> A static public landing page plus browser-local admin prototype for a café / restaurant social-media content service.

---

## What This Is

StudioPilot is a **concept project** for delivering polished social-media content (post designs + captions) to cafés and restaurants.  
The site consists of:

- **`index.html`** – a public-facing, static landing page describing the service.
- **`admin/index.html`** – a browser-local admin prototype (the "StudioPilot Admin Order Desk") that runs entirely in your browser with no server.

There is **no live backend**, **no database**, **no authentication**, and **no external API calls**. Everything is static HTML stored in this public GitHub repository.

---

## Live URLs

| Item | URL |
|------|-----|
| Public Landing Page | `https://jackkhunofficial-web.github.io/studiopilot-cafe-content/` (or `https://jackkhunofficial-web.github.io/studiopilot-cafe-content/index.html`) |
| Admin Prototype | `https://jackkhunofficial-web.github.io/studiopilot-cafe-content/admin/index.html`

---

## What Is NOT Connected (Yet)

❌ No backend server or API  
❌ No shared database  
❌ No authentication / login system  
❌ No real AI content-generation API  
❌ No inquiry or order submission form  
❌ No file delivery / download of final assets  
❌ No payment processing  

This repository is a **prototype and design showcase** only.

---

## Repository Structure

```
studiopilot-cafe-content/
├── index.html          ← Public landing page
├── admin/
│   └── index.html      ← Browser-local admin order desk (prototype)
├── docs/
│   └── INTEGRATIONS.md  ← Notes on remaining launch integrations
└── README.md           ← This file
```

---

## Safe Next Steps

If you want to move this from prototype toward a real product, here are low-risk next steps:

1. **Wire up a contact form** (e.g. Formspree, Netlify Forms, or a simple `mailto:`) so visitors can submit inquiries.
2. **Connect a real AI API** (OpenAI, Anthropic, etc.) to generate captions or image ideas.
3. **Add a backend** (Node.js / Express, Python / FastAPI, or a serverless function) to handle orders and file delivery.
4. **Integrate a payment processor** (Stripe, PayPal) for actual transactions.
5. **Set up authentication** if the admin area should be private.
6. **Add real test results / testimonials** once you have working integrations and real clients.

---

## License

This is a public showcase. Feel free to use it as a starting point for your own projects.
