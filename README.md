<img width="2752" height="1536" alt="Image_97jxhf97jxhf97jx" src="https://github.com/user-attachments/assets/21ae7fdb-4b99-4754-9b85-5862047d8f61" />

# WooCommerce KYC ID Verification Plugin

### Secure your checkouts, prevent fraudulent transactions, and manage customer compliance natively in WordPress.

A premium, production-ready WooCommerce security plugin by **[ramerlabs.com](https://ramerlabs.com)**. This tool restricts store checkout capabilities globally, forcing buyers to undergo an identity-vetting validation cycle before their purchasing power is unlocked.

---

## 🚀 Key Features

* **Strict Purchase Gatekeeper:** Automatically locks down checkout access for guest users and unverified accounts, outputting a clear, isolated frontend restriction alert.
* **Expanded Identity Schema Form:** Collects essential profiling details seamlessly: Complete Legal Name, Date of Birth, and Full Residential Address.
* **Dual-File Document Collection:** Dedicated input nodes request independent uploads of both the **Front Side** and **Back Side** of a government-issued ID (Supports `.jpg`, `.jpeg`, `.png`, and `.pdf`).
* **Advanced Data Isolation:** Uploaded IDs are completely isolated from the standard WordPress Media Library and saved to a private subdirectory (`/uploads/ramerlabs_kyc/`) protected by automated `.htaccess` anti-snooping rules.
* **Centralized Admin Control Room:** Review profiles, dates, and live document links in a paginated dashboard table (limited strictly to 10 rows per page, sorted chronologically via `DESC`).
* **Transparent Rejection Logs:** Admins can insert a custom text reason when denying an account. The customer instantly views this rejection note on their frontend profile dashboard so they can correct mistakes and resubmit.
* **API Licensing Framework:** Features an integrated authentication engine mapped to **Product ID 12** for processing remote key handshakes securely with central verification server nodes (`keys.ramerlabs.com`).

---

## 📂 Repository File Structure

```text
ramerlabs-kyc-verification/
├── ramerlabs-kyc-verification.php   # Main unified plugin logic engine, forms, & dashboard
└── README.md                         # Repository documentation and setup guides
