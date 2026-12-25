# Free screenshot-API checklist (Dec 25)

Before a free screenshot-API / website-thumbnail tier renders your previews, verify:

- [ ] **Cap math** — screenshots/month, concurrency and bandwidth as separate caps; count retries and cache misses.
- [ ] **Viewport** — width/height, full-page, device presets, dark mode; note which are paid.
- [ ] **Wait behaviour** — network-idle, delay or element-wait, so you never capture a spinner.
- [ ] **Overlays** — cookie banners, popups, bot walls; hide/block selectors.
- [ ] **Formats** — PNG/JPEG/WebP/PDF, quality, retina, file size.
- [ ] **Caching** — URL cache life, force-fresh, stale-thumbnail risk.
- [ ] **Private pages** — cookies/headers with care; never send real user credentials to a third party.
- [ ] **Quota end** — fail cleanly vs watermark vs auto-bill; keep a fallback renderer.

Free tiers change — verify limits on the provider's own pricing page.

Daily free-tier checklists: https://t.me/day_method
