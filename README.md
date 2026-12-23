<a id="top"></a>

<!-- ======================================================================= -->
<!-- HERO BANNER · KamiDev Brand System (Dark / Light Adaptive)              -->
<!-- ======================================================================= -->

<div align="center">
  <a href="https://kamidev.work">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img src="./assets/hero-dark.svg" alt="KamiDev — Jorge Medrano, Independent Software Engineer. Visit kamidev.work." width="100%" />
    </picture>
  </a>
</div>

<br />

<!-- Primary Action Bar -->
<div align="center">
  <a href="https://kamidev.work">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/cta-portfolio-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/cta-portfolio-light.svg" />
      <img src="./assets/cta-portfolio-dark.svg" alt="Explore kamidev.work" height="42" />
    </picture>
  </a>
  <a href="https://kamidev.work/contact">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/cta-discuss-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/cta-discuss-light.svg" />
      <img src="./assets/cta-discuss-dark.svg" alt="Discuss a project" height="42" />
    </picture>
  </a>
  <a href="#selected-work">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/cta-work-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/cta-work-light.svg" />
      <img src="./assets/cta-work-dark.svg" alt="Selected work" height="42" />
    </picture>
  </a>
  <a href="mailto:contact@kamidev.work">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/cta-email-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/cta-email-light.svg" />
      <img src="./assets/cta-email-dark.svg" alt="contact@kamidev.work" height="42" />
    </picture>
  </a>
</div>

<br />

<!-- Editorial Opening Statement -->
<div align="center">
  <p>
    <strong>Hi, I'm Jorge Medrano</strong> — the designer and software engineer behind <strong><a href="https://kamidev.work">KamiDev</a></strong>.<br />
    I started in graphic design and still notice the space between two letters. What drew me into software engineering<br />
    was wanting to build everything that happens <em>after</em> someone clicks a button.
  </p>
  <p>
    <sub>
      Explore interactive previews, full case studies, and the project planner at <strong><a href="https://kamidev.work">kamidev.work ↗</a></strong> — or work directly with me from our first conversation to launch.
    </sub>
  </p>
</div>

<!-- Approach Filament Convergence Divider -->
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/filaments-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/filaments-light.svg" />
    <img src="./assets/filaments-dark.svg" alt="KamiDev visual divider — complex workflows converging into one clear mark" width="100%" />
  </picture>
</div>

<br />

<!-- ======================================================================= -->
<!-- 01 · SELECTED WORK                                                      -->
<!-- ======================================================================= -->

<a id="selected-work"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/section-01-work-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/section-01-work-light.svg" />
  <img src="./assets/section-01-work-dark.svg" alt="01 / Selected Work — Built for real operations." width="100%" />
</picture>

<br />

<table>
  <tbody>
    <tr>
      <td width="50%" valign="top">
        <p>
          <sub><strong>01 · CONVERSATIONAL AI &amp; QUALIFICATION</strong></sub><br />
          <strong><a href="https://kamidev.work/work/kchatb">KChatB ↗</a></strong><br />
          <code>Own Product</code> &nbsp;<code>In Real Operations</code>
        </p>
        <p>
          <em>A conversation can move forward — even before your team takes over.</em>
        </p>
        <p>
          Multichannel business messaging platform uniting <strong>WhatsApp, Instagram, Messenger, and a public Web Chat Widget</strong> in one durable pipeline. Combines contextual Gemini responses, atomic lead scoring, appointment booking, instant human takeover, and <strong>Moti v2</strong> — an internal operator assistant that asks for confirmation before mutating data.
        </p>
        <p>
          <kbd>Next.js 16</kbd> <kbd>Supabase</kbd> <kbd>Gemini Enterprise</kbd> <kbd>QStash</kbd> <kbd>Upstash Redis</kbd> <kbd>GCP OIDC/WIF</kbd>
        </p>
        <details>
          <summary><sub><strong>Engineering notes &amp; boundaries</strong></sub></summary>
          <br />
          <ul>
            <li><strong>Zero-Trust IAM:</strong> Vercel OIDC + Workload Identity Federation on GCP; zero static Service Account keys in production.</li>
            <li><strong>Durable delivery:</strong> <code>message_delivery_states</code> PostgreSQL state machine with 30s leases and a shared 26s <code>OperationBudget</code>.</li>
            <li><strong>Isolation:</strong> Deployed independently per business; each client owns its private database outside my access.</li>
          </ul>
        </details>
      </td>
      <td width="50%" valign="top">
        <p>
          <sub><strong>02 · BRAND, BOOKING &amp; TEAM OPERATIONS</strong></sub><br />
          <strong><a href="https://kamidev.work/work/golden-barber">Golden Barber ↗</a></strong><br />
          <code>Client Project</code> &nbsp;<code>In Real Operations</code>
        </p>
        <p>
          <em>From finding a barber to a booking the team can actually manage.</em>
        </p>
        <p>
          Public brand experience and connected booking engine tying customer reservations directly to barbers' daily agendas. Covers guided step-by-step scheduling, attendance tracking, blocked slots, <strong>Web Push</strong> staff alerts, automated <strong>WhatsApp Cloud API</strong> reminders with quick-reply confirmation webhooks, and the <strong>Golden Club</strong> loyalty &amp; sweepstakes program.
        </p>
        <p>
          <kbd>Next.js 16</kbd> <kbd>Firebase / Firestore</kbd> <kbd>GSAP</kbd> <kbd>Lenis</kbd> <kbd>WhatsApp Cloud API</kbd> <kbd>Web Push</kbd>
        </p>
        <details>
          <summary><sub><strong>Engineering notes &amp; boundaries</strong></sub></summary>
          <br />
          <ul>
            <li><strong>Concurrency safety:</strong> Transactional booking creation prevents double-booked slots across simultaneous requests.</li>
            <li><strong>Domain separation:</strong> Light Hexagonal Ports &amp; Adapters separating availability rules and sweepstake eligibility from Firestore.</li>
            <li><strong>Security:</strong> Role-based access (<code>client</code>, <code>barber</code>, <code>barber-admin</code>, <code>super-admin</code>) and HMAC SHA-256 webhook verification.</li>
          </ul>
        </details>
      </td>
    </tr>
    <tr>
      <td width="50%" valign="top">
        <p>
          <sub><strong>03 · PORTALS &amp; AUDITABLE ACCOUNTING</strong></sub><br />
          <strong><a href="https://kamidev.work/work/gescon">Gescon v1.5 ↗</a></strong><br />
          <code>Own Product</code> &nbsp;<code>In Real Operations</code>
        </p>
        <p>
          <em>Building operations, with a clear place for every role.</em>
        </p>
        <p>
          Condominium administration and resident <strong>PWA</strong> built on <strong>Hexagonal Architecture</strong> with a <em>"One Software, Multiple Deployments"</em> isolation model. Pairs a calm resident portal with an auditable v1.5 accounting and <strong>Kardex</strong> subsystem covering receivables, partial payments, immutable PDF receipts, assemblies, expenses, and incident management.
        </p>
        <p>
          <kbd>Next.js 16</kbd> <kbd>Supabase</kbd> <kbd>PostgreSQL RPC</kbd> <kbd>Hexagonal</kbd> <kbd>PWA</kbd> <kbd>ExcelJS / PDF</kbd>
        </p>
        <details>
          <summary><sub><strong>Engineering notes &amp; boundaries</strong></sub></summary>
          <br />
          <ul>
            <li><strong>Atomic payment RPC:</strong> Locks payment and receivables with <code>FOR UPDATE</code>, allocates N:M payments, snapshots receipts, and appends immutable <code>kardex_entries</code>.</li>
            <li><strong>Six-role separation:</strong> Distinct Admin, Accounting, IT Support, and Resident experiences over one shared record.</li>
            <li><strong>Sovereign deployments:</strong> Independent instance and database per building; separate sandbox demo environment.</li>
          </ul>
        </details>
      </td>
      <td width="50%" valign="top">
        <p>
          <sub><strong>04 · NATIVE SYSTEMS &amp; ARCADE HARDWARE</strong></sub><br />
          <strong><a href="https://kamidev.work/work/karcade-runtime-t8">KArcadeRuntime T8 ↗</a></strong><br />
          <code>Native Runtime</code> &nbsp;<code>Field Validation Pending</code>
        </p>
        <p>
          <em>Run a two-player arcade cabinet completely offline.</em>
        </p>
        <p>
          Native <strong>C++20 Windows x64</strong> runtime coordinating physical coin pulses, two-seat controls (<strong>XInput</strong>, <strong>Duo-Pi-Picos</strong>, <strong>Xinmotek XM-10</strong>), Arcade/PvP match flow, and New Challenger transitions over an authorized build of Tekken 8 — paired with a DirectComposition/WebView2 HUD and an authenticated <strong>F2</strong> operator service panel.
        </p>
        <p>
          <kbd>C++20 / MSVC</kbd> <kbd>Win32</kbd> <kbd>DirectComposition</kbd> <kbd>WebView2</kbd> <kbd>SQLite WAL</kbd> <kbd>XAudio2</kbd> <kbd>TPM / ECDSA</kbd>
        </p>
        <details>
          <summary><sub><strong>Engineering notes &amp; boundaries</strong></sub></summary>
          <br />
          <ul>
            <li><strong>Single native authority:</strong> The C++ core owns credits, timers, and a fail-closed Safety Gate; the out-of-process UI host communicates via Named Pipes with Win32 fallback.</li>
            <li><strong>Commit before display:</strong> SQLite durable ledger records every coin pulse and reservation idempotently before the HUD updates.</li>
            <li><strong>Scope note:</strong> Built for a specific authorized Windows x64 build; final cabinet hardware, field recovery, and commercial qualification remain under validation.</li>
          </ul>
        </details>
      </td>
    </tr>
    <tr>
      <td colspan="2" valign="top">
        <p>
          <sub><strong>05 · MOBILE-FIRST PRODUCT &amp; DAILY HABITS</strong></sub><br />
          <strong><a href="https://kamidev.work/work/kheal">Kheal ↗</a></strong><br />
          <code>Own Product</code> &nbsp;<code>Functional MVP / Pre-MLP</code>
        </p>
        <p>
          <em>A daily next step that feels possible to return to.</em>
        </p>
        <p>
          Mobile-first wellness <strong>PWA</strong> designed around realistic daily missions, 15-second and conversational activity logging, an AI coach with streaming and explicit confirmation before any write, optional guilt-free calorie tracking, a meal modifier, and <strong>Kintsugi</strong> compassionate gamification (permanent XP, Recovery Tokens, and Golden Repair after missed days).
        </p>
        <p>
          <kbd>Next.js 16</kbd> <kbd>Bun</kbd> <kbd>Neon Serverless Postgres</kbd> <kbd>Drizzle ORM</kbd> <kbd>Gemini AI Gateway</kbd> <kbd>Serwist PWA</kbd> <kbd>QStash</kbd>
        </p>
        <details>
          <summary><sub><strong>Engineering notes &amp; boundaries</strong></sub></summary>
          <br />
          <ul>
            <li><strong>AI Gateway &amp; layered memory:</strong> Centralized Gemini gateway with L0–L3 synthetic memory, Zod-validated structured outputs, and deterministic fallbacks.</li>
            <li><strong>Conservative wellness safety:</strong> Pre-execution safety classifier blocking clinical, extreme weight-loss, or disordered-eating patterns — strictly general wellness, never medical care.</li>
          </ul>
        </details>
      </td>
    </tr>
  </tbody>
</table>

<details>
  <summary><strong>Explore 8 additional shipped &amp; experimental systems — plus current R&amp;D</strong></summary>
  <br />
  <table>
    <thead>
      <tr>
        <th align="left" width="22%">Project</th>
        <th align="left" width="18%">Domain</th>
        <th align="left" width="38%">What it solves</th>
        <th align="left" width="22%">Key Stack</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong><a href="https://kamidev.work/work/ebejus">EBEJUS ↗</a></strong></td>
        <td><sub>Institutional Web</sub></td>
        <td>Public platform for emotional wellbeing, inclusive education, and social justice — orientation &amp; workshop paths, Leaflet map, ISR Facebook feed, WCAG AA.</td>
        <td><code>Next.js 16</code> · <code>GSAP</code> · <code>Leaflet</code> · <code>Vitest</code></td>
      </tr>
      <tr>
        <td><strong>Aluimar S.R.L.</strong></td>
        <td><sub>Business Software</sub></td>
        <td>Centralized catalog, inventory, sales orders, PDF invoices, immutable audit logs, and AES-256-GCM encrypted TOTP 2FA across 3 operational roles.</td>
        <td><code>Next.js 16</code> · <code>Bun</code> · <code>Neon / Drizzle</code> · <code>Auth.js v5</code></td>
      </tr>
      <tr>
        <td><strong>Alvin Games Store</strong></td>
        <td><sub>Commerce &amp; OCR</sub></td>
        <td>Gaming e-commerce PWA featuring 3-phase QR checkout, Gemini 2.5 Vision OCR receipt verification with duplicate-hash protection, and admin dashboard.</td>
        <td><code>Next.js 16</code> · <code>Firebase</code> · <code>Gemini 2.5</code> · <code>GSAP</code></td>
      </tr>
      <tr>
        <td><strong>Mosaïque</strong></td>
        <td><sub>Art &amp; Publishing</sub></td>
        <td>Dual artist portfolio, exhibitions, and private CMS with per-brand AI assistant, <code>use cache</code> + tag revalidation, and resilient media reporting.</td>
        <td><code>Next.js 16</code> · <code>Firebase</code> · <code>GSAP / Lenis</code> · <code>Zustand</code></td>
      </tr>
      <tr>
        <td><strong>Windoosh</strong></td>
        <td><sub>Desktop Software</sub></td>
        <td>100% offline image optimizer with AVX2/SIMD resizing, OxiPNG/libwebp/imagequant codecs, raw RGBA split-view canvas, and Windows 11 MSIX context menu.</td>
        <td><code>Rust</code> · <code>Tauri v2</code> · <code>Svelte 5</code> · <code>WinReg / MSIX</code></td>
      </tr>
      <tr>
        <td><strong>Promptier</strong></td>
        <td><sub>Local-First Tools</sub></td>
        <td>Zero-latency IndexedDB prompt vault with manual Outbox sync to Neon Postgres, BYOK AES-256-GCM Gemini suite, 3D tilt gallery, and public snapshots.</td>
        <td><code>Next.js 16</code> · <code>Dexie.js</code> · <code>Neon</code> · <code>Gemini</code></td>
      </tr>
      <tr>
        <td><strong>Triada AI</strong></td>
        <td><sub>Active Learning</sub></td>
        <td>Capture book pages into multimodal Vertex AI tutoring and a 6-mode Bloom's Taxonomy assessment engine with a mandatory retry queue.</td>
        <td><code>Next.js 16</code> · <code>Vertex AI</code> · <code>Firebase</code> · <code>Framer Motion</code></td>
      </tr>
      <tr>
        <td><strong>OKAMI Health</strong></td>
        <td><sub>Mobile Foundation</sub></td>
        <td>Offline-first modular monorepo foundation (EventBus, ModuleRegistry, SQLite/Drizzle + MMKV) that preceded and informed Kheal.</td>
        <td><code>Turborepo</code> · <code>Expo / RN</code> · <code>SQLite</code> · <code>Next.js</code></td>
      </tr>
      <tr>
        <td><strong>Kami AI</strong> <sub><em>(R&amp;D)</em></sub></td>
        <td><sub>Autonomous Ops</sub></td>
        <td>In-design sovereign multi-agent operations backbone for KamiDev with durable approval workflows, GraphRAG memory, and MCP-first integrations.</td>
        <td><code>Python / FastAPI</code> · <code>Temporal.io</code> · <code>pgvector</code> · <code>MCP</code></td>
      </tr>
    </tbody>
  </table>
</details>

<p align="right">
  <sub>See interactive previews &amp; full case studies at <strong><a href="https://kamidev.work/work">kamidev.work/work ↗</a></strong></sub>
</p>

<br />

<!-- ======================================================================= -->
<!-- 02 · HOW I WORK                                                         -->
<!-- ======================================================================= -->

<a id="how-i-work"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/section-02-craft-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/section-02-craft-light.svg" />
  <img src="./assets/section-02-craft-dark.svg" alt="02 / How I Work — Design, engineering and applied AI." width="100%" />
</picture>

<br />

<table>
  <tbody>
    <tr>
      <td width="33%" valign="top">
        <p><sub><strong>01 · DESIGN</strong></sub></p>
        <p><strong>Clarity before decoration.</strong></p>
        <p>
          I pay close attention to what someone sees the first time they open a product. Typography, hierarchy, and purposeful motion exist to answer one question: <em>what do I do next?</em>
        </p>
      </td>
      <td width="33%" valign="top">
        <p><sub><strong>02 · ENGINEERING</strong></sub></p>
        <p><strong>One action should be enough.</strong></p>
        <p>
          If a team copies the same details into three tools, that's where I start. I connect UI, transactional data, queues, and native hardware so each handoff stays reliable.
        </p>
      </td>
      <td width="33%" valign="top">
        <p><sub><strong>03 · APPLIED AI</strong></sub></p>
        <p><strong>Helpful, bounded, verifiable.</strong></p>
        <p>
          I build AI around real operational friction — structured outputs, explicit human confirmation before mutations, safety rails, and deterministic fallbacks when models fail.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<table>
  <tbody>
    <tr>
      <td width="33%" valign="top">
        <sub><strong>STEP 1 · UNDERSTAND THE WORK</strong></sub><br />
        Start with the people, the sticky note by the keyboard, and the handoffs. Define one concrete problem worth solving.
      </td>
      <td width="33%" valign="top">
        <sub><strong>STEP 2 · MAKE IT CLEAR</strong></sub><br />
        Map the real journey, design the screens, and walk through an early version together before locking in complexity.
      </td>
      <td width="33%" valign="top">
        <sub><strong>STEP 3 · BUILD THE WHOLE THING</strong></sub><br />
        Ship the connected interface, data layer, and automation with transparent scope, clean architecture, and real verification.
      </td>
    </tr>
  </tbody>
</table>

<br />

<!-- ======================================================================= -->
<!-- 03 · TECHNICAL STACK                                                    -->
<!-- ======================================================================= -->

<a id="technical-stack"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/section-03-stack-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/section-03-stack-light.svg" />
  <img src="./assets/section-03-stack-dark.svg" alt="03 / Technical Stack — Tools across the whole stack." width="100%" />
</picture>

<br />

<table>
  <thead>
    <tr>
      <th align="left" width="28%">Layer</th>
      <th align="left" width="72%">Production Technologies &amp; Practices</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Interface &amp; Motion</strong></td>
      <td>
        <kbd>TypeScript</kbd> <kbd>Next.js (App Router)</kbd> <kbd>React 19</kbd> <kbd>Svelte 5</kbd> <kbd>Tailwind CSS v4</kbd> <kbd>Radix UI</kbd> <kbd>GSAP</kbd> <kbd>Framer Motion</kbd> <kbd>Lenis</kbd> <kbd>PWA / Serwist</kbd>
      </td>
    </tr>
    <tr>
      <td><strong>Backend, Data &amp; Cloud</strong></td>
      <td>
        <kbd>PostgreSQL</kbd> <kbd>Supabase (RLS &amp; RPC)</kbd> <kbd>Neon Serverless</kbd> <kbd>Drizzle ORM</kbd> <kbd>Firebase / Firestore</kbd> <kbd>Upstash QStash &amp; Redis</kbd> <kbd>Bun</kbd> <kbd>Node.js</kbd> <kbd>Python / FastAPI</kbd> <kbd>Vercel &amp; GCP WIF</kbd>
      </td>
    </tr>
    <tr>
      <td><strong>Applied AI &amp; Channels</strong></td>
      <td>
        <kbd>Google GenAI / Vertex AI (Gemini)</kbd> <kbd>Structured Outputs (Zod)</kbd> <kbd>Multimodal Vision &amp; OCR</kbd> <kbd>Tool-Calling &amp; Confirmation Loops</kbd> <kbd>Meta Cloud API (WhatsApp / IG / Messenger)</kbd> <kbd>MCP</kbd>
      </td>
    </tr>
    <tr>
      <td><strong>Native &amp; Systems</strong></td>
      <td>
        <kbd>C++20 / MSVC</kbd> <kbd>Win32 &amp; DirectComposition</kbd> <kbd>WebView2</kbd> <kbd>Rust</kbd> <kbd>Tauri v2</kbd> <kbd>SQLite (WAL)</kbd> <kbd>XInput / USB HID</kbd> <kbd>XAudio2 / WASAPI</kbd> <kbd>CMake / CTest</kbd>
      </td>
    </tr>
    <tr>
      <td><strong>Architecture &amp; Craft</strong></td>
      <td>
        <kbd>Hexagonal (Ports &amp; Adapters)</kbd> <kbd>Local-First / Offline-First</kbd> <kbd>Idempotent Ledgers</kbd> <kbd>AES-256-GCM / TOTP / ECDSA</kbd> <kbd>Vitest</kbd> <kbd>Playwright</kbd> <kbd>WCAG AA</kbd>
      </td>
    </tr>
  </tbody>
</table>

<br />

<!-- ======================================================================= -->
<!-- 04 · BEHIND KAMIDEV                                                     -->
<!-- ======================================================================= -->

<a id="behind-kamidev"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/section-04-about-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/section-04-about-light.svg" />
  <img src="./assets/section-04-about-dark.svg" alt="04 / Behind KamiDev — From paper to software." width="100%" />
</picture>

<br />

<table>
  <tbody>
    <tr>
      <td width="62%" valign="top">
        <p><strong>You can call me Kami.</strong></p>
        <p>
          Before software, there was origami — learning early that missing the first fold by a millimetre shows up when one wing comes out shorter. By ten I was recreating objects with PowerPoint shapes; by fifteen I was drawing ink portraits of classmates; by seventeen I landed my first paid design job.
        </p>
        <p>
          Around the same time, I spent hours at the arcade playing <em>Pump It Up</em> (eventually becoming one of the top players in Latin America) while learning Japanese. My friends noticed how quickly I picked up new skills and started calling me <strong>Kami (神)</strong>.
        </p>
        <p>
          At nineteen, I picked up Lua to tweak a <em>Pump It Up</em> PC simulator. Seeing a few lines of code change what happened on screen pulled me into software. Soon after, I built an appointment booking system for the psychologists at <strong>CEPROSI</strong> — and they used it for years. Years later, I added <em>"Dev"</em> and gave my work a name: <strong>KamiDev</strong>.
        </p>
        <p>
          <sub>Today, I'm building KamiDev into a software company that teams around the world can count on — whether shipping custom products, deploying KChatB or Gescon, or stepping in alongside an existing team. <a href="https://kamidev.work/about"><strong>Read the full story (and play the arcade) at kamidev.work/about ↗</strong></a></sub>
        </p>
      </td>
      <td width="38%" valign="top">
        <p><sub><strong>PROFILE SNAPSHOT</strong></sub></p>
        <p>
          <strong>Name:</strong> Jorge Medrano <em>(Kami)</em><br />
          <strong>Brand:</strong> KamiDev<br />
          <strong>Portfolio:</strong> <a href="https://kamidev.work"><strong>kamidev.work ↗</strong></a><br />
          <strong>Direct Email:</strong> <a href="mailto:contact@kamidev.work">contact@kamidev.work</a>
        </p>
        <p><sub><strong>LANGUAGES</strong></sub></p>
        <p>
          <code>ES</code> <strong>Spanish</strong> — Native<br />
          <code>EN</code> <strong>English</strong> — Fluent <sub><em>(self-taught at 12)</em></sub><br />
          <code>JA</code> <strong>Japanese</strong> — Studying <sub><em>(goal: JLPT N3)</em></sub><br />
          <code>IT</code> <strong>Italian</strong> — Conversational <sub><em>(a bit rusty)</em></sub>
        </p>
        <p><sub><strong>BEYOND THE SCREEN</strong></sub></p>
        <p>
          <sub>Origami · Ink portraits · Karaoke · Rhythm games · Languages</sub>
        </p>
        <div align="right">
          <picture>
            <source media="(prefers-color-scheme: dark)" srcset="./assets/signature-dark.svg" />
            <source media="(prefers-color-scheme: light)" srcset="./assets/signature-light.svg" />
            <img src="./assets/signature-dark.svg" alt="KamiDev handwritten signature" width="168" />
          </picture>
        </div>
      </td>
    </tr>
  </tbody>
</table>

<br />

<!-- ======================================================================= -->
<!-- FOOTER · Sculpted Obsidian Panel with Animated Sheen Mark               -->
<!-- ======================================================================= -->

<div align="center">
  <a href="https://kamidev.work">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
      <img src="./assets/footer-dark.svg" alt="Let's build something useful — Explore kamidev.work — contact@kamidev.work" width="100%" />
    </picture>
  </a>
</div>

<div align="center">
  <sub>
    <strong><a href="https://kamidev.work">kamidev.work ↗</a></strong>
    &nbsp;·&nbsp;
    <a href="https://kamidev.work/work">Work</a>
    &nbsp;·&nbsp;
    <a href="https://kamidev.work/about">About</a>
    &nbsp;·&nbsp;
    <a href="https://kamidev.work/contact">Contact</a>
    &nbsp;·&nbsp;
    <a href="mailto:contact@kamidev.work">contact@kamidev.work</a>
    &nbsp;·&nbsp;
    <a href="#top">Back to top ↑</a>
  </sub>
</div>
