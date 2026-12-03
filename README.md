# Tripura Property Bazar — Phase 1 Frontend Interactive Prototype

**Project Owner:** Chanda  
**Development Agency:** Mabia.in  
**Primary Location:** Tripura, India  
**Technology Stack:** HTML5 + CSS3 + Vanilla JavaScript (ES6+) — Zero backend, zero build tools, zero external runtime dependencies.

---

## Project Structure

```text
pripura-property-selling/
├── index.html                  # Complete single-file HTML5/CSS3/Vanilla JS interactive application
├── README.md                   # Prototype documentation, demo credentials & limitations
└── assets/
    ├── icons/
    │   └── favicon.svg         # Brand icon
    └── images/
        ├── logo.png            # 2:1 Tripura Property Bazar brand logo
        ├── hero-bg.jpg         # Homepage hero background photograph
        ├── banner-sample.jpg   # Promotional company banner image
        ├── fallback.svg        # Fallback image for missing/broken photos
        ├── property-1.jpg      # Sample Land 1 (Indranagar, Agartala)
        ├── property-2.jpg      # Sample Land 2 (Udaipur, Gomati)
        ├── property-3.jpg      # Sample Land 3 (Bishalgarh, Sepahijala)
        ├── property-4.jpg      # Sample Land 4 (Kailashahar, Unakoti)
        ├── property-5.jpg      # Sample House 1 (Kunjaban, Agartala)
        ├── property-6.jpg      # Sample House 2 (Krishnanagar, Agartala)
        ├── property-7.jpg      # Sample House 3 (Dharmanagar, North Tripura)
        ├── property-8.jpg      # Sample House 4 (Belonia, South Tripura)
        ├── property-9.jpg      # Sample Room Rent 1 (Suryamaninagar, Agartala)
        ├── property-10.jpg     # Sample Room Rent 2 (Badharghat, Agartala)
        ├── property-11.jpg     # Sample Room Rent 3 (Ambassa, Dhalai)
        └── property-12.jpg     # Sample Room Rent 4 (Khowai Town)
```

---

## How to Run Locally

1. **Direct Browser Open:** Double-click `index.html` (or drag it into Chrome, Edge, or Firefox). Everything runs directly over `file://` without a server.
2. **Static Hosting / Local HTTP Server (optional):** Upload the entire folder to any shared hosting or static host (Netlify, Vercel, GitHub Pages, cPanel `public_html`), or run `python -m http.server 8080` and open `http://localhost:8080/`.

---

## Demo Login Credentials

> **Security Note:** Frontend authentication is simulated using browser `localStorage` / `sessionStorage` and is **not** secure for production. Server-side authentication, password hashing, and session tokens will be built in Phase 2.

| Role | Email | Password | Capabilities |
| :--- | :--- | :--- | :--- |
| **Demo User** | `user@tripuraproperty.test` | `User@123` | View dashboard, edit profile, submit new properties, upload photos/video, manage & resubmit own properties, view demo payment history. |
| **Demo Administrator** | `admin@tripuraproperty.test` | `Admin@123` | Full Admin Panel: review/approve/reject/suspend/delete properties, manage users, configure per-category listing fees, manage company banners, configure AdSense placeholders, view reports, reset demo data. |

You can also click **Demo Credentials** in the top prototype bar or use the **Fill Demo User / Fill Demo Admin** buttons on the Sign In screen.

---

## Implemented Features

- **Public Portal & Navigation:** Responsive sticky header, mobile slide-over `<dialog>` drawer, bottom mobile quick-action bar, hero search with Tripura location autocomplete (`<datalist>`), category showcase (`Land`, `House`, `Room Rent`), Featured & Latest properties, Why Choose Us, How It Works, About Us, Contact Us, and Footer with Privacy Policy & Terms modals.
- **Listing Directory & Search:** Filter by Category, Buy/Rent, all 8 Tripura Districts & dynamic Subdivisions, Locality/Keyword, Min/Max Price, Min Area, Featured Only, and Sort (`Latest First`, `Lowest Price`, `Highest Price`) with Load More pagination.
- **Property Details:** Image gallery with next/prev arrows, clickable thumbnails, lightbox zoom modal, `<video controls>` player for uploaded MP4 tours, dynamic category specifications, amenities, owner details, WhatsApp contact deep link, direct enquiry modal, favourites toggle, share button, and print-friendly stylesheet.
- **Authentication & User Dashboard:** Registration with duplicate email/mobile check & Indian 10-digit mobile validation, login with Remember Me & Forgot Password simulation, protected User Dashboard with stats cards, ownership-scoped property management, Edit & Resubmit flow for rejected listings, and demo payment logs.
- **7-Step Add Property Wizard:** Category selector, basic details, Tripura district/subdivision/PIN location, category-specific fields (Land / House / Room Rent), photo uploader (up to 10 images <=5 MB each with FileReader + canvas compression, cover selection, removal) & MP4 video uploader (up to 50 MB with live preview), dynamic package selection (`Free`, `Paid`, `Featured`), Save Draft, and Preview & Submit.
- **Administrator Dashboard:** Protected admin route with 14 modules: Overview (stats + CSS bar charts), Manage Properties, Pending Approvals, Approved, Rejected (with required rejection reason modal), Manage Users (search, inspect profile/listings, activate/suspend), Categories toggle, Listing Fee Configuration (`tpb_fees`), Demo Payments log, Company Banner Advertisements CRUD (with simulated impressions & clicks), Google AdSense placeholder toggles, Reports & CSV export, and Website Settings + **Reset Demo Data**.

---

## Simulated Features & Known Frontend-Only Limitations

1. **Browser-Local Database (`localStorage`):** All records (`tpb_users`, `tpb_properties`, `tpb_categories`, `tpb_fees`, `tpb_payments`, `tpb_banners`, `tpb_adsense`, `tpb_settings`, `tpb_favorites`, `tpb_current_user`) exist only in the current browser on the current device and are not shared across visitors.
2. **Media Persistence Limits:** Uploaded photos are compressed via HTML5 `<canvas>` so small images persist in `localStorage`. Uploaded MP4 videos use temporary `URL.createObjectURL()` references that play within the active browser session and reset on full page reload. Phase 2 will store media in cloud object storage (e.g., S3/Cloudflare R2).
3. **Razorpay Payment Demonstration:** Paid & Featured checkouts provide a direct link to the client's Razorpay link (`https://rzp.io/rzp/6VjWeCC`) alongside **Simulate Successful Payment (DEMO)** and **Simulate Failed Payment (DEMO)** buttons. Static HTML/JS cannot verify live Razorpay transactions; API orders, signature verification, and webhooks will be implemented in the backend phase.
4. **Google AdSense Placeholders:** Public pages render `ADVERTISEMENT` placeholder boxes controlled by Admin AdSense settings. No live Google AdSense script is executed in this demo.
5. **Authentication & Security:** Role checks and credentials run client-side for demonstration only and must be replaced with backend authentication and authorization before launch.
