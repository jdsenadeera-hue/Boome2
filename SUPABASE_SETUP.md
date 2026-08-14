# Boome.lk Supabase setup

1. Create a Supabase project.
2. Run `supabase/schema.sql` in Supabase SQL Editor.
3. Copy `.env.example` to `.env.local`.
4. Set:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `ADMIN_PASSWORD` (default requested password: `boome2026`)
5. Run `pnpm install` and `pnpm dev`.

The browser never receives the Supabase service-role key. Registration, payment-slip uploads, admin authentication, approvals and public active-member reads are handled by Next.js API routes.

Premium submissions require either a payment-slip file or a WhatsApp confirmation link. Free submissions do not require payment proof.

The public API returns only members whose status is `Active`.
