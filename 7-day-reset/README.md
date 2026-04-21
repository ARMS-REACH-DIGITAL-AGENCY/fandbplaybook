# F&B Playbook 7-Day Service Reset

A structured front-end entry experience designed to bridge cold prospects into F&B Playbook's existing ecosystem (memberships, training, team solutions).

## Overview

The 7-Day Service Reset is **not** a replacement for F&B Playbook. It's a **low-friction entry point** that:
- Gives new operators a clear starting point
- Helps them identify where their operation breaks under pressure
- Builds trust through practical, actionable frameworks
- Guides them into the right next step within F&B Playbook

## Assets Included

### Pages
- **`01-landing-page.html`** — Cold prospect landing page
  - Hero: "FIX THE CHAOS. RECLAIM CONTROL OF YOUR FLOOR."
  - Pain-based intro + all 7 days overview
  - Minimal form (First Name + Email)
  - CTA: "Get the Free 7-Day Reset"

- **`02-day1-experience.html`** — Day 1 experience page
  - "The Chaos Audit" framework
  - Three Pressure Points (Pre-Shift, Floor Leadership, Communication)
  - Actionable daily task
  - Bridge to Day 2

### Emails
- **`day1-email.html`** — Day 1 welcome email
  - Practical, empathetic tone
  - Explains Day 1 framework
  - CTA to Day 1 experience page
  - Merge tags: `{{FIRST_NAME}}`, `{{LINK_TO_DAY_1_PAGE}}`

### Graphics
- **`7day-overview-gold.png`** — Gold accent version (original)
  - 7-day timeline with frameworks
  - BEFORE/AFTER transformation
  - Suitable for presentations, printing, email

- **`7day-overview-green.png`** — Green accent version (alternative)
  - Same content as gold version
  - Alternative color scheme for variety

## Design System

All assets follow F&B Playbook's brand guidelines:

| Element | Value |
|---------|-------|
| Primary Background | #0f1419 (Dark Navy) |
| Secondary Background | #162a3a (Medium Navy) |
| Accent Color (Gold) | #d4af37 |
| Accent Color (Green) | #2d5a4a (Alternative) |
| Text Primary | #ffffff (White) |
| Text Secondary | #b0b8c0 (Light Gray) |
| Font (Headlines) | Playfair Display (serif) |
| Font (Body) | Inter (sans-serif) |

## Implementation

### In GHL

1. **Landing Page**
   - Copy HTML from `01-landing-page.html`
   - Paste into GHL page builder
   - Configure form submission to trigger automation
   - Automation: Form Submit → Send Day 1 Email

2. **Day 1 Experience Page**
   - Copy HTML from `02-day1-experience.html`
   - Paste into GHL page builder
   - Set button action to trigger Day 2 email

3. **Day 1 Email**
   - Copy HTML from `day1-email.html`
   - Paste into GHL email builder
   - Replace merge tags with GHL syntax
   - Set as automation trigger: Landing Page Form Submit → Send Day 1 Email

4. **Graphics**
   - Upload both PNG files to GHL media library
   - Use in presentations, email campaigns, or website

### Automation Flow

```
Landing Page Form Submit
    ↓
Send Day 1 Email (immediately or after 1 hour)
    ↓
Prospect clicks email CTA
    ↓
Day 1 Experience Page loads
    ↓
Prospect completes audit
    ↓
Prospect clicks "Ready for Day 2"
    ↓
Send Day 2 Email
    ↓
[Repeat for Days 3-7]
```

## Copy Tone & Psychology

All copy is designed to create this internal reaction:
- "This guy gets it."
- "This is practical."
- "This might actually help."
- "I want to see the next step."

### Key Positioning

- **NOT** a replacement for F&B Playbook
- **NOT** a standalone product
- **NOT** a preview of everything
- **NOT** a hard sell

- **IS** a guided first impression
- **IS** a trust-building mechanism
- **IS** a low-friction entry point
- **IS** a bridge into memberships, training, team solutions

## 7-Day Structure

| Day | Title | Framework | Purpose |
|-----|-------|-----------|---------|
| 1 | The Chaos Audit | Score pre-shift, floor leadership, communication | Diagnostic: Find pressure points |
| 2 | The Pre-Shift Reset | Template for shift objectives & staffing | Eliminate chaos before it starts |
| 3 | Floor Command Framework | Where to stand, what to watch | Move from firefighter to leader |
| 4 | Standardized Communication | Script packs & manager huddles | Unified language under pressure |
| 5 | Accountability Without Drama | Commitment tracker system | Follow-through without confrontation |
| 6 | Confident Service Recovery | Playcard for guest issues | Turn mistakes into training |
| 7 | The 30-Day Action Plan | Consolidate wins, assign owners | Transition to ongoing F&B Playbook |

## Target Avatar

- Independent restaurant owner, GM, or operator
- 1–5 locations
- Overwhelmed by operational chaos
- Skeptical of fluff, responsive to practical systems
- Wants: relief, control, quick wins, trust, proof

## Customization

### Colors
To change the accent color from gold to another color:
1. Find all instances of `#d4af37` (gold)
2. Replace with your desired hex color
3. Update in HTML files and regenerate graphics if needed

### Copy
All copy is editable. Key sections to customize:
- Headlines (match your specific positioning)
- Pain points (tailor to your target market)
- Day descriptions (add specific frameworks)
- CTA text (match your brand voice)

### Merge Tags
GHL merge tags vary by platform. Update these placeholders:
- `{{FIRST_NAME}}` → Your GHL first name tag
- `{{LINK_TO_DAY_1_PAGE}}` → Your Day 1 page URL

## Files & Structure

```
7-day-reset/
├── pages/
│   ├── 01-landing-page.html
│   └── 02-day1-experience.html
├── emails/
│   └── day1-email.html
├── graphics/
│   ├── 7day-overview-gold.png
│   └── 7day-overview-green.png
└── README.md (this file)
```

## Next Steps

1. **Review** all assets in your browser
2. **Test** forms and links
3. **Import** into GHL (copy-paste HTML)
4. **Configure** automation flows
5. **Create** Days 2-7 (same structure as Day 1)
6. **Launch** and monitor performance

## Notes

- All HTML files are clean, semantic, and GHL-compatible
- All copy is operator-first and practical (no fluff)
- All assets are fully responsive (mobile-friendly)
- All assets use official F&B Playbook branding
- No external dependencies—everything is self-contained

## Support

For questions or customization needs, refer to the original brief or contact the development team.

---

**Version**: 1.0  
**Last Updated**: April 21, 2026  
**Status**: Ready for Thursday presentation
