# Operations Guide — StudioPilot Cafe Content

> **⚠️ HONEST ASSESSMENT**
> This document describes the real, current state of the StudioPilot project. There are no illusions here.

---

## 1. Order Lifecycle (Honest Description)

Because there is no backend, no API, and no automation, the "order lifecycle" is entirely manual and happens inside the admin prototype's `localStorage`.

| Stage | What Actually Happens |
|---|---|
| **1. Inquiry Received** | The owner manually types a business name, contact, source, and brief into `admin/index.html`. The record is saved to the browser's `localStorage`. |
| **2. Brief Reviewed** | The owner reviews the brief locally. There is no email, no notification, and no way to share this with a team. |
| **3. Offer Sent** | The owner manually composes an offer (via email, DM, or in person). This is **not automated** by any system. |
| **4. Order Confirmed** | The owner clicks a button in the admin desk to change the status to "Order confirmed." No contract, no payment, no signature. |
| **5. In Production** | The owner manually creates content using design tools (e.g., Canva, Figma, Photoshop) and writes captions in a text editor. The admin desk has **no design tools, no image generation, no AI** — it is a tracking spreadsheet. |
| **6. Client Review** | The owner sends the content to the client manually (email, shared folder, DM). |
| **7. Delivered** | The owner clicks a button to mark the status as "Delivered." No automated delivery system exists. |
| **8. Closed — No Sale** | The owner marks the inquiry as "Closed — no sale" if the client declines. |

---

## 2. Intake Fields

The admin desk captures the following fields for each inquiry (all manual entry):

| Field | Required? | Description |
|---|---|---|
| **Business Name** | Yes | The café/restaurant name |
| **Contact / Username** | Yes | How the owner reaches the client |
| **Source** | No | How they found the owner (e.g., "Instagram DM", "referral", "Fiverr") |
| **Brief** | No | The client's project brief in free-text form |
| **Status** | Auto | Defaults to "New inquiry" |
| **Package** | No | Package selection (Basic / Standard / Premium) — **fictional test packages only** |
| **Agreed Price** | No | **Test pricing only** — no billing integration exists |
| **Notes** | No | Free-text internal notes |

---

## 3. Human QA Checklist

Since there is no automated quality assurance, the owner should manually verify each piece of content before delivery using this checklist:

- [ ] **Visual consistency** — Does the post match the client's brand colors, fonts, and style?
- [ ] **Spelling & grammar** — Are all captions free of typos?
- [ ] **Caption accuracy** — Does the caption factually represent the client's offering?
- [ ] **CTA clarity** — Is the call-to-action clear and actionable?
- [ ] **Alt text** — Is descriptive alt text provided for accessibility?
- [ ] **Hashtags** — Are relevant hashtags included (3 brand + 5–8 discovery)?
- [ ] **Platform formatting** — Is the image sized correctly for the target platform (e.g., 1080×1080 for Instagram)?
- [ ] **Client approval** — Has the client explicitly approved the content?

> **Note:** This checklist is a **manual process**. No tool or script enforces it.

---

## 4. Delivery Checklist

Before any content is sent to a client, the owner should verify:

- [ ] All posts in the batch are complete (designs + captions + alt text).
- [ ] The content calendar has been shared with the client for review.
- [ ] File formats are correct (PNG/JPG for static, MP4 for video).
- [ ] The client has been notified and given access to the content.
- [ ] A follow-up date has been set for the next batch.

---

## 5. Compliant Inbound Acquisition Channels

Since there is **no automated lead acquisition**, all inquiries come from manual, compliant sources. The following are acceptable channels:

| Channel | How It Works | Compliant? |
|---|---|---|
| **Instagram / Facebook organic** | The owner posts content on their own profile that showcases their work. Interested clients DM them. | Yes |
| **Word of mouth / referrals** | A satisfied client refers another business owner. | Yes |
| **Direct outreach (DM / email)** | The owner sends a polite, personalized message to a potential client. | Yes (if personalized, not spammy) |
| **Local networking** | The owner attends local business events and hands out business cards. | Yes |
| **Google Business Profile** | The owner sets up a Google Business Profile so local cafés can find them. | Yes |
| **Freelance platforms** | The owner creates a profile on platforms like Fiverr or Upwork. | Yes (if they actually create a gig) |
| **Email cold outreach** | Sending generic, unsolicited bulk emails. | Warning: Comply with CAN-SPAM/GDPR — include unsubscribe, physical address, and honest opt-out. |

> **Do NOT** use scraped email lists, bot-generated DMs, fake testimonials, or paid ads claiming services that don't exist.

---

## 6. Exact Limitations of the Current Prototype

This section lists **every** thing that is **not** live, **not** real, and **not** automated. Be honest with anyone who asks:

### Not Live

1. **No backend server** — There is no cloud function, no API endpoint, no database server.
2. **No shared database** — Data lives only in `localStorage` of the browser where it was entered. It is not shared between users or devices.
3. **No authentication** — There is no login, no password, no session management. Anyone with the URL can open the admin desk.
4. **No real AI** — The caption templates in the admin desk are **manual templates only**. No machine learning, no LLM, no automated content generation.
5. **No payment processing** — Prices shown ($49, $99, $199 on landing page; $15, $29, $49 in admin) are **test/demo pricing**. No Stripe, PayPal, or any payment gateway is integrated.
6. **No automated lead acquisition** — There is no system that finds, captures, or qualifies leads. All inquiries are manually entered by the owner.
7. **No published Fiverr gig** — This repository does not contain a live Fiverr gig. If the owner creates one, it is a separate action outside this codebase.
8. **No real testimonials** — Any testimonials on the landing page or portfolio are **fictional demo content**.
9. **No API keys** — The owner must manually authorize any API keys (e.g., Instagram Graph API, OpenAI, Mailchimp) before they can be used.
10. **No cross-posting** — There is no system that posts to Instagram, Facebook, or any platform automatically.

### What IS Live

1. **Static HTML landing page** (`index.html`) — A real, viewable web page.
2. **Browser-local admin desk** (`admin/index.html`) — A real, interactive interface that tracks inquiries in the browser's localStorage.
3. **Documentation** (`docs/DEMO_PORTFOLIO.md`, `docs/OPERATIONS.md`) — Real markdown files describing fictional demo content and honest operational limits.
4. **This repository** — A real public GitHub repository with a commit history.

---

## 7. Pricing Disclaimer

The prices displayed on the landing page and in the admin desk are **test/demo pricing only**:

| Landing Page | Admin Desk |
|---|---|
| Basic: $49/mo | Basic: $15 |
| Popular: $99/mo | Standard: $29 |
| Premium: $199/mo | Premium: $49 |

> These prices have **no connection to any live billing system**. They are placeholders for demonstration purposes. The owner must set real prices when launching.

---

## 8. Owner Responsibilities

Before launching this project beyond the prototype stage, the owner must:

1. **Authorize API keys** for any third-party services (Instagram, Facebook, AI, email).
2. **Build or integrate a backend** if shared data across users is needed.
3. **Set up authentication** if multiple team members need access.
4. **Integrate payment processing** (Stripe, PayPal, etc.) — this should be the **last** step, after content pipeline and QA are verified.
5. **Remove or replace all fictional content** with real client results (with permission).
6. **Create a real Fiverr gig or website** if the goal is to sell services.
7. **Ensure compliance** with CAN-SPAM, GDPR, and platform-specific terms of service.
