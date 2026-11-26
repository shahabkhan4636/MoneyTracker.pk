# 💰 MoneyTracker.pk — Personal Expense & Budget Tracker

<div align="center">

![Status](https://img.shields.io/badge/status-live-22c55e?style=for-the-badge)
![Offline](https://img.shields.io/badge/works-offline-3b82f6?style=for-the-badge)
![Free](https://img.shields.io/badge/price-100%25%20free-8b5cf6?style=for-the-badge)

**Know exactly where your salary goes. Track income and expenses, set budgets, see charts — 100% private.**

[🚀 **Open Live App**](https://shahabkhan4636.github.io/MoneyTracker.pk/)

</div>

---

## ✨ Why this exists

Most expense apps want an email, a bank connection and a subscription.
This one asks for nothing and still tells you the truth about your spending — the data lives in your browser.

## 🚀 Features

- **Income & expense tracking** with 16 built-in categories (food, rent, transport, bills, salary, freelance…)
- **4 live KPIs** — income, expenses, balance, daily average spend
- **Donut chart** of spending by category, drawn with hand-written SVG (no chart library)
- **6-month bar chart** comparing income vs expenses
- **Monthly budgets per category** with colour-coded progress bars and over-budget warnings
- **Month navigation** — flip back through any month you have recorded
- **Filter & search** by type, category or note
- **Edit or delete** any transaction
- **CSV export** — opens in Excel or Google Sheets
- **CSV import** with a real quoted-field parser (handles commas inside notes)
- **Demo data** button so you can see the whole app working in 2 seconds
- **Auto-persists** everything locally
- **Mobile friendly**

## 🛠️ Tech

`HTML5` · `CSS3` · `Vanilla JavaScript` · hand-rolled **SVG charts** · `localStorage` · custom **CSV parser/serialiser**

Zero dependencies — no Chart.js, no jQuery, no CDN.

## 🔐 Privacy

No account, no server, no tracking. Your financial data is stored only in your own browser and you can export or wipe it at any time.

## 📦 Run locally

```bash
git clone https://github.com/shahabkhan4636/MoneyTracker.pk.git
cd MoneyTracker.pk
# open index.html
```

## 🧪 Tested

31 automated Playwright checks: add/delete/edit, income & expense toggles, category filters, search, month navigation, budget setting, CSV export + import round-trip, wipe, reload persistence, KPI-vs-data maths verification and XSS safety.

## 📫 Author

**Shahab Khan** — Software Engineering, Iqra University, Islamabad
[GitHub](https://github.com/shahabkhan4636) · [Portfolio](https://shahabkhan4636.github.io/Portfolio/)

<div align="center">© 2026 Shahab Khan — Made with ❤️ in Pakistan</div>
