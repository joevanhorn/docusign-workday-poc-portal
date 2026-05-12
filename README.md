# DocuSign POC Portal

Authenticated SPA hosting the **Workday HRIS Integration — Implementation Guide** for the DocuSign Identity Governance POC. Users sign in via Okta (DocuSign POC tenant) and read the guide.

Mirrors the pattern used by `nw-poc-portal`: a separate Vercel-deployed Next.js app, lived inside the parent OIG GitOps repo under `environments/<env>/poc-portal/` but tracked in its own GitHub repo.

## Stack

- Next.js 16 (App Router, Server Components)
- next-auth v4 with the Okta provider
- Tailwind CSS v4
- Mermaid v10 (loaded via CDN for the architecture diagram in the guide)

## Local development

```bash
cp .env.example .env.local
# populate OKTA_ISSUER / OKTA_CLIENT_ID / OKTA_CLIENT_SECRET (see below)
# generate NEXTAUTH_SECRET: openssl rand -base64 32

npm install
npm run dev
# open http://localhost:3000
```

## Okta OIDC app

The portal authenticates against a standard Okta OIDC web app in the DocuSign POC tenant. Create it manually in the Admin Console (this is **not** in Terraform — same as the NW-POC portal):

- Application type: **OIDC — Web Application**
- Grant types: **Authorization Code**
- Sign-in redirect URI (local dev): `http://localhost:3000/api/auth/callback/okta`
- Sign-in redirect URI (prod): `https://<your-vercel-domain>/api/auth/callback/okta`
- Sign-out redirect URI (prod): `https://<your-vercel-domain>`
- Assign the users / group who should be able to read the guide

Copy the client ID, client secret, and the issuer (`https://<org>.oktapreview.com`) into `.env.local` and Vercel project env vars.

## Vercel deployment

1. Create the GitHub repo `joevanhorn/docusign-workday-poc-portal` and push this directory to it.
2. Create a Vercel project linked to that repo (the project will get its own `.vercel/project.json`).
3. Set env vars in Vercel (Production + Preview):
   - `NEXTAUTH_URL` — production URL
   - `NEXTAUTH_SECRET` — random 32-byte base64 string
   - `OKTA_ISSUER`, `OKTA_CLIENT_ID`, `OKTA_CLIENT_SECRET`
4. Update the Okta OIDC app's redirect URIs to include the Vercel production + preview domains.

## Guide source

The HTML guide lives at `content/guide.html`. It is read server-side by `lib/guide.ts`, which extracts the `<style>` blocks and `<body>` content. The Server Component in `app/page.tsx` passes those to `app/guide-client.tsx`, which renders them with `dangerouslySetInnerHTML` and initializes Mermaid after the CDN script loads.

The canonical source of the guide also lives in the parent repo at `environments/docusign-oig-poc/poc-instructions/docusign-workday-implementation-guide.html`. When the canonical version is updated, copy it over:

```bash
cp ../poc-instructions/docusign-workday-implementation-guide.html content/guide.html
```

The `next.config.ts` includes `outputFileTracingIncludes` so Vercel bundles `content/**/*` into the serverless function.
