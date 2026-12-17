# 08 · Production deploy — status and push-ready steps

## Verified status (17 Dec 2026)
- GitHub account `nexterra-ai` is connected via OAuth/MCP; `get_me` confirms login, 0 public repos at check.
- Creating repository `dxrest-el-desperado` returned **403 Resource not accessible by integration**: the Muse GitHub App is not yet installed/selected on the account, so writes are blocked. This is an installation step for the account owner, not a code problem.
- No push has been made. Nothing public has been published from this pack.

## To go production v1
1. Account owner installs the Muse GitHub App and selects/creates the target repository (suggested: `dxrest-el-desperado`, or a Dx@Rest monorepo with `cases/el-desperado/`).
2. Push this pack (`README.md` + `docs/`) plus client-facing assets with version ids in filenames: one-pager v3/v4 PDF, pitch deck v3/v4 PPTX, visual HTML export. Binary files: snapshot push via connector is UTF-8 only, so PDFs/PPTX go through the GitHub web upload or a local git push by Chris `[POR CONFIRMAR route]`.
3. Enable GitHub Pages (or Cloudflare Pages/Vercel) on the visual export for the client-facing link; keep dashboard/informe internal, never in the public deploy.
4. Tag `production-v1` and record the deploy URL + commit SHA in the devlog; rollback = redeploy previous tag.

## Client-facing v1 contents
Visual client-ready (posh lux, partnership centre, Gantt/investment), one-pager PDF, pitch deck. Investment/guarantee remain `[PROPUESTA]` until Chris approves £3,950 + guarantee; outreach is sent by Chris himself, never by the assistant.

## Security
No tokens in chat, no credentials in repo, no patient/customer personal data, no internal wording on client surfaces.
