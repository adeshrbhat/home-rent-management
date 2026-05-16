# 🏠 Home Rent Billing System

A clean, single-page web application for generating and printing monthly rent receipts for tenants. Built with pure HTML, CSS, and vanilla JavaScript — no frameworks, no dependencies, no backend required.

---

## ✨ Features

- **Tenant Information Entry** — Capture tenant name, house/flat number, and billing month
- **Smart Billing Calculator** — Computes total rent using base rent, water usage, and other charges
- **Water Meter Tracking** — Calculates water charges from previous and current meter readings
- **Auto Bill Number** — Generates a unique invoice number based on the current date and time
- **Printable Receipt** — Clean, professional rent receipt layout ready for printing or saving as PDF
- **Input Validation** — Prevents invalid entries (negative values, reversed meter readings, empty fields)
- **Responsive Design** — Works on desktop and mobile screens
- **Zero Dependencies** — No npm, no build step, no server needed

---

## 📸 Preview

> _Input form → Generate Bill → Print as PDF_

| Step 1 — Tenant Info & Billing Parameters | Step 2 — Generated Rent Receipt |
|---|---|
| Fill in tenant details and meter readings | Formatted receipt with itemized breakdown |

---

## 🧮 Billing Formula

```
Total = Home Rent + (This Month Reading − Previous Month Reading) × Cost per Litre + Other Charges
```

| Field | Description |
|---|---|
| `HR` | Monthly base rent (₹) |
| `PWM` | Previous month water meter reading (Litres) |
| `TWM` | This month water meter reading (Litres) |
| `WC` | Cost of water per litre (₹/L) |
| `O` | Other charges — maintenance, miscellaneous (₹) |

---

## 🚀 Getting Started

No installation required. Just open the file in a browser.

```bash
# Clone the repository
git clone https://github.com/your-username/home-rent-billing-system.git

# Open the app
cd home-rent-billing-system
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

Or simply **double-click** `index.html` to launch it in your default browser.

---

## 📁 Project Structure

```
home-rent-billing-system/
└── index.html      # Complete app — HTML + CSS + JS in one file
```

---

## 🖨️ Printing / Saving as PDF

Once the bill is generated:
1. Click **"Print / Save as PDF"**
2. In the print dialog, choose **"Save as PDF"** as the destination
3. The form section is automatically hidden — only the clean receipt is printed

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Structure and layout |
| CSS3 | Styling, grid layout, print media queries |
| Vanilla JavaScript | Bill computation, validation, DOM manipulation |
| Google Fonts | Playfair Display, DM Mono, DM Sans |

---

## 📋 How to Use

1. **Step 1 — Tenant Information**
   - Enter the tenant's full name
   - Enter the house or flat number (e.g. `A-204`)
   - Enter the billing month (e.g. `June 2025`)

2. **Step 2 — Billing Parameters**
   - Enter the monthly home rent amount
   - Enter the previous and current water meter readings in litres
   - Enter the cost of water per litre
   - Optionally add any other charges (maintenance, etc.)

3. Click **"Generate Bill →"** to view the formatted receipt

4. Click **"Print / Save as PDF"** to save or print the receipt

5. Click **"← New Bill"** to go back and generate another bill

---

## ✅ Validations

- Tenant name, house number, and billing month are required
- Home rent, water readings, and water cost per litre are required
- Current meter reading must be ≥ previous reading
- No negative values allowed

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙋‍♂️ Author

**Adesh R Bhat**  
B.E. Computer Science & Engineering  
The Oxford College of Engineering, Bengaluru (VTU)  
GitHub: [@adeshbhat](https://github.com/adeshbhat)
