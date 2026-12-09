# Example platform reference for architecture diagrams

A made-up setup ("Acme") so diagrams use the same names and colours every time. Replace the names with your own; keep the classes and colours. Never put real hostnames, IPs or credentials on a page.

## Sites and platforms (all fictional)

| Name | What it is | How to draw it |
|---|---|---|
| **Hub** | Main data centre; the warehouse and the Kubernetes cluster live here | Zone `.z-hub` |
| **Lab** | Second data centre; shared inference service and the recovery site | Zone `.z-lab` |
| **Legacy** | Old data centre, not used; draw only to show it is out | Zone `.z-legacy`, faded |
| **Acme Kubernetes cluster** | The cluster apps run on | Zone `.z-k8s` |
| **Launchpad** | The company app platform | Zone `.z-launchpad` |
| **Sandbox tier** | Launchpad's test tier; cannot reach the warehouse | Zone `.z-sandbox-tier` |
| **Acme-Sandbox** | An old test host | Zone `.z-sandbox` |
| **Corporate side** | Where company systems sit | Zone `.z-corp` |

## Building blocks

| Block | What to say | Role class |
|---|---|---|
| People | sign in with their company account | `.r-user` |
| Sign-in gateway / SSO | passes signed identity to the app | `.r-sso` |
| The app | one container, no data of its own | `.r-app` |
| Shared inference service | the LLM the app calls | `.r-ai` |
| Query layer | every query goes through it, read only | `.r-query` |
| Warehouse, lake | data stays here; draw dimmed | `.r-data` |
| Database | the app's own store | `.r-store` |
| Other systems | reporting, BI | `.r-ext` |
| Failover | traffic moves to the second site if the first is down | edge `.e-fail` |

## Fixed colours (use the same ones in every tool)

Zones are outlines with a light tint. Role boxes have a 10% tinted fill and a solid stroke. These work in light and dark.

| Element | Class | Stroke | Fill or tint | Line |
|---|---|---|---|---|
| Hub | `.z-hub` | accent `#2b6070` (dark theme: `#5aa9bd`) | none | dashed 7 5, 2 px |
| Lab | `.z-lab` | accent mixed 55% with white | accent 11% | solid 1.5 px |
| Legacy | `.z-legacy` | `#8a94a6` | none | dashed 3 5, faded 0.5 |
| Acme Kubernetes cluster | `.z-k8s` | highlight `#d99a0b` (dark theme: `#f5b82e`) | highlight 4% | dashed 5 4 |
| Launchpad | `.z-launchpad` | `#5b6fb5` | 5% | solid |
| Sandbox tier | `.z-sandbox-tier` | `#a8692f` | 6% | solid |
| Acme-Sandbox / Acme sandbox side | `.z-sandbox` | `#6e7885` | 5% | dashed 4 4 |
| Corporate side | `.z-corp` | `#4a5a78` | 5% | solid |
| People | `.r-user` | `#7b5cd6` | 10% | |
| Sign-in gateway / SSO | `.r-sso` | `#2f8a5b` | 12% | padlock icon |
| App / plugin | `.r-app` | `#3d6fd6` | 10% | |
| Inference / AI | `.r-ai` | `#c7811a` | 10% | |
| Trino | `.r-query` | `#2b8a8a` | 10% | |
| Warehouse, lake | `.r-data` | `#2b8a8a` | 6%, dimmed 0.7 | |
| PostgreSQL | `.r-store` | `#6b5b95` | 10% | cylinder optional |
| Other systems (reporting, BI) | `.r-ext` | `var(--muted)` | `var(--soft)` | |
| Failure, down, risk | `.r-fail` / `.e-fail` | `#c0453a` | 10% | dashed edge |
| Moving dot, lit box, live numbers | `.pkt`, `.lit`, `.nv` | highlight `--hi` | | |
