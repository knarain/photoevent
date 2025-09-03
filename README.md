# Photo Event Fullstack (Upgraded)

## What’s inside
- backend/ (PHP API, JWT auth, sample PDF placeholder)
- frontend/ (Next.js + TypeScript + Tailwind + Recharts, all pages styled)
- database/photo-event-schema-seeded.sql (schema + demo data)

## Local run
1) Import SQL in MySQL into DB `photo_event`.
2) Move backend/ to your Apache root as `photo-event-backend/`.
3) Edit frontend/utils/axios.ts baseURL (default http://localhost/photo-event-backend/api).
4) Frontend:
   npm install
   npm run dev
5) Login:
   admin@example.com / admin123

## Deploy (Hostinger)
- Upload backend/api/ to public_html/api/
- Edit public_html/api/config.php (DB + JWT_SECRET)
- Frontend static build:
   npm install && npm run build && npm run export
   Upload frontend/out/* to public_html/

PDF note: sample at backend/storage/sample-invoices/invoice-1001.pdf
