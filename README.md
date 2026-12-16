# Digital Product Portfolio

**Kiangebene Adão · LuxGrowth AI · Vibe Coding & AI-First Development**

A documentation-only showcase of selected digital product projects, concepts and prototypes. Inclusion does not imply a production deployment, paid client, independently verified test result or complete implementation.

**[View the live portfolio](https://kiangebene.pages.dev/)** · French, English, Portuguese and German.

## Featured projects

| Project | Product focus |
| --- | --- |
| LuxGrowth AI | SaaS, CRM and business automation |
| WOON FIELD OS V2 | Operational management and enterprise interfaces |
| WOON Family Health | Personalized family nutrition planning |
| DS Studio | Photography website and digital commerce experience |

## Additional projects

| Project | Product focus |
| --- | --- |
| WOON GROUP | Institutional web experience |
| OOM KIDS | Children's fashion e-commerce concept |
| LuxPrint 3D | Product customization and 3D printing experience |
| NIMBO PLAY | Gaming platform experience |
| WOON Design Studio | Creative production and AI-assisted design workflows |

## Methodology

Human-led requirements, product direction, Vibe Coding, AI-assisted implementation, iterative review and functional validation. Each project's implementation and testing status must be established separately. Simulated data and planned integrations are not represented as live production functionality.

### Who does what

AI agents write most of the code, under Kiangebene Adão's direction and supervision.

| Kiangebene Adão | AI agents |
| --- | --- |
| Defines the product, users and priorities | Write and change most of the code |
| Chooses the interface and user journey | Propose interface variants |
| Sets business rules and limits | Draft tests and documentation |
| Tries the result, asks for corrections and decides what ships | Look for errors and suggest fixes |

## Project notes

All people, companies and figures shown in the demos are sample data.

### LuxGrowth AI

- **Technologies:** React, Vite, TypeScript, tRPC, Node.js, MySQL with Drizzle ORM, Firebase.
- **Implemented:** a public website. The CRM and automation platform is in development.
- **Limitations:** the platform is not presented as a finished product. Some integrations are planned only.
- **Tests:** see [Test results](#test-results).

### WOON FIELD OS V2

- **Technologies:** React 19, in a single HTML file. Data stays in the browser.
- **Implemented in the demo:** time checks for duplicates, overlaps and breaks, Gantt planning, quotes, phased invoicing and fleet costs.
- **Simulated:** data, user roles and GPS tracking.
- **Limitations:** no server is included, and documents have no fiscal validity. No automated test results are available.

### WOON Family Health

- **Technologies:** Next.js, React, TypeScript, Zod, Web Crypto.
- **Implemented in the demo:** weekly menu, recipes, shopping lists, restrictions per profile, budget, nutrition calculations and a journal encrypted in the browser.
- **Simulated:** profiles and family data.
- **Planned, not integrated:** certified nutritionists, gyms, personal trainers and supermarkets.
- **Limitations:** a database for private family access is prepared but not connected. The app does not replace a health professional.
- **Tests:** see [Test results](#test-results).

### DS Studio

**Public presentation:** a case study in the live portfolio, not an interactive demo. The cover is an illustration; the original photography and demo videos are not published in the portfolio.

- **Technologies:** React, Three.js, Motion, with a local server in Node.js 24 and SQLite.
- **Implemented:** gallery of 17 works, print, paper and frame selection with price calculation, wall preview, four languages (PT, ES, FR, EN), client accounts, private galleries, a calendar and a management area.
- **Simulated:** purchases, bookings and delivery. All contact details are examples.
- **Limitations:** no payment or email service is connected, and the CRM connection is switched off. It runs locally and has had no security audit. Photo rights and legal texts still need to be confirmed before any launch.
- **Tests:** see [Test results](#test-results).

### WOON GROUP

- **Technologies:** React, esbuild, Three.js, Motion.
- **Implemented:** a published pre-launch website presenting five brands, with a 3D orbit animation.
- **Limitations:** the contact form does not send messages yet, and search indexing is disabled.
- **Build check:** see [Test results](#test-results).

### OOM KIDS

- **Technologies:** React, JavaScript, Three.js.
- **Implemented in the demo:** catalogue, filters by category and age, size selection, favourites, 360° view, four languages.
- **Simulated:** accounts, basket and order history.
- **Limitations:** no payment or delivery. No automated test results are available.

### LuxPrint 3D

- **Technologies:** React, Three.js, Motion, GLB models.
- **Implemented in the demo:** catalogue of 84 entries, colour, size and finish configurator, 3D previews, STL, OBJ or 3MF file selection.
- **Simulated:** price estimates.
- **Limitations:** quote requests are not sent. No automated test results are available.

### NIMBO PLAY

- **Technologies:** React, JavaScript.
- **Implemented in the concept:** catalogue with filters and a player area.
- **Simulated:** streaming, credits, subscriptions and payments.
- **Limitations:** no real game servers and no affiliation with any game publisher. No automated test results are available.

### WOON Design Studio

- **Technologies:** Next.js, Motion, FFmpeg.
- **Implemented in the prototype:** side-by-side comparison of interfaces on desktop, tablet and mobile, light and dark themes, motion study.
- **Simulated:** the AI agents shown in the interface.
- **Limitations:** experimental static version, not intended for production. No automated test results are available.

## Test results

Run on 15 December 2026 by an AI agent (Claude) on local copies of the private repositories. **These results have not been independently verified**, and the repositories are private, so readers cannot reproduce them from here.

| Project | Version | Commit | Result | Evidence available |
| --- | --- | --- | --- | --- |
| WOON Family Health | 0.10.3 | `eff67bf` | 22 unit tests and 25 browser tests passed | Test files and earlier test logs, in the private repository |
| LuxGrowth AI | 1.0.0 | `1bfa41a` | 2,333 automated tests passed, 158 skipped, none failed | Test files, in the private repository |
| DS Studio | 5.2 | `af6e123` | 21 automated tests passed, none failed. Build completed. Account creation, simulated purchase and order management also checked in a browser | Test files and validation record, in the private repository |
| WOON GROUP | Static website | `d424c52` | Build completed: 96 pages in 8 languages. This is a build check, not a test suite | Build script, in the private repository |

Passing tests do not certify security, accessibility or readiness for production.

## Source code and intellectual property

This repository is for presentation documentation. Commercial source code and private infrastructure are not included. Public visibility does not grant a general commercial-use license. Third-party rights remain with their respective owners.

Technical demonstrations and controlled code reviews may be discussed separately, subject to authorization and confidentiality.

**Contact:** [kiangebeneadao@gmail.com](mailto:kiangebeneadao@gmail.com)

[Professional profile](https://github.com/Kiangebene) · [LuxGrowth AI](https://luxgrowthia.lu)
