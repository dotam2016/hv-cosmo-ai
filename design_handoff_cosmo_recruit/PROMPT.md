# Build Prompt — Cosmo Holdings Recruitment Landing Page ("SCAN")

> **How to use this file:** Paste this whole document to Claude Code as the task brief.
> A working HTML design reference is bundled alongside it (`Cosmo Recruit.dc.html`)
> — open it in a browser to see the exact intended look, motion, and copy.

---

## ROLE / TASK

You are building a **single-page Japanese recruitment landing site** for **株式会社コスモホールディングス
(Cosmo Holdings Co., Ltd.)**, a beauty-industry group (wholesale beauty distribution + beauty-appliance
manufacturing). The page recruits ~20 mid-career hires/year across 3 group companies.

The bundled `Cosmo Recruit.dc.html` is a **high-fidelity design reference** — a prototype showing the
intended look and behavior. **Do not ship it as-is.** Recreate it in a real, production codebase using
the stack below (or, if dropping into an existing codebase, that codebase's framework + patterns).

**CEO art-direction note:** *"Not too flashy, but magnetic and attractive."* Editorial, cinematic,
Japanese-fashion-magazine feel — NOT a generic card-based corporate site.

---

## TECH STACK (CDN, no build step required)

- **Tailwind CSS v3** — layout & utilities
- **GSAP + ScrollTrigger** — desktop pinned scroll, parallax, scrubbed reveals
- **Lenis** — smooth scroll (desktop only; native scroll on mobile)
- **Splitting.js** *(or hand-rolled)* — per-character hero animation
- **Swiper.js** *(optional)* — mobile touch gallery / testimonials. The reference instead uses a
  GSAP yoyo film-strip + native scroll-snap; either is acceptable.

> The reference prototype was authored with inline styles (a streaming-preview constraint); in your
> build, use Tailwind classes / your framework's normal styling. Visual result must match.

---

## DESIGN SYSTEM

### Colors
| Token | Hex | Use |
|---|---|---|
| Near-black | `#111111` | Primary dark background, text on light |
| Warm cream | `#F5F0E8` | Light section background, text on dark |
| Gold accent | `#C9A96E` | Accent, labels, rules, CTA border, numbers unit |
| Cosmo coral | `#E8472B` | コスモ panel (energetic) |
| Craits navy | `#1D3557` | クレイツ panel (elegant) |
| Holistic slate | `#2D3A4A` | ホリスティックキュアーズ panel (calm/technical) |
| Deep navy | `#1a1a2e` | Entry CTA gradient end |

Panel gradients (left→dark): `linear-gradient(120deg, <accent> 0%, <darker> 58%, #111111 100%)`.

### Typography (Google Fonts)
- **Noto Serif JP** (400/600/700) — Japanese headings (elegant, editorial)
- **Noto Sans JP** (300/400/500) — body text
- **Inter** (300/400/500) — numbers, English labels, letter-spacing 0.2–0.3em

Type scale uses `clamp()` for fluid sizing. Hero H1 `clamp(2.6rem, 7vw, 6rem)`. Section H2
`clamp(1.9rem, 3.6vw, 3.2rem)`. Body `clamp(0.95rem, 1.3vw, 1.05rem)`, line-height ~1.9–2.

### Motion language
- Easing: `cubic-bezier(.22,1,.36,1)` for reveals; `sine.inOut` for ambient loops.
- Reveal pattern: opacity 0 + translateY(34px) → settle, staggered by `data-reveal-delay`.
- Numbers count up on enter-viewport (cubic ease-out, ~1.7s).

---

## PAGE STRUCTURE — 11 SECTIONS

### 01. Sticky Nav
- Left: `COSMO GROUP` (Inter, gold, 11px, letter-spacing .18em) over `コスモグループ採用サイト` (Noto Serif JP 14px).
- Right links: 会社について / グループ企業 / 募集職種 / 社員の声 + gold pill button **エントリー**.
- Transparent over hero; on scroll past ~55vh → `rgba(17,17,17,0.82)` + `backdrop-filter: blur(12px)` + gold-tinted bottom border. Transition .35s.
- Link underline grows on hover (gold).
- Mobile (≤768px): hide links, show hamburger (44×44) → full-screen overlay menu sliding in from right (`translateX(100%)→0`, opacity, .45s).
- A11y: `<nav role="navigation" aria-label="メインナビゲーション">`, skip link `コンテンツへスキップ` to `#main-content`.

### 02. Hero — `100dvh`
- Full-bleed background image (salon atmosphere) + dark overlay `linear-gradient(rgba(17,17,17,.48), rgba(17,17,17,.66))` + faint diagonal grain (`mix-blend: overlay`, opacity .12) + gold radial glow.
- Centered H1 (Noto Serif JP 600), two lines:
  ```
  美容の未来を、
  ともにつくる。
  ```
- Sub (Noto Sans JP 300, letter-spacing .18em): `コスモグループで働く`
- Bottom-left scroll indicator: `SCROLL` + thin gold line, `floatArrow` pulse.
- **Animation (desktop):** split H1 into chars; each fades+slides up (translateY 46px→0), stagger ~45ms/char, start ~300ms. Sub + scroll indicator fade in after. **Mobile:** simple CSS fade-up (no per-char).

### 03. Group Message — pinned (desktop)
- Background cream `#F5F0E8`, text `#111`.
- Pin section for ~180% scroll; reveal each line as scrub progresses (start opacity .14 → 1):
  ```
  「美しさ」を支える仕事が、
  地域を、人を、
  動かしていく。
  ```
  Noto Serif JP 600, `clamp(2rem, 5.4vw, 5rem)`, line-height 1.45.
- After lines: gold horizontal rule animates width `0 → 100px`.
- **Mobile:** unpinned; IntersectionObserver fade-in-up.

### 04. About — split-screen
- Desktop: left 50% image (salon/team/products), right 50% text. Mobile: stack (image top 56vh, text below).
- Right block: label `ABOUT` (Inter, gold, .3em) → H2 `コスモグループについて` → 3-line description →
  stats grid (2×2, plain text, NOT cards), numbers count up:
  - 創業 **2017**年 / 資本金 **3,300**万円 / 従業員 **71**名 / グループ会社 **3**社
- Description copy:
  > オリジナルのシャンプー・化粧品開発から、ヘアアイロン・ドライヤーなどの美容家電製造まで。私たちは「美しさ」を支えるプロダクトと技術で、全国のサロンとともに歩んでいます。

### 05. Group Companies — 3 full-screen panels (`100dvh` each)
Each: left 60% text (label `0N / GROUP COMPANY`, company name Noto Serif JP 700, tagline, 1–2 line
description, outlined `詳しく見る →` link), right 40% image with diagonal clip-path
`polygon(14% 0,100% 0,100% 100%,0 100%)`. Mobile: stack, image 38vh.

1. **株式会社コスモ** — bg coral. Tagline 「美容をもっと身近に、もっと豊かに。」 Desc: 美容ディーラーとして、全国のサロンを支える。エネルギッシュで挑戦を楽しむチームです。
2. **株式会社クレイツ** — bg navy. Tagline 「美しいを、デザインする。」 Desc: ヘアアイロン・ドライヤーの設計・開発。洗練された美しさを、確かな技術で形にします。
3. **株式会社ホリスティックキュアーズ** — bg slate. Tagline 「技術で、美を科学する。」 Desc: 機能性美容家電の品質管理・品質保証。落ち着いた環境で、技術を磨き続けます。

### 06. What We Do — text bands
- Background `#111`. Section label `WHAT WE DO` (gold) + H2 `私たちの事業`.
- 4 full-width bands, grid `120px 1fr auto`, separated by 1px hairlines:
  - 01 シャンプー・化粧品開発 — Original Product Development
  - 02 勉強会・技術講習 — Technical Training Sessions
  - 03 サロン開業サポート — Salon Launch Support
  - 04 ヘアショーイベント — Annual Hair Show Events
- Numbers Inter 300 gold; JP label Noto Serif JP. **Desktop:** each band slides in from alternating
  sides on scroll (GSAP scrub, x ±100). **Mobile:** fade-up; hide English subtitle.

### 07. 募集職種 — accordion bands (NOT cards)
- Background cream. Label `RECRUITMENT` + H2 `募集職種`.
- 3 full-width accordion items separated by hairlines. Collapsed: number + title + company/summary +
  `詳細を見る ↓` (chevron rotates 180° when open). Expanded: smooth height via
  `grid-template-rows: 0fr → 1fr` (.5s). Content grid (auto-fit minmax 220px):
  仕事内容 / 求める人材 / 勤務地 / 雇用形態 + gold `エントリーはこちら →` button.
- A11y: header `<button aria-expanded aria-controls="panel-N">`; panel `role="region" aria-labelledby`.
- Items:
  1. **営業職** — 株式会社コスモ — 中途採用メイン（若手歓迎・新卒可）
  2. **技術職・エンジニア** — クレイツ / ホリスティックキュアーズ — 機械設計・品質管理・電子系
  3. **新卒採用** — コスモグループ各社 — 年間1〜2名（営業・技術）
  *(Full 仕事内容/求める人材/勤務地/雇用形態 copy is in the HTML reference.)*

### 08. 社員の声 — full-screen testimonials
- Background `#111`. One testimonial fills viewport: full-bleed portrait + 62% dark overlay + centered
  quote (Noto Serif JP, `clamp(1.4rem,3.2vw,2.6rem)`) + name/dept/tenure (gold, small).
- Crossfade between 3 (opacity .8s). Minimal **dot nav** at bottom (44×44 hit targets; active dot gold).
  **Mobile:** Swiper touch swipe.
- Placeholder testimonials:
  1. 「美容の知識ゼロから始めた私が、今では全国のサロンオーナーと語り合える。」— 田中 優子 / コスモ営業部 / 入社3年目
  2. 「自分が設計した製品が、誰かの『美しい』を支えている。」— 佐藤 健 / クレイツ 設計開発部 / 入社6年目
  3. 「研修も先輩も手厚くて、未経験でも安心して挑戦できた。」— 鈴木 美咲 / 新卒入社 / 営業職 1年目

### 09. 私たちの職場 — film strip
- Background cream. H2 `私たちの職場` + sub `オフィス、開発室、品質管理ラボ — 働く環境をのぞいてみてください。`
- Horizontal strip of varying-aspect images (4/3 and 3/4), `flex; gap:24px; overflow hidden`.
  **Desktop:** GSAP gentle yoyo pan across the overflow (`sine.inOut`, pause on hover). **Mobile:**
  native `overflow-x:auto` + `scroll-snap`. Scrollbar hidden.
- 5 frames: エントランス / 受付 · 執務スペース · ミーティングルーム · 開発・実験室（R&D）· 品質管理・検査室.

### 10. Numbers — counters
- Background `#111`. Row of 4 (desktop) / 2×2 grid (mobile). Inter 300 cream numbers
  `clamp(3rem,6vw,5.5rem)`, gold unit, Noto Sans JP gold labels (.14em):
  - 71名 従業員数 · 3社 グループ会社 · 2017年 創業年 · 20名 年間採用人数
- Count up from 0 on enter-viewport.

### 11. Entry CTA — `100dvh`
- Background: dark canvas image (`images/entry.png`) with **`background-attachment: fixed`** (parallax)
  under overlay `linear-gradient(160deg, rgba(16,16,21,.74), rgba(26,26,46,.80))`. *(iOS Safari ignores
  fixed — acceptable degradation.)*
- Centered: label `ENTRY` (gold, .3em) → H2 `私たちと、美容の未来をつくりませんか。` (Noto Serif JP, cream) →
  sub → primary CTA **エントリーする** (1px gold border, transparent→gold on hover, idle `glowPulse`
  box-shadow, padding ~18px 56px) → secondary `お問い合わせ` text link.
- Contact: `m-ebisawa@cosmo-group.net` · `092-552-5560` (both `mailto:` / tel where relevant).
- Footer: `株式会社コスモホールディングス` + `© 2026 Cosmo Holdings Co., Ltd. All Rights Reserved.`

---

## RESPONSIVE STRATEGY (breakpoint 768px)

```js
const isMobile = window.matchMedia('(max-width: 768px)').matches;
```
- **Desktop:** Lenis + GSAP ScrollTrigger (pin Group Message, scrub bands, hero char split, film-strip pan).
- **Mobile:** NO Lenis, NO ScrollTrigger pins. Use IntersectionObserver for fade-ups; native scroll-snap
  / Swiper for galleries & testimonials. Stack all split/panel layouts. Hamburger overlay nav.
  All touch targets ≥ 44×44px. Type scales down via `clamp()`.

---

## ACCESSIBILITY
- Skip link to `#main-content`. Semantic landmarks (`nav`, `main`, `footer`, `section`).
- Accordion: `aria-expanded` / `aria-controls` / `role="region"` / `aria-labelledby`.
- Testimonial dots: `aria-label` per dot, 44×44 hit area.
- Sufficient contrast: cream/gold on dark; `#111` on cream. Overlays guarantee text legibility over photos.
- Respect `prefers-reduced-motion`: disable scrubbed/looping animations, keep content visible.

---

## ASSETS / IMAGERY

All section imagery is **placeholder stock from Unsplash** (free commercial license, no attribution
required) chosen for the demo. **Replace with the company's real photos before launch.** In the
reference, each is a drag-and-drop `<image-slot>` with a generated gradient as offline fallback.

| Slot | Theme | Demo URL (Unsplash photo id) |
|---|---|---|
| Hero | Salon, moody | `photo-1600948836101-f9ffda59d250` |
| About | Salon interior | `photo-1560066984-138dadb4c035` |
| Cosmo panel | Stylist at work | `photo-1562322140-8baeececf3df` |
| Craits panel | Design / sketching | `photo-1581092160562-40aa08e78837` |
| Holistic panel | Engineer / workstation | `photo-1581091226825-a6a2a5aee158` |
| Voice 1 (営業) | Woman portrait | `photo-1494790108377-be9c29b29330` |
| Voice 2 (engineer) | Man portrait | `photo-1500648767791-00dcc994a43e` |
| Voice 3 (新卒) | Woman portrait | `photo-1573497019940-1c28c88b4f3e` |
| Film: reception | Lounge | `photo-1524758631624-e2822e304c36` |
| Film: workspace | Office | `photo-1497366754035-f200968a6e72` |
| Film: meeting | Meeting room | `photo-1497366811353-6870744d04b2` |
| Film: R&D | Circuit board | `photo-1518770660439-4636190af475` |
| Film: QC | Monitoring screens | `photo-1581094794329-c8112a89af12` |

URL form: `https://images.unsplash.com/<id>?w=<width>&q=75&auto=format&fit=crop`.
Entry-section parallax background is a generated canvas image (`images/entry.png`) — regenerate or
replace with a branded photo.

---

## DELIVERABLE CHECKLIST
- [ ] All 11 sections, exact Japanese copy preserved.
- [ ] Color + type tokens applied; clamp-based fluid type.
- [ ] Desktop GSAP/Lenis motion; mobile IO fallbacks; 768px breakpoint behavior.
- [ ] Accordion, testimonial dots, mobile menu fully keyboard-accessible.
- [ ] Real-image replacement points documented and easy to swap.
- [ ] Entry CTA fixed-background parallax.
- [ ] Lighthouse: a11y ≥ 95, no layout shift, images lazy-loaded + responsive `srcset`.

## REFERENCE FILES IN THIS BUNDLE
- `Cosmo Recruit.dc.html` — high-fidelity design reference (open in browser).
- `images/` — generated gradient fallbacks + entry parallax background.
