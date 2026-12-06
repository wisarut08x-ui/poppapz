# Project memory

## Product intent & audience

- Arthur TUTOR — tutoring/education platform with a membership system (login + registration flows), Thai-language audience.
- Recent focus: parity between desktop and mobile experiences for auth (login/register) entry points.

## Brand personality & voice

- Thai-language UI; friendly, service-oriented tone in responses ("ครับ/แล้ว" politeness particles used).
- Registration CTA uses a yellow "สมัครสมาชิก" button; login is a secondary "เข้าสู่ระบบ" button.

## Visual design & UX direction

- Desktop auth modal: two-column layout with a decorative left banner (image/text) and form on the right.
- Mobile: hamburger menu (≡, top-right) opens nav list; login + yellow register buttons appended at the bottom below a divider; menu auto-closes on tap.
- Mobile auth modal: hide left banner, single full-width column form, vertical scroll with no overflow; larger fonts/touch targets for small screens.
- Breakpoint-specific CSS rules used to hide/adapt modal banner on mobile.

## Decisions, constraints & rationale

- Entry files live in project root (not `/src`); `index.html` previously pointed to nonexistent `/src/main.tsx` causing build failure — fixed to reference root entry files.
- Auth buttons live only in the header/modal on desktop; mobile menu needed them added for feature parity.

## Open questions & assumptions

- Assumed yellow = brand accent color for primary registration CTA; confirm full brand palette/typography later.
- Breakpoint values for mobile styles not yet documented; verify consistency across components.
- Desktop auth modal behavior after mobile changes (banner retained) assumed unchanged per requirement.