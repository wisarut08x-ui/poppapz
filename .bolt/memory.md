# Project memory

## Product intent & audience

- Arthur TUTOR — Thai-language tutoring/education platform with membership system (login/registration flows); course catalog with course cards, detail modals, shopping bag ("ใส่กระเป๋า"), and search.
- Target audience includes parents and older adults — readability/legibility is an explicit priority (large, high-contrast text).
- Recent focus: parity between desktop and mobile experiences (auth entry points, cards, modals).

## Brand personality & voice

- Thai-language UI; friendly, service-oriented tone (politeness particles "ครับ").
- Registration CTA is a yellow "สมัครสมาชิก" button; login is secondary "เข้าสู่ระบบ".

## Visual design & UX direction

- Dark navy theme; high-contrast light-slate text palette established for body text: #E2E8F0 (card descriptions), #F1F5F9 (modal content lists), #CBD5E1 (sub-labels); muted grays brightened globally in modals, bag, search, quick-view.
- Course cards: description 14px/1.6 line-height; grade-level pill (ป.1 / ม.ต้น / ม.ปลาย) 12.5px semibold, balanced padding, must not overlap course code; "+ ใส่กระเป๋า" button 13.5px whitespace-nowrap; price text bolder.
- Equal-height cards per row via h-full/flex; no text overflow on mobile.
- Detail modal: "เนื้อหาในคอร์สนี้" list 15.5px with extra item spacing; top 3 info boxes (สถาบันกวดวิชา / สอนโดย / จำนวนครั้งที่เรียน) — sub-labels 13px #CBD5E1, values 15px.
- Desktop auth modal: two-column with decorative left banner; mobile: single full-width column, banner hidden via breakpoint CSS, larger fonts/touch targets.
- Mobile nav: hamburger (≡, top-right) with login + yellow register buttons below a divider; auto-closes on tap.

## Decisions, constraints & rationale

- Layouts, card grids, and color themes must stay intact; only font sizes/contrast may change — accessibility changes are non-destructive.
- Entry files live in project root (not `/src`); `index.html` was fixed to reference root entry files after a build failure.
- Auth buttons exist in header/modal (desktop) and mobile menu for parity.

## Open questions & assumptions

- Yellow assumed as brand accent for primary CTA; full palette/typography still to confirm.
- Mobile breakpoint values not documented; verify consistency across components.
- Baseline mobile description size was 9px (now 12.5px) — confirm no remaining undersized text elsewhere.