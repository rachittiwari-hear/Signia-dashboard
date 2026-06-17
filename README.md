# 🎧 Signia Sales Console

A product catalogue and sales reference tool for the Signia hearing aid range — enabling sales consultants to browse, filter, compare, and share device details during customer consultations.

---

## 📸 What It Does

A polished, fast-loading product catalogue that lets sales consultants find the right Signia device for a customer in seconds — with filtering, comparison mode, and shareable product links.

---

## ✨ Features

- 🗂️ **Full product catalogue** — all Signia devices with specs and SVG illustrations
- 🔍 **Multi-filter** — filter by series, technology level, and form factor
- ⚡ **Grid / List view toggle** — switch between card layout and compact list
- ⚖️ **Compare mode** — select multiple devices side by side
- 🔗 **Share product** — shareable link or popover for quick sharing
- 🎨 **SVG device illustrations** — auto-generated per device type (RIC, BTE, CIC, ITE, Slim, Active)
- 🔄 **Data refresh** — force-reload product data with live indicator
- 🏷️ **Filter chips** — quick-access active filter tags
- 📊 **Result count** — live count of matching products

---

## 🎧 Device Types Covered

| Type | Description |
|---|---|
| **RIC** | Receiver-in-Canal |
| **BTE** | Behind-the-Ear |
| **CIC** | Completely-in-Canal |
| **ITE** | In-the-Ear |
| **Slim** | Slim tube BTE |
| **Active** | Active lifestyle series |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML, CSS, JavaScript |
| Icons | Tabler Icons (CDN) |
| Fonts | Inter, DM Sans (Google Fonts) |
| Illustrations | Inline SVG (dynamically generated) |

---

## ⚙️ Setup

1. Open `signia_dashboard_v5.html` in any browser — no server needed.
2. To update the product catalogue, edit the product data array in the `<script>` section.

---

## 📁 File Structure

```
signia-sales-console/
└── signia_dashboard_v5.html     ← entire app in one file
```

---

## 💡 Use Case

Sales consultants on the floor use this to:
- Quickly find devices matching a customer's budget and lifestyle
- Compare two or three models side by side before recommending
- Share a product summary with a customer via link
- Reference tech specs without needing printed brochures

---

*Built for internal use · Rachit Tiwari*
