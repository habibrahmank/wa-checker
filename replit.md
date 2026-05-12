# WA Checker Bot

A web-based tool that checks if phone numbers are registered on WhatsApp. Connect your WhatsApp account by scanning a QR code, then enter or upload a list of phone numbers to check which ones are active on WhatsApp and download the results as CSV.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/wa-checker run dev` — run the frontend (port 20528)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- WhatsApp: whatsapp-web.js + Puppeteer (using system Chromium from Nix)
- Frontend: React 19 + Vite + Tailwind CSS + shadcn/ui
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — API contract source of truth
- `artifacts/api-server/src/lib/whatsapp.ts` — WhatsApp client service (QR, status, check)
- `artifacts/api-server/src/routes/whatsapp.ts` — WhatsApp API routes
- `artifacts/wa-checker/src/pages/Home.tsx` — main UI page

## Architecture decisions

- Uses system Chromium (`/nix/store/.../chromium`) instead of puppeteer's bundled Chrome to avoid missing library issues on NixOS
- WhatsApp session is persisted in `.wa-session/` directory using `LocalAuth` strategy — survives server restarts
- Numbers are checked one at a time (sequential) via `isRegisteredUser()` to avoid rate limiting
- The `puppeteer` package is listed in `onlyBuiltDependencies` in `pnpm-workspace.yaml` so its postinstall script runs

## Product

- Scan a QR code to link your WhatsApp account (session persists across restarts)
- Enter phone numbers manually (one per line) or upload a CSV file
- Check which numbers are registered on WhatsApp
- View results in a table with status badges
- Download results as a CSV file with Number, IsOnWhatsApp, FormattedNumber columns

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- The Chromium binary path is hardcoded to a specific Nix store path. If Chromium is updated/reinstalled, update the `executablePath` in `artifacts/api-server/src/lib/whatsapp.ts`
- WhatsApp Web may require re-scanning the QR code if the session expires (typically after ~14 days of inactivity)
- Numbers should include country code (e.g. `+1234567890`)
- WhatsApp rate-limits number checks — checking very large lists (1000+) may be slow

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
