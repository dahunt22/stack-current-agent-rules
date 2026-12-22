# Next.js 16 + Supabase rules (free)

Rules for AI coding agents working in this project. Verified against Next.js 16.4.6, `@supabase/ssr` 0.12.7, and Supabase CLI v3.

1. **Use `proxy.ts`, not `middleware.ts` — and check your `src/` folder.** Next.js 16 replaces `middleware.ts` with `proxy.ts` exporting `proxy()` on Node.js. In a `src/` app, a root `proxy.ts` is silently ignored with zero errors. Confirm `ƒ Proxy (Middleware)` appears in your `npm run build` route summary.

2. **Verify identity with `getClaims()`, never `getSession()` on the server.** `getClaims()` validates the JWT signature locally with asymmetric keys. Use `getSession()` only when you need to forward the raw access token — never for server authorization.

3. **Call `getClaims()` immediately after `createServerClient` in `proxy.ts`, and copy cache headers.** Put no code in between. In `setAll(cookiesToSet, headers)`, write cookies to both `request.cookies` and the rebuilt `supabaseResponse`, and copy `Cache-Control`, `Expires`, and `Pragma` onto the response so a CDN never serves one user's `Set-Cookie` to another. Never call `ResponseCookies.setAll()` — it doesn't exist in Next 16.4.

4. **Put every cookie and params reader inside `Suspense`.** Under Cache Components (`cacheComponents: true`), any component reading `cookies()` (including any server Supabase client), `headers()`, `params`, or `searchParams` must render inside a React `Suspense` boundary, or `next build` fails during prerendering.

5. **Never put a user-scoped Supabase query inside `"use cache"`.** The server client reads `cookies()`, which throws inside `"use cache"` and would leak rows across users. Render user-scoped data dynamically behind `Suspense` (or use `"use cache: private"`), and use a cookie-less client (`persistSession: false`) for public cached data.

6. **Lock down every table in the same migration that creates it.** Enable RLS, `revoke all` from `anon, authenticated`, grant only needed privileges, and write one policy per operation (`select`, `insert`, `update` with both `using` and `with check`, `delete`) wrapping `(select auth.uid())` in a sub-select with an index on `user_id`.

7. **Use `sb_publishable_...` and `sb_secret_...` keys with `import "server-only"`.** Don't introduce legacy `anon`/`service_role` JWT keys (`eyJ...`). Secrets never get a `NEXT_PUBLIC_` prefix (which inlines at build time) and only belong in `import "server-only"` modules.

8. **Pass `--remote --yes` for Supabase CLI v3 migrations in CI.** CLI v3 targets the local stack by default. Running `supabase db push` without `--remote` silently skips your hosted production database.
