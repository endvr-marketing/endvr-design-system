---
name: endvr-design
description: "ENDVR brand design system for building frontend interfaces, dashboards, data visualizations, React components, HTML pages, styled artifacts, branded documents (docx), and presentations (pptx). Use this skill whenever creating any visual output for ENDVR including dashboards, campaign reports, data viz, landing pages, internal tools, presentations, briefs, one-pagers, QBR reports, proposals, or any UI component. Triggers on any request involving ENDVR-branded visuals, charts, tables, metric cards, frontend code, branded documents, or presentations."
---

# ENDVR Design System

Apply ENDVR's brand identity to all visual output with pixel-perfect adherence to the design token system. This covers frontend (React/HTML), documents (docx), and presentations (pptx).

---

## Logo Assets

**Shared logo folder**: https://drive.google.com/drive/folders/1Z5in4ijNhuosatVwXGkuMuBlOVcON2Y2

To use logos in branded documents or presentations: first check `/mnt/user-data/uploads/` for any logos already uploaded in this conversation. If none are available, ask the user to upload the needed logo variant from the shared Drive folder linked above. Always use the appropriate variant:

| File | Size | Background | Use For |
|------|------|------------|---------|
| `ENDVR_Horizontal_Logo_New.jpg` | 1524×415 | Purple | **Primary** — document headers, presentation title slides, briefs |
| `endvr-logo.png` | 1920×792 | Purple | Large format — hero sections, cover pages |
| `ENDVR_Square_Logo.png` | 625×625 | Purple | Square/icon — favicons, small placements, social |
| `ENDVR-logo-white.png` | 2000×484 | Black | Dark backgrounds — dark mode headers, dark slides |
| `ENDVR-logo-white-300x73.png` | 300×73 | Black | Small white logo — document footers on dark bars, slide footers |

### Logo Placement Rules
- **Documents (docx)**: Place horizontal logo top-left of first page. Size to ~150px wide. Use purple-background variant on white pages.
- **Presentations (pptx)**: Title slide gets large horizontal logo centered. Content slides get small logo in footer or top-right corner.
- **HTML/React**: Use as `<img>` with appropriate variant. On dark backgrounds use white variant; on light backgrounds use purple variant.
- **Minimum clear space**: Always maintain padding equal to the height of the "E" character around all sides of the logo.
- **Never**: Stretch, rotate, recolor, or place the logo on a busy background without sufficient contrast.

---

## Core Design Tokens

### Colors (Light Mode — Marketing & Documents)
- **Primary**: `hsl(266 100% 56%)` — purple, CTAs and primary actions
- **Accent**: `hsl(30 100% 50%)` — orange, highlights only (use sparingly)
- **Background**: `hsl(0 0% 100%)` — white
- **Foreground**: `hsl(228 11% 24%)` — primary text
- **Muted**: `hsl(206 33% 94%)` — light backgrounds
- **Muted Foreground**: `hsl(0 0% 40%)` — secondary text
- **Card**: `hsl(252 33% 98%)` — card backgrounds (light purple tint)
- **Border**: `hsl(210 17% 88%)` — borders and dividers

### Colors (Dark Mode — Dashboards)
- **Dark BG**: `hsl(230 25% 8%)` — page background
- **Dark Card**: `hsl(232 25% 12%)` — elevated surfaces
- **Dark Card Hover**: `hsl(230 22% 16%)` — hover states
- **Dark Border**: `hsl(225 20% 18%)` — borders
- **Dark Text**: `hsl(220 20% 92%)` — primary text
- **Dark Text Muted**: `hsl(220 15% 55%)` — secondary text
- **Dark Text Dim**: `hsl(220 12% 38%)` — tertiary text

### Product Colors
| Product | Primary | Light Background |
|---------|---------|------------------|
| Consumer Cashback (CCB) | `hsl(200 70% 50%)` | `hsl(200 50% 85%)` |
| Sales Incentives | `hsl(266 100% 56%)` | `hsl(270 50% 85%)` |
| Digital Education | `hsl(40 90% 55%)` | `hsl(45 80% 85%)` |
| Frontline Insights | `hsl(145 70% 45%)` | `hsl(140 40% 85%)` |
| Display Maintenance | `hsl(30 100% 50%)` | `hsl(35 80% 85%)` |

### Typography
```css
font-family: 'Poppins', system-ui, sans-serif;
```

| Size | Usage | Weight | Line Height |
|------|-------|--------|-------------|
| 48px | Page titles, hero headlines | 700 | 1.2 |
| 36px | Section titles | 700 | 1.3 |
| 24px | Subsection titles, card headings | 600 | 1.4 |
| 20px | Small headings | 600 | 1.4 |
| 18px | Lead paragraphs | 400 | 1.7 |
| 16px | Body text | 400 | 1.7 |
| 14px | Captions, labels, table text | 400 | 1.5 |

**Load via**:
```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
```

**For documents (docx/pptx)**: Use Poppins if available on the system. Fallback to Calibri or Arial. Maintain the same size hierarchy scaled for print: 28pt titles, 20pt section heads, 14pt subheads, 11pt body, 9pt captions.

### Spacing System
- `section-sm`: 48px — tight spacing
- `section-md`: 64px — standard sections
- `section-lg`: 96px — generous separation
- `section-xl`: 128px — hero sections
- `container-padding`: 32px — horizontal padding
- `card-padding`: 24px — standard card padding
- `card-padding-lg`: 32px — large card padding

### Border Radius
- `rounded-sm`: 6px — badges, chips
- `rounded-md`: 8px — nested elements
- `rounded-lg`: 10px — standard cards, buttons
- `rounded-xl`: 20px — large cards

---

## Document Templates (docx)

When creating branded Word documents, apply these patterns. Reference the `docx` skill for technical implementation.

### Campaign Brief / One-Pager

**Structure**:
```
[Purple header bar with white ENDVR logo — full width]
[Document title — 28pt Poppins Bold, foreground color]
[Brand name / Campaign name — 20pt Poppins SemiBold, primary purple]

Campaign Overview
  [2-3 sentence summary of the campaign objective and products involved]

Campaign Details
  [Table: Campaign Type | Products/SKUs | Target Doors | Duration | Budget/Investment]

Objectives
  [What the brand wants to achieve — sell-through targets, education completion, etc.]

Audience
  [Which associates/stores are targeted and why]

Key Messaging
  [What associates need to know — product highlights, talking points, selling tips]

Success Metrics
  [How we'll measure: sell-through per door, education completion rate, ROI]

Next Steps
  [Timeline and action items]

[Purple footer bar with small white ENDVR logo and endvr.io]
```

**Design Notes**:
- Header: Full-width purple (`hsl(266 100% 56%)`) bar, 80px tall, white logo left-aligned
- Section headings: 14pt Poppins SemiBold, primary purple
- Body text: 11pt, foreground color (`hsl(228 11% 24%)`)
- Tables: Light purple header row (`hsl(252 33% 98%)`), border color dividers
- Footer: Full-width purple bar, 40px tall, small white logo centered, "endvr.io" right-aligned

### QBR / Performance Report

**Structure**:
```
[Purple header bar with white ENDVR logo]
[Brand Name] — Quarterly Business Review
[Quarter / Date Range — 16pt, muted foreground]

Executive Summary
  [2-3 sentences: total sell-through powered, ROI, key wins]

Performance Overview
  [KPI table: Sell-Through Powered | Investment | ROI | Doors Active | Associates Engaged | Education Completion Rate]

Campaign Results
  [Per-campaign breakdown with results]

Insights & Recommendations
  [What worked, what to scale, what to adjust]

Next Quarter Plan
  [Recommended campaigns, target doors, investment]

[Purple footer bar]
```

**Design Notes**:
- KPI values: 24pt Poppins Bold, primary purple
- KPI labels: 11pt, muted foreground
- Use product colors for campaign-type indicators (CCB blue, Incentives purple, Education gold, etc.)
- Charts: Follow data visualization patterns below

### Sales Proposal / Deck Brief (docx format)

**Structure**:
```
[Cover page: Full purple background, large white ENDVR logo centered, brand name, date]

Page 2: The Opportunity
  [Persona-specific problem framing from messaging skill]

Page 3: How ENDVR Powers Sell-Through
  [Solution overview — 3 pillars relevant to this brand]

Page 4: Recommended Campaign Plan
  [Products, timeline, target doors, investment]

Page 5: Expected Results
  [Proof points, comparable case studies, projected ROI]

Page 6: Next Steps
  [Clear CTA, timeline, contact]

[All pages: small white logo in footer on purple bar]
```

---

## Presentation Templates (pptx)

When creating branded PowerPoint presentations, apply these patterns. Reference the `pptx` skill for technical implementation.

### Slide Design System

**Title Slide**:
- Full purple background (`hsl(266 100% 56%)`)
- Large white ENDVR logo centered, upper third
- Title: 36pt Poppins Bold, white
- Subtitle: 18pt Poppins Regular, white at 80% opacity

**Section Divider Slide**:
- Full purple background
- Section title: 36pt Poppins Bold, white, centered

**Content Slide**:
- White background
- Small ENDVR logo top-right corner (purple variant, ~80px wide)
- Slide title: 24pt Poppins SemiBold, foreground color
- Body: 16pt Poppins Regular, foreground color
- Thin purple accent line below title (2px, primary purple)

**Data/Chart Slide**:
- White background
- Follow chart color sequence and styling rules below
- KPI callouts: 36pt Poppins Bold, primary purple

**Closing Slide**:
- Full purple background
- Large white ENDVR logo centered
- CTA text: 20pt Poppins SemiBold, white
- Contact details: 14pt, white at 80% opacity

### Slide Layout Rules
- Max 3 bullet points per slide (keep concise)
- Use icons or visuals over walls of text
- Product colors only within their product sections
- Always include page numbers (bottom-right, 9pt, muted)

---

## Data Visualization Patterns

### Chart Color Sequence (use in order)
1. Primary Purple: `hsl(266 100% 56%)` / soft: `hsla(266 100% 56% / 0.12)`
2. CCB Blue: `hsl(200 70% 50%)` / soft: `hsla(200 70% 50% / 0.12)`
3. Frontline Green: `hsl(145 70% 45%)` / soft: `hsla(145 70% 45% / 0.12)`
4. Digital Ed Gold: `hsl(40 90% 55%)` / soft: `hsla(40 90% 55% / 0.12)`
5. Display Orange: `hsl(30 100% 50%)` / soft: `hsla(30 100% 50% / 0.12)`
6. Secondary Purple: `hsl(270 50% 70%)` / soft: `hsla(270 50% 70% / 0.12)`
7. Destructive Red: `hsl(0 84% 60%)` / soft: `hsla(0 84% 60% / 0.12)`

### Chart Styling Rules
- **Axis labels**: 14px, muted-foreground color, no axis lines
- **Grid lines**: border color at 50% opacity, dashed (dark mode: dark-border at 30% opacity)
- **Tooltips**: card background, border outline, 8px radius, 12px font
- **Bar charts**: 6px rounded corners on bar ends
- **Line charts**: 2px stroke, dots on hover only
- **Legends**: 14px, placed above chart, 8px gap between items

---

## Table Patterns

### Light Mode Table
```
Header:         bg: muted            text: foreground (600 weight)    14px
Body rows:      bg: transparent      text: foreground                 14px
Alt rows:       bg: card             (for tables > 6 rows)
Hover:          bg: muted
Border:         bottom only, border color
Cell padding:   10px 12px
```

### Dark Mode Table
```
Header:         bg: dark-card        text: dark-text-muted (600)      14px    sticky
Body rows:      bg: transparent      text: dark-text                  14px
Alt rows:       bg: dark-card at 50% opacity
Hover:          bg: dark-card-hover
Border:         bottom only, dark-border
Cell padding:   10px 12px
```

### Status Badges in Tables
```tsx
// Active
className="px-2 py-1 text-xs font-semibold rounded-sm"
style={{ background: 'hsla(145 70% 45% / 0.12)', color: 'hsl(145 70% 45%)' }}

// Warning
style={{ background: 'hsla(40 90% 55% / 0.12)', color: 'hsl(40 90% 55%)' }}

// Error
style={{ background: 'hsla(0 84% 60% / 0.12)', color: 'hsl(0 84% 60%)' }}
```

---

## Metric / KPI Card Pattern
```tsx
<div className="relative rounded-lg border p-6">
  {/* 2px accent bar at top */}
  <div className="absolute top-0 left-0 right-0 h-0.5" 
       style={{ background: 'hsl(266 100% 56%)' }}></div>
  
  {/* Label */}
  <div className="text-xs font-semibold uppercase tracking-wider text-muted-foreground mb-2">
    Total Revenue
  </div>
  
  {/* Value */}
  <div className="text-3xl font-bold text-foreground mb-1">
    $1.2M
  </div>
  
  {/* Subtext */}
  <div className="text-sm text-muted-foreground">
    +12% from last month
  </div>
</div>
```

**Grid Layout**: `grid grid-cols-[repeat(auto-fit,minmax(160px,1fr))] gap-3`

**Accent Bar Colors**:
- Default: Primary purple
- US Region: CCB Blue `hsl(200 70% 50%)`
- CAN Region: Frontline Green `hsl(145 70% 45%)`
- Warning: Digital Ed Gold `hsl(40 90% 55%)`
- Critical: Destructive Red `hsl(0 84% 60%)`

---

## Component Patterns (Frontend)

### Button (Primary CTA)
```tsx
<button className="px-6 py-3 rounded-lg font-semibold text-base"
        style={{ background: 'hsl(266 100% 56%)', color: 'hsl(260 50% 98%)' }}>
  Get Started
</button>
```

### Card
```tsx
<div className="rounded-lg border p-6" 
     style={{ background: 'hsl(252 33% 98%)', borderColor: 'hsl(210 17% 88%)' }}>
  <h3 className="text-xl font-semibold mb-2">Card Title</h3>
  <p className="text-base text-muted-foreground">Card content</p>
</div>
```

### Dark Mode Card
```tsx
<div className="rounded-lg border p-6"
     style={{ 
       background: 'hsl(232 25% 12%)', 
       borderColor: 'hsl(225 20% 18%)',
       color: 'hsl(220 20% 92%)'
     }}>
  {/* content */}
</div>
```

---

## Critical Rules (DO/DON'T)

### DO
- Use **max 2-3 colors per component**
- Stick to **type scale** (no custom sizes)
- Use **primary purple** for CTAs, **accent orange sparingly**
- Apply **dark mode for dashboards**, light mode for marketing and documents
- Use **product colors only within their sections**
- Maintain **4.5:1 contrast minimum** for accessibility
- Use **semantic HTML** and proper ARIA labels
- Include **focus indicators** on interactive elements
- Always include the **ENDVR logo** in document headers and presentation title slides
- Use the **purple-background logo** on light backgrounds, **white logo** on dark backgrounds

### DON'T
- Don't mix product colors outside their sections
- Don't use accent orange for every button
- Don't create custom font sizes outside the scale
- Don't use font weights other than 400/600/700
- Don't use >3 type sizes per screen
- Don't use arbitrary pixel spacing values
- Don't remove focus outlines
- Don't use color alone to convey information
- Don't stretch, rotate, or recolor the ENDVR logo
- Don't place the logo on busy backgrounds without sufficient contrast

---

## Responsive Breakpoints
- **sm**: 640px — small tablets
- **md**: 768px — tablets
- **lg**: 1024px — laptops
- **xl**: 1280px — desktops
- **2xl**: 1400px — large desktops (container max-width)

**Always mobile-first**: base styles for mobile, enhance with `md:` / `lg:` / `xl:`

---

## Page Layout Patterns

### Dashboard (Dark Mode)
```
Header (title + filters)
→ Metric Cards Row (3-5 cards)
→ Primary Chart(s)
→ Detail Table
→ Data Quality Alerts (if applicable)
→ Footer
```

### Marketing Page (Light Mode)
```
Hero Section
→ Problem/Value Prop
→ Feature Pillars
→ Use Cases
→ Metrics/Social Proof
→ Testimonials
→ Final CTA
```

---

## CSS Variables Template
```css
:root {
  /* Light Mode */
  --primary: 266 100% 56%;
  --accent: 30 100% 50%;
  --background: 0 0% 100%;
  --foreground: 228 11% 24%;
  --muted: 206 33% 94%;
  --muted-foreground: 0 0% 40%;
  --card: 252 33% 98%;
  --border: 210 17% 88%;
  
  /* Dark Mode */
  --dark-bg: 230 25% 8%;
  --dark-card: 232 25% 12%;
  --dark-card-hover: 230 22% 16%;
  --dark-border: 225 20% 18%;
  --dark-text: 220 20% 92%;
  --dark-text-muted: 220 15% 55%;
  --dark-text-dim: 220 12% 38%;
}
```

Use as: `hsl(var(--primary))` or inline: `hsl(266 100% 56%)`

---

**When implementing**: Always load Poppins (or use Calibri fallback for documents), apply the color system consistently, use the exact type scale, follow component patterns for tables/metrics/charts, use the correct logo variant for the background, and respect the DO/DON'T rules for visual consistency across all ENDVR interfaces and documents.
