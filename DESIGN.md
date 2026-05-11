# DESIGN.md — NotMessy

> AI-powered accounting assistant for accountants in Moldova & Romania.
> Telegram-first document intake, automated extraction, multi-company dashboards.
>
> **Tagline:** *De la haos la ordine, automat.* / *From chaos to order — automatically.*

---

## Brand Context

NotMessy is a B2B SaaS for independent accountants managing 8-15 client companies. The product captures receipt and invoice photos sent through Telegram groups (where founders, employees, and contractors already operate daily) and extracts structured data — supplier, amount, VAT, date, category, payee — automatically. Accountants verify edge cases in a web dashboard and export monthly to 1C, Edelweiss, or for tax filings.

**Target user (Maria, 35-50):** Independent accountant in Chișinău. Manages 8-15 clients (small restaurants, photo studios, construction firms, retail). Works in Excel and 1C. Pays SaaS subscriptions from the firm's budget. Values reliability, professional appearance, and tools that respect her time. Not a Gen Z consumer. Not someone who wants gamification or playful illustrations. Someone who wants competent, calm, trustworthy software.

**Positioning:** Pentru contabilele independente și firmele mici din RM care procesează manual sute de bonuri primite prin Telegram/WhatsApp, NotMessy este platforma de automatizare contabilă primară care extrage, structurează și exportă documentele direct din chat-urile zilnice — spre deosebire de 1C/Edelweiss (manual input) sau DEXT/Hubdoc (no Telegram, no RO). Eliminăm pasul de digitizare, nu îl optimizăm.

---

## Brand Values (each one drives concrete design decisions)

**Calm > Excitement.** Contabilii lucrează cu cifre care contează. O eroare de 200 lei poate însemna o amendă. Vor un produs care le inspiră încredere prin liniște vizuală, nu prin animații exuberante sau culori saturate. *Translates to:* lime saturat (#9FE070) ca accent rar — 1-2 elemente per ecran, niciodată fundal dominant; animații sub 300ms cu ease-out; tipografie cu line-height generos; numerele uriașe sunt focal points liniștiți, nu spectaculoși.

**Precision > Approximation.** Contabilitatea e domeniul în care "aproximativ" nu există. *Translates to:* JetBrains Mono pentru toate cifrele tehnice (IDNO 13 cifre, numere documente, sume detaliate); alignment riguros — coloane care se aliniază la zecimală; confidence scores afișate explicit (98%, nu "aproximativ"); erori afișate exact ("Nu am putut citi TVA-ul din document #1247", nu "Eroare procesare").

**Transparency > Magic.** Magic e zgomot; transparency e încredere. *Translates to:* niciodată "AI a făcut magie" sau "Powered by AI ✨"; confidence scores vizibile pe extracții incerte; audit trail vizibil (cine, ce, când); fără black boxes — utilizatorul poate vedea raw text-ul OCR dacă vrea.

**Local Fluency > Global Generic.** Suntem produs pentru Moldova, începând cu Moldova. *Translates to:* limba primară RO cu terminologie contabilă moldovenească corectă; exemple onboarding cu nume reale moldovenești (SRL "Linella", SA "Moldcell"); iconografia recunoaște documente reale moldovenești; tonul recunoaște realități locale ("exportă pentru 1C", nu "exportă pentru ERP").

---

## Voice & Tone

**Voice attributes (constant across contexts):**
- **Clear** — niciodată jargon AI gratuit. Niciodată propoziții lungi când scurte ajung.
- **Confident** — "Extragem suma și TVA-ul" nu "Încercăm să extragem".
- **Practical** — vorbim despre munca reală (exportul lunar, declarația TVA, închiderea de lună), nu despre "transformare digitală".
- **Respectful of expertise** — Maria știe contabilitate mai bine decât noi. Asistăm un expert, nu educăm un începător.

**Tone examples by context:**

| Context | Example |
|---|---|
| Onboarding | "Adaugă prima firmă. Apoi invită bot-ul `@NotMessyBot` în grupul Telegram al firmei. Documentele apar aici automat." |
| Error | "Nu am putut citi suma din acest document. Imaginea e prea închisă. Roagă să retrimită poza cu lumină mai bună, sau introdu suma manual mai jos." |
| Success | "247 documente exportate în `decembrie-2025.xlsx`. Verifică suma totală: 184,520.50 MDL." |
| Marketing hero | "Bonurile firmelor tale, structurate automat din Telegram. Invită bot-ul în grupul fiecărei firme. Angajații trimit poze. Tu primești date curate, exportabile pentru 1C." |
| Support | "Văd problema — exportul nu include documentele din ultima săptămână când filtrul e pe «Aprobate». Reparăm în 24h. Între timp, exportă fără filtru și șterge manual din Excel." |

**Do / Don't:**

| Do | Don't |
|---|---|
| "Document procesat" | "AI a făcut magie ✨" |
| "247 bonuri • 184,520.50 MDL" | "Wow, atâtea documente!" |
| "Nu am putut citi suma" | "Oops! Ceva nu a mers bine" |
| "Exportă pentru 1C" | "Sincronizează cu ERP-ul tău" |
| "Invită bot-ul în grup" | "Conectează ecosistemul Telegram" |
| "Verifică suma totală" | "Asigură-te că totul e perfect 💯" |
| "Bot-ul răspunde în 30 secunde" | "Procesare lightning-fast ⚡" |
| "Eroare la #1247: TVA ilizibil" | "A apărut o problemă neașteptată" |

**Vocabular preferat:** document, bon, factură, extragere, procesare, export, IDNO, TVA, sumă, dată, furnizor, categorie, grup Telegram, bot, firmă, contabil, lună, declarație, conformitate, verificare, corectare.

**Vocabular interzis:** AI magic, smart, intelligent, revolutionary, seamless, frictionless, leverage, synergy, ecosystem, transform, empower, unleash, supercharge, game-changer, next-gen, cutting-edge, world-class.

**Niciodată în UI/marketing:** emojis în mesaje system; exclamation marks (un singur "!" la onboarding success e maximum); CAPS LOCK pentru emfază; termeni anglicizați gratuiți când avem echivalent RO clar.

---

## Visual Foundations

### Aesthetic Direction

Hybrid: 80% inspired by Fynix (Behance AI Finance SaaS) + 20% NotMessy signature.

**From Fynix:** lime accent + ink-green dark, rounded cards (large radius), big numbers as focal points, subtle glassmorphism, thin-line iconography in circles, hero card with organic pattern background.

**NotMessy signature:**
1. **JetBrains Mono for technical numerals only** — IDNO (13 digits), document IDs, detailed amounts in table columns. Body text and big metric numbers stay sans. This is the single most important typographic decision: it signals precision focus and differentiates NotMessy from every other AI fintech screenshot on Behance.
2. **Lime is a rare accent**, not a dominant background. Lime appears as: primary button background, hero card background (singular, once per screen max), positive sparklines, "approved" badges. Everything else: white on near-white, ink-green for text. The 1-2-elements-per-screen rule is non-negotiable.

### Logo

Final direction: **Symbol stack + wordmark** (chosen from 3 explored directions).

Concept: an abstract symbol of 3 horizontal lines representing stacked documents, where the middle line is offset 2 units to the right ("almost aligned but not quite") in lime, while the others are perfectly aligned in ink-green. The signature visual is the "ordering motion" the offset implies — captures the brand metaphor literally.

**Construction grid:** 24×24 units. 3 horizontal lines, each 16-20 units wide, 2 units tall. Vertical spacing 3 units. Middle line offset horizontally 2 units. Wordmark "NotMessy" set in Urbanist Bold or Plus Jakarta Sans Bold, optical-sized for the lockup.

**Scale behavior:**
- 16px favicon → symbol only (3 lines)
- 24-48px → symbol + wordmark, ratio 1:3.5
- 200px+ → full lockup with subtle line treatment (rounded ends, lime accent on the offset line)

**Variants:** standalone symbol for app icon/Telegram bot avatar/favicon · horizontal lockup for headers · vertical lockup for social squares · mono for low-fidelity contexts · color (offset line in lime, others in ink-green).

### Signature Pattern — "Emergent Grid"

For hero cards, marketing materials, loading states. NOT a copy of Fynix's organic rings.

**Concept:** a grid of geometric elements (small squares or rectangles) where most are perfectly aligned but ~5-10% are subtly offset by 1-2 units. Visualizes the brand metaphor: order with controlled anomalies that the product resolves.

**Tech execution:**
- 48×48px grid cells with 8px gaps
- Each cell contains a 16×16px square (rounded radius xs)
- 90% of squares perfectly centered; 5-10% offset by 1-2px on x or y axis
- Color: white squares with 12-15% opacity on lime-400 background (when used on hero) OR ink-green-700 squares with 6% opacity on neutral-0 (when used as subtle utility pattern)

**Where it appears:**
- Hero card "documente luna asta" (lime background variant) — singular, max once per screen
- Onboarding empty states ("Documentele tale vor apărea aici")
- Marketing landing hero shots
- Loading shimmer (cells animate sequentially)

### Light / Dark Mode

Light mode is v1 default. Dark mode is v2 confirmed. Mapping already established in semantic aliases so v2 ships without refactoring components.

In dark mode: lime stays identical (it works on both white and dark green); ink-green inverts to neutral; bg.primary becomes ink-800; text.primary becomes neutral-50.

---

## Design Tokens

Two layers: `core` (primitive raw values) and `semantic` (aliases). **Components reference semantic only, never core directly.** This separation is non-negotiable — dark mode and brand evolution v2 will change only the semantic→core mapping, leaving components untouched.

### Colors — core

**Lime (signature accent, 10 tiers):**

```
lime.50   #F4FCEB    Tinted backgrounds, badge "approved"
lime.100  #E6F8D2
lime.200  #D0F0AB
lime.300  #B8E68A
lime.400  #9FE070    SIGNATURE — accent rare, max 1-2 per screen
lime.500  #7FC451    Hover state
lime.600  #5FA035    "text.brand" on light — passes AA
lime.700  #467A24
lime.800  #325818
lime.900  #1E3A0D
```

**Critical rule:** `lime.400` is NEVER text on white (contrast 1.47:1 fails WCAG). For branded text on light backgrounds use `lime.600` (passes AA at 14px+). On lime.400 backgrounds, text is ALWAYS `ink.700` or `ink.800` — never white.

**Ink-green (typography primary, 10 tiers):**

```
ink.50    #E8F0EE
ink.100   #C9DCD8
ink.200   #A2C0B9
ink.300   #78A199
ink.400   #4F8278    text.secondary (warm green undertone vs neutral gray)
ink.500   #2D5C53
ink.600   #0D2F28    SIGNATURE — typography primary default
ink.700   #0A241F    Text on lime backgrounds
ink.800   #071A16    Dark mode bg.primary (v2)
ink.900   #04100D
```

The choice to map `text.primary` to `ink.600` (not `neutral.900`) gives the entire interface a subtle warm green undertone — this is what differentiates NotMessy from generic gray-on-white SaaS.

**Neutral (utility grays, 13 tiers):**

```
neutral.0   #FFFFFF   bg.primary
neutral.25  #FCFCFC
neutral.50  #F7F7F7   bg.secondary
neutral.100 #EFEFEF   bg.tertiary, border.subtle
neutral.200 #E2E2E2   border.default
neutral.300 #CDCDCD   border.strong
neutral.400 #A8A8A8   text.disabled
neutral.500 #7A7A7A   text.tertiary
neutral.600 #5C5C5C
neutral.700 #404040
neutral.800 #2A2A2A
neutral.900 #161616
neutral.950 #000000
```

Don't use neutrals for text.primary — that's always `ink.600`. Neutrals appear for disabled (`neutral.400`) and tertiary (`neutral.500`).

**Feedback colors (6 tiers each: 50, 100, 400, 500, 600, 700):**

- **success.500 #1DAA60** — mature green, distinct from lime. Lime = brand. Success = state. Never confuse them.
- **warning.500 #E0962A** — amber
- **danger.500 #DC2626** — red
- **info.500 #0284C7** — blue

Each has matching bg (50), fg (600), border (400) trio validated for WCAG AA in toast/card combinations.

**Chart series (5 colors, intentional order):**

1. `chart.series.1` — lime.400 (brand seria principală)
2. `chart.series.2` — ink.500
3. `chart.series.3` — info.500
4. `chart.series.4` — warning.500
5. `chart.series.5` — ink.300

Plus explicit `chart.positive` (success.500) and `chart.negative` (danger.500) for change/profit-loss. **Don't use lime for "positive" in financial context** — Moldovan accountant reads lime as "brand", not as "positive".

### Colors — semantic aliases (use these in components)

```
bg.primary          → neutral.0
bg.secondary        → neutral.50
bg.tertiary         → neutral.100
bg.elevated         → neutral.0  (with shadow)

text.primary        → ink.600
text.secondary      → ink.400
text.tertiary       → neutral.500
text.disabled       → neutral.400
text.inverse        → neutral.0
text.brand          → lime.600  (NOT lime.400 — contrast)
text.onAccent       → ink.700   (text on lime.400 backgrounds)

border.subtle       → neutral.100
border.default      → neutral.200
border.strong       → neutral.300
border.brand        → lime.400
border.focus        → lime.500

accent.primary      → lime.400
accent.hover        → lime.500
accent.pressed      → lime.600
accent.subtle       → lime.50

feedback.success.{bg, fg, border}    → success.{50, 600, 400}
feedback.warning.{bg, fg, border}    → warning.{50, 600, 400}
feedback.danger.{bg, fg, border}     → danger.{50, 600, 400}
feedback.info.{bg, fg, border}       → info.{50, 600, 400}
```

### Typography

**Three families, three roles:**

| Family | Role | Why |
|---|---|---|
| **Urbanist** | Display, headings, hero metrics | Geometric, modern, prietenoasă fără să fie playful. Excellent at large sizes (32px+) |
| **Plus Jakarta Sans** | Body, labels, UI text general | Neutral SaaS, good x-height, readable at 13-16px |
| **JetBrains Mono** | Technical numerals (signature) | Tabular figures, distinct zero, predictable widths. The NotMessy signature. |

Two sans families instead of one is deliberate: Urbanist has personality at large sizes but becomes slightly too tight at body sizes. Plus Jakarta Sans solves that. The visual difference is subtle enough that readers don't consciously notice, but present enough to give the brand typographic rhythm.

**FontSizes (16 steps, dense scale):**

```
11, 12, 13, 14, 15, 16, 18, 20, 24, 28, 32, 40, 48, 56, 64, 72
```

Body & label sizes 11-16 have 1px increments because B2B dashboards have many text sizes adjacent (table rows, labels, captions). Heading 18-32 has 2-4px jumps. Display 40-72 has large jumps for hero moments.

**Don't use sizes outside the scale.** If you feel the need for "14.5px", either the scale needs revision or the context is wrong. Report up, don't hack.

**LineHeight (5 tiers, semantic):**

```
tight   1.1    Display sizes 40px+ and hero metrics
snug    1.25   Headings 18-32px, metric.default, label.large
normal  1.4    body.small, body.tiny, code, metric.technical
relaxed 1.5    body.default, body.large (paragraph rule)
loose   1.65   Reserved (legal text, long-form)
```

**LetterSpacing:**

```
tighter  -0.03em   Display sizes 48px+ (Urbanist becomes too airy)
tight    -0.02em   Headings 24-40px
normal    0        Body, labels, metric.technical
wide      0.02em   Small uppercase labels
wider     0.1em    Tabular column headers (rare)
```

**Semantic typography aliases (use these, not raw sizes):**

```
display.hero       Urbanist 800 / 72px / 1.1 / -0.03   Marketing hero only
display.large      Urbanist 700 / 56px / 1.1 / -0.03
display.medium     Urbanist 700 / 40px / 1.1 / -0.02
display.small      Urbanist 600 / 32px / 1.25 / -0.02

heading.h1         Urbanist 700 / 28px / 1.25 / -0.02   Page titles
heading.h2         Urbanist 600 / 24px / 1.25 / -0.02   Section titles
heading.h3         Urbanist 600 / 20px / 1.25 / -0.01   Subsection
heading.h4         PJS 600 / 18px / 1.4 / -0.01         Card titles

body.large         PJS 400 / 16px / 1.5 / 0             Body emphasis
body.default       PJS 400 / 15px / 1.5 / 0             Default body
body.small         PJS 400 / 13px / 1.4 / 0             Captions
body.tiny          PJS 400 / 11px / 1.4 / 0             Micro

label.large        PJS 500 / 14px / 1.4 / 0             Default form labels
label.default      PJS 500 / 13px / 1.4 / 0             Compact labels
label.small        PJS 500 / 11px / 1.4 / 0.02          Uppercase tags

metric.hero        Urbanist 600 / 56px / 1.1 / -0.03    Big numbers (sans)
metric.large       Urbanist 600 / 40px / 1.1 / -0.02
metric.default     Urbanist 600 / 28px / 1.25 / -0.02
metric.technical   JetBrains Mono 500 / 14px / 1.4 / 0  CIFRE TEHNICE — IDNO, sume tabel, document IDs

code.default       JetBrains Mono 400 / 13px / 1.4 / 0
```

**The critical rule:** semantic aliases already pair fontSize with lineHeight and letterSpacing. Don't combine arbitrarily in Figma. If you see `body.default`, it's guaranteed 15px / 1.5 / 0. This prevents the fragmentation seen in 90% of immature design systems.

### Spacing — 4pt grid

```
spacing.0    0px
spacing.1    4px
spacing.2    8px
spacing.3    12px
spacing.4    16px     Default card padding small
spacing.5    20px
spacing.6    24px     Default card padding
spacing.8    32px
spacing.10   40px
spacing.12   48px     Section spacing
spacing.16   64px
spacing.20   80px
spacing.24   96px
spacing.32   128px    Page-level vertical spacing
```

4pt grid, no 4.5 or 6px values. Density-aware: cards use 24px internal, dense tables use 12-16px, page sections use 48-96px.

### Radius

```
radius.none    0
radius.xs      4px      Tiny chips, inline tags
radius.sm      6px      Buttons sm, inputs sm
radius.md      10px     Buttons md, inputs md (default)
radius.lg      14px     Cards default
radius.xl      20px     Hero cards
radius.2xl     24px     Modal containers
radius.3xl     32px     Large marketing cards
radius.full    9999px   Avatars, pills, switches
```

Cards default to `radius.lg` (14px). Hero cards (the lime-background ones) use `radius.xl` (20px) — slightly more rounded matches Fynix-inspired aesthetic.

### Shadows

```
shadow.xs      0 1px 2px rgba(13, 47, 40, 0.05)
shadow.sm      0 1px 3px rgba(13, 47, 40, 0.08), 0 1px 2px rgba(13, 47, 40, 0.06)
shadow.md      0 4px 6px -1px rgba(13, 47, 40, 0.08), 0 2px 4px -1px rgba(13, 47, 40, 0.04)
shadow.lg      0 10px 15px -3px rgba(13, 47, 40, 0.10), 0 4px 6px -2px rgba(13, 47, 40, 0.05)
shadow.glow.lime    0 0 0 4px rgba(159, 224, 112, 0.20), 0 4px 12px rgba(127, 196, 81, 0.30)
```

Shadow colors use ink-green tint (not neutral gray) — preserves brand undertone. `shadow.glow.lime` is the "hero CTA" shadow, max 1-2 per landing page.

### Motion

```
duration.instant    0ms
duration.fast       150ms    Hover, focus
duration.default    250ms    Most transitions
duration.slow       400ms    Modal entry, page transitions
duration.slower     600ms    Loading skeletons

easing.linear       cubic-bezier(0, 0, 1, 1)
easing.in           cubic-bezier(0.4, 0, 1, 1)
easing.out          cubic-bezier(0, 0, 0.2, 1)     Default
easing.inOut        cubic-bezier(0.4, 0, 0.2, 1)
easing.spring       cubic-bezier(0.34, 1.56, 0.64, 1)
```

Default transition: `250ms ease-out`. Never exceed 400ms for UI state changes. Spring easing only for delight moments (success confirmations), never for default UI feedback.

### Z-index

```
hidden     -1
base        0
elevated    10     Sticky elements, raised cards
sticky      100    Sticky headers
dropdown    200
overlay     300    Backdrops
modal       400
toast       500
tooltip     600
```

---

## Component Library

22 components. All components reference semantic tokens only. Anatomy notation: `container → [parts]`. Variants and states explicit.

### 1. Button

`container → [leading-icon?] → label → [trailing-icon?] → [loading-spinner?]`

**Variants:** `primary` (CTA principal, max 1 per page) · `secondary` (acțiuni secundare) · `ghost` (acțiuni terțiare) · `danger` (acțiuni distructive) · `icon-only` (toolbars, tooltip obligatoriu).

**Sizes:** sm (32px) · md (40px, default) · lg (48px).

**States:** default · hover · active · focus-visible · disabled · loading.

**Critical tokens:**
- Primary: bg `accent.primary` (lime.400), text `text.onAccent` (ink.700 — NEVER white)
- Primary hover: bg `accent.hover` (lime.500)
- Primary focus: outline `2px solid {border.focus}` offset 2px
- Primary "hero" variant (landing CTA only, max 1-2 per page): adds `shadow.glow.lime`
- Secondary: bg `bg.primary`, text `text.primary`, border `1px solid {border.default}`
- Danger: bg `feedback.danger.fg` (danger.600), text `text.inverse` (white — danger is the exception)

**Spacing (sm/md/lg):** padding-x 12/16/20px, padding-y 4/8/12px, icon 14/16/18px, gap icon-label 8px, radius sm/md/lg.

**Typography:** `label.large` (14px medium) for md/lg, `label.default` (13px medium) for sm.

### 2. Input field

`container → [leading-icon?] → [prefix?] → input → [suffix?] → [trailing-icon?]` plus optional `label` above and `helper-text` below.

**Variants:** default · with-icon · with-prefix-suffix (currency: MDL, dimensions: %) · with-helper.

**States:** default · focus · error · disabled · success (rare — for validated fields like IDNO).

**Critical tokens:**
- Default: bg `bg.primary`, border `1px solid {border.default}`, radius `radius.md`
- Focus: border `1.5px solid {border.focus}` (lime.500), outline `4px {accent.subtle}` (lime.50 ring)
- Error: border `1.5px solid {feedback.danger.fg}`, helper-text in `feedback.danger.fg`
- Disabled: bg `bg.tertiary`, text `text.disabled`, cursor not-allowed

**Sizes:** sm (32px) · md (40px, default) · lg (48px). Padding-x: 12/14/16px.

**Typography:** `body.default` (15px) for input value, `label.default` for label above, `body.tiny` (11px) for helper.

**Special: technical-input variant** (for IDNO, document numbers, amounts): input value uses `metric.technical` (JetBrains Mono 14px) instead of `body.default`. Critical for visual consistency — IDNO 1013600025478 in mono lines up with all other 13-digit IDNOs in the app.

### 3. Select dropdown

`trigger (input-like) → menu (popover) → [option list, optionally grouped]`

**Variants:** single-select · multi-select (with checkboxes in options) · searchable (input in trigger filters options) · grouped (sections with headers in menu).

**Menu styling:** bg `bg.elevated`, shadow `shadow.lg`, radius `radius.md`, padding `spacing.1` (4px) around list, max-height 320px scrollable.

**Option:** padding `spacing.3 spacing.4` (12px / 16px), `body.default`, hover bg `bg.tertiary`, selected has lime check icon and bg `accent.subtle`.

**Keyboard:** Arrow up/down navigates, Enter selects, Esc closes, Type-ahead for first letter search.

### 4. Checkbox & Radio

Both 18×18px square (checkbox) or circle (radio). Border `1.5px solid {border.strong}`. Checked: bg `accent.primary` (lime), check icon `ink.700` (NOT white — same rule as button primary).

States: default · hover (border `border.focus`) · checked · indeterminate (checkbox only — small dash) · disabled · focus-visible (ring 2px lime).

Hit area extends 8px beyond visual (40×40px tap target).

### 5. Switch / Toggle

Track 36×20px, thumb 16×16px. Off: track `bg.tertiary`, thumb `bg.primary`. On: track `accent.primary` (lime), thumb `bg.primary`. Animation: thumb translates 16px in 200ms ease-out.

Hit area: 40×24px minimum. Always paired with label, never standalone.

### 6. Textarea

Same as Input but multi-line. Min-height 80px, auto-resize up to 240px then scroll. Optional character count bottom-right in `body.tiny` `text.tertiary` (turns warning if > 80% capacity).

### 7. Date Picker

Critical for accounting (period selection, document dates). Two modes:

**Single date:** input shows DD.MM.YYYY in `metric.technical` (mono). Popover calendar uses Urbanist for month/year header, mono for day numbers. Selected day: bg `accent.primary`, text `ink.700`. Today: outline `1px solid {accent.primary}`. Other-month days: `text.disabled`.

**Date range:** two inputs side-by-side. Range visualization: filled `accent.subtle` (lime.50) between start and end, with darker `accent.primary` on the endpoints.

Preset chips above calendar: "Luna asta" · "Luna trecută" · "Trimestrul" · "Anul curent" · "Ultimele 30 zile".

### 8. Badge (status badges)

Small (24px height) status indicator. Padding `spacing.1 spacing.2` (4px / 8px). Radius `radius.full`. Typography `label.small` (11px medium uppercase).

**Status variants for documents:**
- **Procesat** (success) — bg `feedback.success.bg` (success.50), text `feedback.success.fg` (success.600), border `feedback.success.border`
- **De verificat** (warning) — warning trio, used when confidence < 85%
- **Eroare** (danger) — danger trio
- **În procesare** (info) — info trio with subtle pulse animation
- **Aprobat** (lime brand) — bg `accent.subtle`, text `text.brand` (lime.600), border `lime.300`
- **Anulat** (neutral) — bg `bg.tertiary`, text `text.tertiary`

### 9. Tag / Chip

Distinct from Badge: removable, with optional icon, larger (28-32px). Used for filters, categories, persons in document detail.

**Variants:** default (gray) · brand (lime accent.subtle bg) · removable (with X button right) · with-icon (leading icon 14px).

Padding `spacing.1 spacing.3`. Typography `label.default`. Hover bg upgrade one tier.

### 10. Avatar

Image, initials, or icon. Sizes: xs (20px), sm (28px), md (36px, default), lg (48px), xl (64px).

Border: `2px solid {bg.primary}` when stacked (avatar group). With status dot bottom-right: 8-12px dot in success/warning/danger with `2px solid {bg.primary}` border.

Initials fallback: bg deterministically generated from name hash (limited to lime.100, ink.100, info.100, warning.100 — soft tints), text in matching darker tier.

### 11. Card

Container component, foundation for everything else.

**Variants:**
- **default** — bg `bg.primary`, border `1px solid {border.subtle}`, radius `radius.lg`, padding `spacing.6` (24px), shadow `shadow.sm`
- **elevated** — same but shadow `shadow.md`, used for floating widgets
- **interactive** — adds hover state: shadow upgrades to `shadow.md`, translateY -2px, 200ms ease-out
- **accent-hero** — bg `accent.primary` (lime.400), text `text.onAccent` (ink.700), radius `radius.xl` (20px larger), padding `spacing.7` (28px). MAX 1 PER SCREEN. Contains the signature "Emergent Grid" pattern background at low opacity.

### 12. Toast / Notification

Container 320-480px wide, positioned top-right by default. Stack vertically with 8px gap.

`container → [icon (leading, 20px)] → [content: title + optional description] → [action button?] → [close button]`

**Variants by feedback type:**
- Success: bg `feedback.success.bg`, border-left `4px solid {feedback.success.border}`, icon check in `feedback.success.fg`
- Warning: warning trio
- Error: danger trio
- Info: info trio

Auto-dismiss after 5 seconds (8s with action button). Pauseable on hover.

### 13. Modal / Dialog

`backdrop → container → header (title + close X) → body → footer (actions)`

**Sizes:** sm (400px) · md (560px, default) · lg (720px) · xl (960px).

Container: bg `bg.elevated`, radius `radius.2xl` (24px — larger than cards), shadow `shadow.lg`, padding header/footer 24px, padding body 24px.

Backdrop: rgba(13, 47, 40, 0.5) — ink-green tinted, not gray. Click backdrop to dismiss (configurable).

Entry animation: backdrop fade 200ms + container scale from 0.97 to 1 with fade 250ms ease-out.

### 14. Tooltip

Max 240px wide, `body.tiny` (11px) on dark bg `ink.700`, text `bg.primary` (white), radius `radius.sm`, padding 8px 12px, shadow `shadow.md`.

Position: top (default), right, bottom, left. With arrow pointing to trigger (8×4px triangle).

Delay show 500ms, hide 100ms.

### 15. Empty State

For "Niciun document încă", "Nicio firmă adăugată", etc.

`container → illustration (160-240px) → heading (heading.h3) → description (body.default, max 60ch) → [primary action?] → [secondary action?]`

Illustrations: simple line-art style, ink.300 strokes (1.5-2px), single lime.400 accent dot or line per illustration. Never colored fills. Never people characters. Recognizable accounting objects (folder, document, receipt, calendar).

Centered, vertical stack with 24px gaps.

### 16. Loading States

**Spinner:** 16/20/24px circle, ink.300 background ring + lime.500 active arc rotating 1.2s linear. Used inline (in buttons) and as page-level.

**Skeleton:** bg `bg.tertiary`, animated gradient shimmer (lighter band moving left to right, 1.5s loop). Used for content placeholders matching final layout dimensions.

**Progress bar:** 4px tall, bg `bg.tertiary`, fill `accent.primary`. Determinate (with %) or indeterminate (animated stripe pattern).

### 17. Table

Critical component for NotMessy — main interface for document review.

**Anatomy:** `header (sticky) → body (rows with optional selection checkbox) → footer (pagination + bulk actions when selection > 0)`

**Density:** comfortable (48px row) default · compact (36px row) toggle.

**Header:** bg `bg.secondary`, border-bottom `1px solid {border.default}`, sticky top. Column titles in `label.default` (13px medium). Sortable columns have arrow icon + hover bg `bg.tertiary` + click cycles asc/desc/none.

**Row:** bg `bg.primary`, border-bottom `1px solid {border.subtle}`. Hover: bg `bg.secondary`. Selected: bg `accent.subtle`, border-left `3px solid {accent.primary}`. Striped rows OPTIONAL (off by default — modern tables prefer clean).

**Numeric columns:** typography `metric.technical` (JetBrains Mono), right-aligned, decimal-aligned via `tabular-nums` font feature. Critical for accounting — 184.50 and 184,520.50 must visually align at the dot.

**Empty state:** Integrated row spanning all columns, centered content from Empty State component (heading + description + CTA).

**Loading state:** 8 skeleton rows matching column widths.

**Bulk select:** Header checkbox toggles all visible. Selected count chip appears in footer with bulk actions ("Exportă 12 selectate", "Șterge 12").

### 18. KPI Tile / Metric Card

The hero of dashboards. Big number as focal point.

**Anatomy:** `container → [eyebrow label (label.small uppercase)] → metric (metric.hero/large/default in SANS — never mono for the big number) → [trend indicator (mono small + arrow + color)] → [sparkline?]`

Typography hierarchy:
- Eyebrow: `label.small` (11px medium uppercase 0.02em letterspacing) in `text.tertiary`
- Big number: `metric.large` (40px Urbanist 600) in `text.primary` — SANS because it's the focal point, not a "technical" number to align
- Trend: `metric.technical` (14px mono) — "↑ 8% vs martie" — mono because it's a comparison technical number. Color: positive `chart.positive` (success), negative `chart.negative` (danger)
- Optional sparkline: 60×24px SVG, single line in `chart.series.1` for positive or `chart.negative` for negative

**Sizes:** default (160-200px width) · compact (120-160px) · wide (240px+, with sparkline).

Padding `spacing.5` (20px). Background `bg.primary`, border `1px solid {border.subtle}`, radius `radius.lg`.

### 19. Pagination

`previous arrow → [page numbers (max 7 visible with ellipses)] → next arrow → optional "Pagina X din Y"`

Page numbers: 32×32px square buttons, radius `radius.sm`, typography `label.default`. Current page: bg `accent.primary`, text `text.onAccent`. Hover bg `bg.tertiary`.

Compact variant: just prev/next + "Pagina X din Y" text.

### 20. Sidebar Navigation

Width 240px expanded, 64px collapsed. Bg `bg.secondary`. Right border `1px solid {border.subtle}`.

`logo area (64px height) → nav sections → bottom area (user avatar + settings)`

**Nav item:**
- 40px height, padding-x 16px, gap icon-label 12px
- Icon 20px in `text.secondary`, label `label.large` in `text.primary`
- Hover: bg `bg.tertiary`
- Active: bg `accent.subtle`, text `text.brand` (lime.600), icon `text.brand`, left border `3px solid {accent.primary}`
- With counter badge: small Badge with number, right-aligned

Sections separated by `spacing.4` gap + section label in `label.small` uppercase `text.tertiary`.

### 21. Tabs

**Variants:**
- **Line tabs** (default for content sections): underline `2px solid {accent.primary}` below active tab, text `text.brand`. Inactive: text `text.secondary`. Hover: text `text.primary`. Padding 12px 16px.
- **Segmented tabs** (for view switchers like list/grid): container bg `bg.tertiary`, radius `radius.md`, padding `spacing.1`. Active tab: bg `bg.primary`, shadow `shadow.xs`, text `text.primary`. Inactive: text `text.secondary`.

### 22. Breadcrumb

`item (link or current) → separator → item → separator → current`

Items: `body.small` in `text.secondary`, current in `text.primary`. Separator: `/` or chevron icon in `text.tertiary`. Spacing between: `spacing.2` (8px).

Truncation: if > 4 items, collapse middle as "..." with hover popover showing hidden items.

---

## Composed Patterns

Compositions of components into recurring product patterns.

### Document Card

The atomic unit of NotMessy — accountant sees hundreds per day. Three variants.

**Row variant** (in tables): height 48px (comfortable) or 36px (compact). Columns: select checkbox (48px) · thumbnail 32×40px (56px col) · furnizor name + IDNO mono small (flex) · categorie tag (140px) · sumă mono right (120px) · TVA mono right (100px) · data mono (96px) · trimis-de avatar+nume (160px) · status badge (120px) · actions icon-buttons (96px).

Confidence indicator: 4×4px dot top-right of thumbnail, color from chart.positive/warning/negative based on % — never takes its own column.

**Tile variant** (in grids): 280×auto card, radius `radius.lg`, shadow `shadow.sm`. Thumbnail 248×160px top. Body: furnizor (label.large) + IDNO mono + categorie tag. Footer: sumă metric.default mono right + status badge left. Hover: shadow.md, translateY -2px.

**Compact-row variant** (in activity feeds): 32px height, single row with avatar (sm) + furnizor + sumă mono right + timestamp mono tiny.

### Company Card

Tile in the main "Panou companii" dashboard. 320×280px, radius `radius.lg`, padding 24px.

Top: company name (heading.h4) + IDNO mono small below. Middle: KPI tile pattern — eyebrow "Cheltuieli aprilie 2026" + metric.large mono SANS "30,450 MDL" + trend "↑ 8% vs martie" mono.

Bottom row: small metric pairs — "47 documente · 3 fondatori". If documents pending verification: warning badge "3 de verificat" with onClick → company detail.

Card has hover state (interactive variant): shadow.md + translateY -2px + cursor pointer.

### Activity Row

In live feed "Activitate Telegram" sidebar widget. 56px height per row. Layout: avatar sm or supplier logo (28px) + two-line text [supplier name + timestamp mono small in text.tertiary on row 2] + amount mono right-aligned at row 1.

Hover: bg `bg.secondary` + cursor pointer (opens document detail).

### Tax Calendar Tile

For "Calendar fiscal" view. Each tile represents a tax due date. 240×140px, radius `radius.lg`.

Header: date mono large "25.04" (metric.default) + month/year mono "Aprilie 2026" small. Body: tax type + amount mono. Footer: status badge (Paid/Pending/Overdue) + chevron icon → opens detail.

Color coding by status: subtle left border 3px in success/warning/danger.

### AI Assistant Panel

Chat-like UI for natural language queries about company data. Layout: messages stack vertical, user messages right-aligned bg `bg.tertiary`, assistant messages left-aligned bg `accent.subtle` (lime.50). Suggested prompts as chips above input. Input field at bottom with leading icon (sparkle in `text.brand`) + send button right.

Critical: assistant responses MUST cite sources — small expandable section "Calculat din: 47 documente · perioada 01-30 aprilie · filtrul «Materii prime»" so contabilul poate verify.

### Confidence Indicator

Micro-pattern showing AI extraction confidence. Three visual forms:

- **Dot:** 8×8px circle, color from feedback (success >90%, warning 70-90%, danger <70%). Tooltip on hover shows percentage.
- **Bar:** 40×4px horizontal bar, fill % from confidence value, color same logic.
- **Percentage badge:** explicit "98% sigur" pattern as small Badge with matching color.

Default is Dot (least visual noise). Percentage explicit only when accountant clicks document for review.

### Drop Zone

For "Trage bonuri aici sau click să selectezi" — alternative upload to Telegram. 320×200px container, border `2px dashed {border.default}`, radius `radius.lg`, padding 32px, bg `bg.secondary`.

Center: icon (upload cloud or document) 48px in `text.tertiary` + heading "Trage bonurile aici" + body.small "sau click să selectezi din computer" + body.tiny in text.tertiary "PNG, JPG, PDF · max 10MB / fișier".

Drag-over state: border `2px solid {accent.primary}`, bg `accent.subtle`. Smooth 150ms transition.

### Confirmation Flow

For destructive actions. Modal sm/md with: header "Ștergi acest document?" (heading.h3) + body explaining consequence ("Documentul #1247 va fi șters permanent. Această acțiune nu poate fi anulată.") + footer with Secondary "Anulează" + Danger "Șterge documentul".

Never show this modal without specific context (document name/ID in body). Generic "Are you sure?" is forbidden.

### Onboarding Step

For wizard 4-step. Container: max-width 720px centered. Header: progress indicator (4 dots or numbered steps with current highlighted in accent.primary) + step title (heading.h2) + step description (body.default, max 60ch). Body: step content (form, instructions, etc.). Footer: Secondary "Înapoi" (left) + Primary "Continuă" (right, disabled until step valid).

### Filter Bar

For "Toate documentele" view. Horizontal bar at top of table. From left: search input (with leading magnifier icon, placeholder "Caută furnizor, IDNO, sumă") + filter chips (perioadă · firmă · categorie · persoană · status) + spacer + sort dropdown + view toggle (list/grid segmented tabs) + export button (secondary with icon).

Active filters shown as removable Tag chips below the bar. "Șterge toate filtrele" link if > 0 active.

---

## Screen Inventory (Priorities)

32 screens total: 12 Bot Telegram + 14 Web App + 4 Marketing + 2 Email.

**P0 (MVP, săpt 1-4):** 18 screens — 9 Bot + 7 Web App + 2 Email
**P1 (launch, săpt 5-8):** 10 screens — 2 Bot + 5 Web App + 3 Marketing
**P2 (post-launch):** 4 screens — 1 Bot + 2 Web App + 1 Marketing

### Web App — P0 must-have

- **APP-13** Login (email + magic link)
- **APP-14** Onboarding step 1 — date contabil (nume, telefon, IDNO contabil dacă PFA)
- **APP-15** Onboarding step 2 — adaugă prima firmă (nume, IDNO, TVA plătitor da/nu)
- **APP-16** Onboarding step 3 — adaugă bot la grup Telegram (step-by-step instrucțiuni)
- **APP-17** Onboarding step 4 — test cu bon de exemplu + tutorial primul success
- **APP-18** Dashboard global — panou companii (cel mai important ecran)
- **APP-19** Company detail dashboard (per firmă)
- **APP-20** Toate documentele (listă filtrabilă cross-firme)
- **APP-21** Document detail (review individual + edit)

### Web App — P1 launch must-have

- **APP-22** Calendar fiscal (taxe scadente)
- **APP-23** Rapoarte (export 1C, Excel, PDF declarații)
- **APP-24** AI Assistant chat
- **APP-25** Setări (profil, plan, billing)
- **APP-26** Setări companie (IDNO, persoane autorizate, categorii custom)

### Bot Telegram UX — P0 (9 conversation states)

- **BOT-01** /start initial (primul mesaj la adăugare în grup)
- **BOT-02** /help command
- **BOT-03** Confirmare primire mesaj (auto)
- **BOT-04** Confirmare document procesat success (auto)
- **BOT-05** Document procesat cu confidence scăzut (needs verification)
- **BOT-06** Document neidentificat (text fără poză)
- **BOT-07** /astazi (sumar zi)
- **BOT-08** /raport (link spre dashboard)
- **BOT-10** Error message (bot offline / cădere AI)

### Bot — P1

- **BOT-09** /companie (schimbă firma asociată grupului)
- **BOT-11** Notificare proactivă taxe scadente

### Bot — P2

- **BOT-12** /setup contabil nou onboarding

### Marketing — P1

- **MKT-27** Landing principal (hero + features + how it works + pricing teaser + social proof + CTA)
- **MKT-28** Pricing page (3 planuri detaliat)
- **MKT-29** About / Despre (poveste + echipă)

### Marketing — P2

- **MKT-30** Blog / Resurse (SEO long-term)

### Email — P0

- **EML-31** Welcome email (după signup)
- **EML-32** Weekly digest (sumar săptămânal)

---

## Asset Guidance

### Iconography

Use **Lucide** or **Phosphor (light/thin weight)**. Stroke 1.5-2px. 16/20/24px standard sizes. Always inside circular container for nav and feature highlights: container 32px circle bg `bg.tertiary` with 16px icon in `text.secondary`.

Custom icons needed: receipt/bon (vs generic file), IDNO badge, TVA stamp, declaration document.

### Illustrations (for Empty States and Onboarding)

Line-art only, ink.300 strokes 1.5px, single lime.400 accent dot/line per illustration. Never filled colors. Never people. Subjects: documents, folders, calendars, magnifying glass, paper airplane (for sending), receipt rolls.

Style reference: Untitled UI illustrations style, but simpler. Notion empty states style, but with lime accent.

### Imagery (Marketing)

Photography of accountants at work — but composed, professional, with negative space. Avoid stock photo cliché (smiling people pointing at screens). Detail shots of receipts, hands writing in ledgers, calculator close-ups. All photography color-graded toward warm-neutral with subtle green undertone.

---

## DOs and DON'Ts (Final Checklist)

**DO:**
- Use lime.400 sparingly — max 1-2 elements per screen
- Use JetBrains Mono for IDNO, document IDs, amounts in table columns
- Use ink.600 (not neutral.900) for text.primary — preserves brand undertone
- Pair lime backgrounds with ink.700 text — never white text on lime
- Use semantic tokens in components, never core tokens directly
- Show explicit confidence scores when AI is uncertain
- Use real Moldovan company names in examples (SRL Linella, not Lorem Ipsum)
- Reference 1C/Edelweiss in copy where relevant — show local fluency

**DON'T:**
- Never use lime as a dominant background color (Fynix does this — we don't)
- Never use white text on lime backgrounds (contrast fail)
- Never use emojis in system messages
- Never use "AI magic" / "smart" / "intelligent" in copy
- Never use exclamation marks except at onboarding success (max 1)
- Never use generic illustrations of smiling people
- Never use sizes/spacing outside the defined scale
- Never combine fontSize with arbitrary lineHeight — use semantic typography aliases
- Never put confidence score < 100% without showing the actual value (transparency rule)

---

*This document is the canonical source for NotMessy's design system. Updates require versioning (currently v0.1). Audit prevăzut la lansare publică și la 6 luni post-launch.*
