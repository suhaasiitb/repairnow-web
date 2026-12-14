# RepairNow — Static Compliance, Legal & Pricing Website

Static, zero-build-step HTML/CSS website for **RepairNow** (operated by **SatyamLabs Technologies Pvt. Ltd.**), structured for **Razorpay / Cashfree Merchant KYC** and **Google Play Store Compliance**.

## Routes (Static Folder Structure — Returns HTTP 200 on GitHub Pages)
- `/` → `index.html` (Landing + Core Service Pricing + Corporate Contact Us)
- `/pricing` → `pricing/index.html` (Detailed INR Service & Subscription Pricing Catalog + GST & MRP Spare Parts Notice)
- `/privacy-policy` → `privacy-policy/index.html` (IT Act & DPDP Act 2023 Privacy Policy, PCI-DSS Payment Gateway Clause, Grievance Officer, & `#account-deletion` section)
- `/terms-and-conditions` → `terms-and-conditions/index.html` (Service Agreement, Spare Parts Approval, 7-Day Workmanship Warranty, Governing Law: Hyderabad, India)
- `/refund-cancellation-policy` → `refund-cancellation-policy/index.html` (2-Hour Free Cancellation, ₹199 Visit Fee Post-Dispatch Rule, 5–7 Working Days Refund Timeline, & Service Fulfillment Policy)

## Deploy to GitHub Pages (1 Minute)
1. Create a public GitHub repository (e.g., `repairnow-web` or `repairnow.github.io`) and push the contents of this `repairnow-website/` folder to the `main` branch root.
2. In GitHub → **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)` → Click **Save**.
3. *(Optional Custom Domain)* Add a `CNAME` file containing `repairnow.in` (or `www.repairnow.in`) and point your DNS A/CNAME records to GitHub Pages.
4. Submit these live URLs in Razorpay / Cashfree KYC and Google Play Console:
   - Website / Pricing: `https://<your-domain>/` & `https://<your-domain>/pricing/`
   - Privacy Policy: `https://<your-domain>/privacy-policy/`
   - Account Deletion URL (Play Console): `https://<your-domain>/privacy-policy/#account-deletion`
   - Terms & Conditions: `https://<your-domain>/terms-and-conditions/`
   - Refund & Cancellation: `https://<your-domain>/refund-cancellation-policy/`
