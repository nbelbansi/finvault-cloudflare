# FinVault Cloudflare

Cloudflare deployment workspace for FinVault.

This repository contains the Cloudflare Workers Static Assets frontend deployment and same-origin API proxy configuration. The existing Express/Prisma API remains hosted separately on Netlify, with Neon PostgreSQL.

See [Cloudflare deployment guide](docs/CLOUDFLARE_DEPLOYMENT.md).

> Secrets and environment files are intentionally excluded. Configure API_ORIGIN as a Worker variable and keep database credentials and JWT_SECRET in the existing API hosting environment.
