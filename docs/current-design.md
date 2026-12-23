# Donpisha AI (ドンピシャ AI) — Current Design Document (POC Baseline)

> **Audit Target:** `https://donpisha.itechjapan.jp/` (Authenticated Client Portal as `Aota` / `Client Approver` under tenant `Kawasaki`)
> **Purpose:** Document the product concept, current information architecture, screen-by-screen UI/UX, design system, and POC gaps to establish a clear baseline before designing and building the next-generation UI and complete web platform.

---

## 1. Product Concept & Core Idea

### What is Donpisha AI?
**"Donpisha" (ドンピシャ)** in Japanese means *"spot-on," "bullseye," or "an exact match."*

**Donpisha AI** — built by **iTechJapan co., Ltd.** (Kobe, Japan) — is positioned as an **EaaS (Engineering as a Service) Platform**. Its core mission is to give Japanese industrial and manufacturing enterprises (modeled in the POC by **Kawasaki** across divisions such as *Energy Division 1* and *Electrical Control Division*) a single B2B portal to request, evaluate, onboard, and manage specialized global & domestic engineering talent and turnkey engineering services — bridging Japan-based enterprises with pre-vetted engineering talent pools (e.g., Tokyo and Bengaluru).

Rather than functioning as a generic job board, Donpisha structures enterprise engineering procurement around a **4P EaaS Engagement Model** (4 Pillars × 9 Service Models) paired with **Certified Profiles** (pre-screened engineers carrying certification tiers, scores out of 100, match percentages, and a planned 7-layer technical/interview assessment).

### The 4P EaaS Business Model

```mermaid
flowchart TD
    Root["Donpisha AI — EaaS Platform (iTechJapan)"]
    Root --> P1["1. People (ピープル)<br/>Engineering Talent"]
    Root --> P2["2. Project (プロジェクト)<br/>Managed Delivery"]
    Root --> P3["3. Product (プロダクト)<br/>Software & App Build"]
    Root --> P4["4. Partner (パートナー)<br/>Strategic Collaboration"]

    P1 --> M1["Haken (派遣)<br/>Staff Augmentation / Dispatch"]
    P1 --> M2["Recruitment Partner (採用パートナー)<br/>Permanent / Direct Hire"]

    P2 --> M3["Project Outsourcing (業務委託)<br/>End-to-End Turnkey Delivery"]
    P2 --> M4["Time & Material (準委任・時間単価)<br/>Flexible Shared-Delivery Resources"]

    P3 --> M5["New App Dev (新規アプリケーション開発)<br/>Web, Mobile & SaaS Development"]

    P4 --> M6["AI Implementation (AI導入支援)"]
    P4 --> M7["Research Partner (研究開発パートナー)"]
    P4 --> M8["Technology Partner (技術パートナー)"]
    P4 --> M9["Sales & Distribution Partner (販売パートナー)"]
```

### Target Domains & Talent Profile
From the POC's data model, dropdowns, and tenant records, the platform specifically targets **mechanical, industrial automation, heavy engineering, and enterprise software** disciplines:
- **CAD & Mechanical Engineering:** SolidWorks, CATIA, Creo, AutoCAD, GD&T, Rotating Equipment, Auxiliary Systems.
- **Industrial Automation & Robotics:** Siemens PLC, Mitsubishi PLC, FANUC, ABB Robotics.
- **Software & Digital Engineering:** ASP.NET Core, Spring Boot, Django, Laravel, React, Angular, JavaScript, SQL.
- **Cross-Border Delivery:** Bilingual / trilingual coordination (`Japanese`, `English`, `English + Japanese`) across Japan (`Tokyo`, `Kobe`, `Kyoto`, `Osaka`) and offshore delivery hubs (`Bengaluru, India` / `Outside_japan`).

---

## 2. User Roles & Intended End-to-End Lifecycle

### Access & Role Hierarchy
- **B2B Provisioned Access Only:** There is no public self-signup. Prospective enterprise clients must contact `info@itechjapan.jp`.
- **Enterprise Org Hierarchy:** `Organization` (e.g., *Kawasaki*) → `Division` (e.g., *Energy Division 1*, *Electrical Control Division*) → `Section` (e.g., *Control Section 1–3*, *Engineering Section 1–3*).
- **Observed Client Roles:**
  - **`Client Approver`** (Role ID `5`, e.g., `Aota`): Approves requirements, creates/manages organization sub-users, shortlists candidates, schedules interviews.
  - **`Client`** (Role ID `6`, e.g., `Hasegawa Tatsuya`, `Higashibayashi Shunsuke`): Division/section-level requester.
- **Implied Internal iTechJapan Roles (Role IDs `1–4`):** Not exposed in the client portal, but referenced in workflow ownership (`Owner: iTechJapan` on Step 2 *Requirement Review*, Sales meetings, and candidate shortlisting).

### Intended Requirement-to-Deployment Workflow

```mermaid
flowchart LR
    S1["1. Requirement Submitted<br/>(Client / Approver)<br/>Built"] --> S2["2. Requirement Review<br/>(iTechJapan)<br/>Status Only"]
    S2 --> S3["3. Profile / Proposal Review<br/>(Client Shortlist & Compare)<br/>Partial / Broken JS"]
    S3 --> S4["4. Interview & Selection<br/>(Currently 'Action 4')<br/>Stubbed"]
    S4 --> S5["5. Contract / Onboarding<br/>(Currently 'Action 5')<br/>Stubbed"]
    S5 --> S6["6. Active Resource & Reporting<br/>(Currently 'Action 6')<br/>Stubbed"]
```

---

## 3. Information Architecture & Feature Maturity Audit

### Global Shell
- **Top Bar (`#F7F7F4`):** Page title (left); Language selector (`日本語` / `English` via Django `/i18n/setlang/`), Notification bell (stub), User avatar + Name + Role dropdown (`Profile Create`, `Profile` [stub], `Logout`).
- **Collapsible Left Sidebar (`#F7F7F4`):** Brand logo (`ドンピシャAI`) + hamburger toggle (`toggleBtn`) + 10 navigation items.

### Sitemap & POC Status Matrix

| Module (EN / JP) | Route | Current Status | What Exists Today vs. Gaps |
|---|---|---|---|
| **Login** | `/` | Working | Split-screen B2B login card + Kobe artwork. Links to `/forgot-password` and `info@itechjapan.jp`. |
| **Dashboard** / ダッシュボード | `/user/dashboard` | Working (Partial) | 4P matrix with live counts & ongoing requirement cards; bottom *Upcoming interviews* cards are stubs linking to Create Requirement. |
| **Certified Profile** / 認定人材 | `/user/candidate` | Broken / Partial | Displays 3 DB candidates in table, but uncaught JS errors break Resume popup, Schedule Interview modal, Grid view, and More Filters; Bookmark leads to 404. |
| **My Requirements** / 案件管理 | `/user/requirement` | Working (Partial) | Sub-filtered by `?type=people\|project\|product\|partner`, search, category/model/status filters, pagination. List/Grid toggle has duplicate ID; `?preview=<id>` broken. |
| **Requirement Detail** | `/user/requirement/view/<id>` | Working (Partial) | 6-step progress bar (Steps 4–6 stubbed), metadata, working JD PDF Preview modal, shortlisted candidate cards. `Compare`, `View Profile`, and `Hold` buttons are broken/stubbed. |
| **Add / Edit Requirement** | `/user/requirement/create`, `/edit/<id>` | Working | Dynamic 4P form switching across all 9 models, skill chips, JD upload, review/submit/draft flow. No AI assistance yet. |
| **Organization** / 組織管理 | `/user/organization`, `/create` | Partial | Lists org users and creates new users (`Complete Profile`). Row action menu (`Approved`, `Reject`, `View`, `Edit`) is completely stubbed (`href=""`). |
| **My Resources** / リソース管理 | `href=""` | Stub | Dead link (reloads current page). Intended for active deployed engineers & utilization. |
| **My Report** / レポート | `href=""` | Stub | Dead link. Intended for timesheets, progress reports, billing/KPIs. |
| **My Interview** / 面談管理 | `href=""` | Stub | Dead link. Intended for candidate interviews & iTechJapan sales meeting calendar. |
| **Profile** / プロフィール | `href=""` | Stub | Dead link (both sidebar & header dropdown). Intended for logged-in user account settings. |
| **Upload link** / アップロードリンク | `href=""` | Stub | Dead link. Intended for secure large CAD/engineering file transfer links. |
| **About Donpisha** / ドンピシャについて | `href=""` | Stub | Dead link. Intended for platform overview, 4P guide, certification methodology & support. |

---

## 4. Screen-by-Screen Current UI Walkthrough

### 4.1 Login & Authentication (`/`)
- Centered 2-column split card on `#F1F5F9` with Email, Password, Remember Me, Forgot Password, and enterprise contact callout (`info@itechjapan.jp`) on the left, paired with a monochrome Kobe waterfront + red Kobe Port Tower + CAD blueprint illustration on the right.

![Login Page](./screenshots/01-login.png)

### 4.2 Dashboard (`/user/dashboard`)
- **4P Command Matrix:** 4 columns (`People`, `Project`, `Product`, `Partner`) with nested sub-model cards, count badges, scrollable ongoing requirement lists, and centered red `+ Add new requirement` CTA.
- **Bottom 2-Column Action Cards:** *Upcoming interviews and meetings* (stubbed links pointing to Create Requirement) and *Important action* (open requirements with `Schedule interview` buttons).

![Dashboard EN](./screenshots/02-dashboard-en.png)
![Dashboard JP](./screenshots/03-dashboard-jp.png)

### 4.3 Certified Profile Directory (`/user/candidate`)
- Filter toolbar (`Certification Level`, `Skill`, `Experience`, `Available`, `Location`, `More Filters`, `Clear All`), search/sort bar, List/Grid toggle, and candidate table with score (`/100`), availability, and row actions (Resume Eye, Interview Calendar, Bookmark).
- Hidden DOM dialogs (`#myResume`, `#scheduleInterview`, `#profile-compare`) and `.grid-view` exist in markup but are disabled by uncaught `null` JS crashes on load.

![Certified Profile Directory](./screenshots/04-certified-profile.png)

### 4.4 My Requirements List & Detail Views (`/user/requirement` & `/user/requirement/view/<id>`)
- **List:** Expandable 4P accordion, Category/Model/Status filters, search, Draft button, 10-column table, and pagination.
- **Detail:** 6-step horizontal stepper (Steps 4–6 stubbed as `Action 4–6`), dynamic category/type spec card, working JD PDF Preview modal, Shortlisted Candidates (`90 % Match`) with broken `Compare` and `View Profile` buttons, and hidden copy referencing a **7-layer interview assessment comparison**.

![My Requirements List](./screenshots/05-requirements-list.png)
![Requirement Detail — People/Haken](./screenshots/06-requirement-detail-people.png)
![JD PDF Preview Modal](./screenshots/07-jd-pdf-preview.png)

### 4.5 Create & Edit Requirement (`/user/requirement/create` & `/edit/<id>`)
- Dynamic 4-card Category・Type selector swapping between all 9 engagement models (`Haken`, `Recruitment Partner`, `Project Outsourcing`, `Time & Material`, `New App Dev`, `AI Implementation`, `Research Partner`, `Technology Partner`, `Sales & Distribution Partner`).

![Add Requirement — People](./screenshots/09-create-requirement-people.png)
![Add Requirement — Project](./screenshots/10-create-requirement-project.png)

### 4.6 Organization & User Management (`/user/organization` & `/create`)
- User roster by Division/Section (`Kawasaki`) with stubbed row actions, plus `Complete Profile` creation form.

![Organization User List](./screenshots/11-organization-list.png)
![Organization Create User](./screenshots/12-organization-create.png)

---

## 5. Current Visual Design System & UX Evaluation

### Observed Design Tokens
| Token Category | Current Value | Usage |
|---|---|---|
| **Primary Brand Red** | `#D62828` | Primary CTAs, active nav text/border, links, stepper active node, brand logo |
| **Primary Red Dark** | `#901B21` / `#701A1E` | Hover/deep accents |
| **Primary Blush Tint** | `#FCEBEB` | Active sidebar pill fill, selected category card, count badges |
| **App Canvas Surface** | `#F3F1EA` | Warm stone/beige page background |
| **Chrome Surface** | `#F7F7F4` | Left sidebar & top header bar |
| **Card Surface** | `#FFFFFF` with `#CCD3CE` border | Content cards, tables, modals |
| **Primary / Muted Ink** | `#18282E` / `#53615F` / `#BEC5C0` | Headings, body text, placeholders |
| **Typography** | `system-ui` (app), `Arial` (login) | Basic system stack; lacks intentional EN+JP font pairing |
| **Icons** | Material Icons Outlined + Font Awesome 7 | Mixed icon libraries |

### Strengths to Preserve
1. **Distinctive Japanese-Enterprise Palette:** Warm stone canvas (`#F3F1EA`), crisp white cards, and Kobe crimson (`#D62828`).
2. **Clear 4P Mental Model:** Intuitive portfolio taxonomy (*People / Project / Product / Partner*).
3. **Kobe Industrial Heritage Motif:** Kobe Port Tower + CAD blueprint lines on login.
4. **Adaptive 4P Form Schema & 6-Step Progress Tracker.**

### Weaknesses to Solve in Redesign
1. **Flat Hierarchy & Empty Dashboard Space:** Sparse `0 / --` cards and cramped scroll boxes.
2. **Zero Visible "AI" Experience:** No AI JD extraction, match explanations, or 7-layer visual scorecards.
3. **Broken Bilingual Polish:** Mixed EN/JP strings leaking across both modes.
4. **Disconnected Core Flows:** Dead links and broken JS modals across 6+ modules.

---

## 6. Technical Architecture & POC Defect Register

### Observed Stack
- **Backend:** Django SSR (`csrfmiddlewaretoken`, Django i18n `/i18n/setlang/`, `/media/` PDF storage).
- **Frontend:** Tailwind CSS v2 (Notus `blueGray` bundle) + inline vanilla JavaScript per template.

### Key Defects & Risks
| Severity | Category | Observed Issue |
|---|---|---|
| **Critical** | **Security** | Create User form prints hardcoded plaintext default password (`Password@123`) in UI footer. |
| **Critical** | **Broken Core Flow** | `/user/candidate` throws 2 uncaught `null` JS `TypeError`s on load, disabling Resume modal, Interview Scheduling, Grid View, and More Filters. |
| **Critical** | **Broken Core Flow** | Requirement Detail `Compare (N)` throws `Cannot read properties of null (reading 'showModal')`; `View Profile` and `Hold` have no handlers. |
| **Critical** | **Broken Route (404)** | Bookmark icon on Certified Profile links to `/certified-profile?...` (404 Not Found). |
| **High** | **Incomplete Platform** | 6 of 10 sidebar items + Notifications bell + Org row actions are empty `href=""` stubs. |
| **High** | **Broken Global Assets** | Every page requests `/static/fonts/MaterialIcons-Regular.woff2` (404) and loads malformed `https://cloudflare.com/` & `https://github.io/` tags (ORB blocked). |
| **Medium** | **Data & UI Hygiene** | Candidate initials hardcoded as `"Ak"`; raw DB strings (`None, Outside_japan`); dummy Personal Trainer resume text inside hidden compare modal; duplicate DOM IDs. |
| **Medium** | **i18n & Copy Polish** | Org list header displays `People`; Detail `Back` hardcodes `?type=people`; frequent typos (`Deparmenet`, `requiremnet`, `describtion`, `Information Technonolgy`, `GT&T`, `Simens PLC`, `ABB Robtics`, `Requirment\Project`). |

---

## 7. Kickoff Blueprint — Moving to the New Design & Complete Website

1. **Elevated Bilingual Design System (EN + JP First):** Refined Kobe Crimson (`#D62828`) + Warm Stone (`#F6F4EF`) + Deep Slate (`#111827`), unified `Inter` / `Plus Jakarta Sans` + `Noto Sans JP`, Lucide icons, 100% EN/JP parity.
2. **True "Donpisha AI" Experience:** AI Requirement Builder (paste brief / upload JD PDF → auto-populate 4P form), explainable match scorecards, and interactive **7-Layer Interview Assessment Comparison**.
3. **Complete 10-Module Client Workspace:** Dashboard, Certified Talent Marketplace, Full 6-Step Requirement Lifecycle, My Interviews (JST/IST scheduling), My Resources, My Reports, Secure Upload Link Hub, Organization/RBAC, Profile Settings, and About Donpisha.
4. **Optional Companion Surfaces:** Public Marketing Landing Page (4P EaaS showcase) and iTechJapan Internal Ops/Admin Portal.
