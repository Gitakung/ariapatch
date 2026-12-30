# EU Accessibility Act (EAA) & WCAG 2.2 AA Technical Guide

This reference summarizes the deterministic technical checks evaluated by **AriaPatch** ([ariapatch.vercel.app](https://ariapatch.vercel.app)).

## 1. Legal Frameworks Mapped

| Framework | Region | Core Technical Baseline |
| :--- | :--- | :--- |
| **WCAG 2.2 Level AA** | Global (W3C) | Perceivable, Operable, Understandable, Robust + `24×24px` Target Size |
| **EU Accessibility Act (Directive 2019/882)** | European Union | EN 301 549 / WCAG 2.1–2.2 AA + Public Accessibility Statement |
| **US ADA Title III** | United States | WCAG 2.1 / 2.2 AA for public-facing web commerce & forms |
| **EN 301 549 / Section 508** | EU & US Public Sector | Verifiable code-level compliance & documentation trail |

## 2. High-Impact Defects Checked Automatically

1. **Images & Media:** Missing `alt` attributes (`1.1.1`), uncaptioned `<video>` / `<audio>`, inaccessible `<svg>` icons.
2. **Forms & Interactive Controls:** Unlabeled `<input>` / `<select>` / `<textarea>` (`3.3.2`), missing `autocomplete` (`1.3.5`), empty buttons/links (`4.1.2`), clickable `<div>`/`<span>` without keyboard handlers, nested interactive elements.
3. **WAI-ARIA 1.2 & Document Structure:** Invalid ARIA roles/attributes, broken `aria-labelledby` / `aria-describedby` ID references, duplicate/unlabeled landmarks, skipped heading levels (`H1`–`H6`), missing `<html lang>` and `<main>` landmark.
4. **CSS Contrast, Focus & Target Size:** External stylesheet contrast checks, CSS custom property (`var(--...)`) resolution, suppressed `:focus` outlines (`2.4.7`), viewport zoom locks (`user-scalable=no`), and sub-`24×24px` tap targets (`2.5.8`).
5. **Security & AI Search Readiness:** OWASP HTTP security headers (`HSTS`, `CSP`, `X-Content-Type-Options`, `Referrer-Policy`), canonical metadata, `robots.txt` AI crawler visibility, and `llms.txt` discovery.

## 3. Run a Free Live Audit

Test any public website at **[https://ariapatch.vercel.app](https://ariapatch.vercel.app)** — no signup required for guest scans.
