# Khata Ledger — Bank Statement Reader

Turn any bank statement into a clean, categorised sheet — right in your browser.

## 🔐 Privacy First

Everything runs **locally on your device**. Your statement is never uploaded to a server. Process sensitive financial data with confidence.

## ✨ Features

- **Upload & Parse**: Accepts PDF statements or CSV/XLSX exports from your bank
- **Auto-Categorize**: Intelligent keyword matching categorises transactions instantly
- **Editable Categories**: Wrong categorisation? Click any dropdown in the table to fix it — totals update in real-time
- **Visual Summary**: See total credits, debits, net movement, and a breakdown of spending by category
- **Export Results**: Download your categorised ledger as CSV or Excel for further analysis

## 📋 Supported Formats

- **PDF**: Bank statements (text-based PDFs only; scanned/image PDFs won't work)
- **CSV**: Generic bank exports or comma-separated files
- **XLSX**: Excel sheets from your bank or exported reports

## 🚀 How to Use

1. Open `index.html` in any modern web browser
2. Drag your statement file into the upload box, or click to choose a file
3. Wait for the parser to extract transactions
4. Review and edit categories as needed
5. Export as CSV or Excel when ready

## 🏷️ Built-In Categories

- Salary
- UPI/Transfer
- ATM Withdrawal
- Rent
- GST/Tax
- Interest
- Shopping
- Food & Dining
- Utilities
- Fuel
- Investment
- Loan/EMI
- Refund
- Other

## 🎨 Design

Built with a vintage passbook aesthetic — cream paper background, navy accents, and monospace numbers for clarity.

## 📦 Deployment

No backend required. Serve `index.html` from any static host:
- **GitHub Pages**: Push to your repo and enable Pages in Settings
- **Vercel/Netlify**: Connect your repo for instant deployment
- **Any static host**: Upload the single HTML file

## 🛠️ Tech Stack

- **PDF parsing**: pdf.js
- **Excel export**: xlsx
- **Styling**: CSS custom properties with vanilla CSS
- **JavaScript**: Vanilla JS (no frameworks)

## 📝 License

Free for personal use.

---

**Khata Ledger** — Process bank statements locally. No servers, no tracking, no upload.
