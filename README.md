# SAP BTP Purchase Approval System — P2P Extension

A frontend prototype for a **SAP BTP (Business Technology Platform) Purchase-to-Pay (P2P) Extension** that simulates a purchase order approval workflow integrated with SAP S/4HANA Cloud via OData and BTP Workflow Service.

## 🚀 Features

- **Dashboard** — KPI cards for pending approvals, approved POs, total spend, and blocked value; quick-review actions; BTP integration status indicators
- **Create Purchase Order** — Multi-step form with vendor selection, material entry, quantity/price inputs, and auto-approval logic (orders ≤ ₹1L auto-approved; above threshold routed to manager)
- **Approval Inbox** — List of pending POs with Approve / Reject actions and a live BTP Workflow trace panel
- **Vendors** — Registered vendor master data with status indicators
- **Audit Log** — Timestamped event trail for all PO creations and approval decisions

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML5, CSS3, JavaScript (ES6+) |
| Styling | CSS Custom Properties (design tokens) |
| SAP Integration (simulated) | SAP BTP Workflow Service, OData v4 (MM Module) |
| Deployment target | SAP BTP, Cloud Foundry (us10 region) |

## 📂 Project Structure

```
sap-btp-purchase-approval/
├── index.html      # Single-file app (HTML + CSS + JS)
└── README.md       # Project documentation
```

## 🔧 Getting Started

### Run Locally

Just open `index.html` in any modern browser — no build step or server required.

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/sap-btp-purchase-approval.git
cd sap-btp-purchase-approval

# Open in browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### Deploy to GitHub Pages

1. Go to your repository **Settings → Pages**
2. Set Source to `main` branch, `/ (root)` folder
3. Save — your app will be live at `https://YOUR_USERNAME.github.io/sap-btp-purchase-approval/`

## 📸 Screens

| Tab | Description |
|---|---|
| Dashboard | KPI overview + recent PO table + BTP status |
| Create PO | Guided form with real-time total calculation |
| Approval Inbox | Pending actions + workflow trace log |
| Vendors | Vendor master list |
| Audit Log | Full event history |

## 🔐 Approval Logic

| PO Value | Workflow |
|---|---|
| ≤ ₹1,00,000 | Auto-approved immediately |
| > ₹1,00,000 | Routed to Manager via BTP Workflow Service |

## 📄 License

MIT License — free to use and modify.
