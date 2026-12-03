# Samastha DPST Solutions
Local website starter using the approved homepage reference. No third-party dependencies or API keys required. Node.js 20+ recommended.

## Run in VS Code
1. Extract the ZIP and open the `samastha-dpst-solutions` folder in VS Code.
2. Open Terminal > New Terminal.
3. Run `npm run dev`.
4. Open http://localhost:3000. Stop with Ctrl+C.

## Edit
- `public/index.html`: shared navigation and footer.
- `public/styles.css`: layout, theme and responsive design.
- `public/app.js`: page content, service categories, project filtering and enquiry form.
- `public/assets/`: image assets cropped from the supplied reference (no new images generated).
- `server.mjs`: local HTTP server and enquiry validation/storage.

Enquiries are persisted to `data/enquiries.jsonl` (excluded from Git and public serving). This is a local development system, not a public production backend. Before deploying, implement authenticated administration, a production database, spam/rate limiting, privacy and retention policies, email delivery and HTTPS. Contact details, portfolio claims and company registration should be verified before publication. Projects are explicitly marked example concepts. The hero uses a static reference-derived illustration with a CSS entrance animation, not a true interactive 3D model. Replace with original GLB models later if desired.

## Checks
`npm run lint`, `npm run build` (syntax checks; no bundling required), `npm test` (HTTP integration tests). Browser visual testing is separate.

## Product store (V77)

The Products page starts empty. To add actual products, set a strong, unique administrator password (minimum 12 characters) in the terminal before starting the server. Windows PowerShell:

```powershell
$env:SHOP_ADMIN_PASSWORD = 'replace-with-your-own-long-unique-password'
npm run dev
```

Open http://localhost:3000/products and click the profile icon, then sign in. Add a product, upload a clear JPEG/PNG/WebP (up to 5 MB), set the price in whole INR and stock, and choose Publish. Drafts are private. The administrator can edit or delete products and review order enquiries. Customers can search/filter products and manage a browser-persisted cart. Order enquiries are stored with server-calculated prices; no payment is collected and stock is not reserved by an enquiry. The public product details and prices are supplied only by the administrator.

The store uses private local files in `DATA_DIR` (default `data/`), including uploaded images; back up this directory and use a persistent disk for deployment. Run a single server process. Admin sessions are in memory and expire after eight hours or on restart. Set `NODE_ENV=production` and use HTTPS in production (secure session cookies). The existing server binds to localhost; a properly configured HTTPS reverse proxy is required for public deployment. The local file storage and in-memory session/rate-limit design is not suitable for multiple replicas or ephemeral serverless hosting without migration. No payment gateway, delivery automation, or email notifications are connected.
