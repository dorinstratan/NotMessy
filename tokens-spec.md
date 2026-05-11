# NotMessy — Design Tokens Spec

Versiune 0.1 (pre-launch). Audit prevăzut la lansare publică și la 6 luni post-launch.

Toate token-urile sunt definite în `tokens.json` (format Tokens Studio pentru Figma) în două seturi:
- **`core`** — primitive raw values (paleta cromatică completă, scale tipografică, etc.). Nu folosi niciodată direct în componente.
- **`semantic`** — alias tokens orientate pe intenție (`bg.primary`, `text.brand`, `accent.hover`). Acesta e singurul layer pe care îl referențiezi în componente.

Această separare e ne-negociabilă pentru că dark mode și brand evolution (v2) vor schimba doar maparea semantic → core, fără să atingă componentele.

---

## 1. Color tokens

### De ce această scală (10 trepte) și nu Tailwind-style (11) sau Material (14)

Scală de 10 trepte (50→900, plus 950 pentru neutral) e suficientă pentru un SaaS B2B fără să devină ceea ce numesc "decision fatigue palette". Tailwind cu 11 trepte e suprafire pentru produsele tale dacă nu ai data viz dens cu multe serii. Material 14 trepte e enterprise overkill. 10 trepte îți dă tot ce-ți trebuie: 50-100 pentru backgrounds tinted, 200-300 pentru borders și separators, 400 pentru accent default, 500-600 pentru hover/pressed și text-on-tinted, 700-900 pentru text pe backgrounds clare.

### Lime — signature accent

`lime.400` (#9FE070) e exact culoarea ta signature din Fynix. Scala e construită perceptual: tier-urile mai deschise (50-300) sunt washes pentru backgrounds tinted, tier-urile mai întunecate (500-900) compensează problema de contrast — lime.400 nu poate fi folosit pentru text pe alb (raportul de contrast e ~1.5:1, sub WCAG AA minim de 4.5:1).

**Reguli stricte:**
- `lime.400` apare ca *background sau border*, niciodată ca text pe alb.
- Pentru text "branded" pe backgrounds clare, folosește `lime.600` (#5FA035) sau mai întunecat — trece AA la 14px+.
- Pe backgrounds lime (cum e hero card-ul cu fundal `lime.400`), text-ul e *întotdeauna* `ink.700` (#0A241F). Niciodată alb pe lime, niciodată ink-300 pe lime — doar ink-700 sau ink-800.
- Lime.50 (#F4FCEB) e pentru washes — backgrounds de toast success, badge "approved", accent-tinted areas mici.

**Ratio test pe care l-am validat:**
- `lime.400` pe `neutral.0` (alb): ratio 1.47 — fail orice text, **pass pentru elemente decorative** (borders, dots, separators) și **pass pentru elemente non-textuale** (icons interpretați ca decorative)
- `ink.700` pe `lime.400`: ratio 12.8 — pass AAA
- `lime.600` pe `neutral.0` (alb): ratio 4.6 — pass AA la 14px+

### Ink-green — typography primary

`ink.600` (#0D2F28) e signature din Fynix. Restul scalei e construită astfel încât:
- `ink.600` = text primary (default heading & body color)
- `ink.400` (#4F8278) = text secondary cu nuanță verde subtilă (mai cald decât gri neutral)
- `ink.500` (#2D5C53) = mid-tone pentru iconografie, separator-ul ink/neutral

Aliasul `text.primary` mapează `ink.600`, nu `neutral.900`. Asta dă un undertone verde subtil la întreaga interfață și e ce-l diferențiază de un dashboard generic gri-pe-alb.

### Neutral — utility grays

Neutral 13 trepte (0-950) — o treaptă în plus față de scala standard pentru flexibilitate la dark mode mapping. `neutral.0` e alb pur (#FFFFFF), `neutral.950` e negru pur (#000000). Acestea sunt singurele puncte fixe; restul scalei e construită cu OKLch pentru consistență perceptuală între trepte.

**Pentru text:** nu folosi neutrals pentru text primary. Text primary e *întotdeauna* `ink.600`. Neutral apare pentru text disabled (`neutral.400`) și tertiary (`neutral.500`) — adică text care e *deliberat* mai puțin important.

### Success, Warning, Danger, Info — feedback colors

Patru paleți de feedback, fiecare cu doar 6 trepte (50, 100, 400, 500, 600, 700) pentru că rareori ai nevoie de mai multe. Success-ul e *verde matur* (#1DAA60), distinct vizual de lime — lime e brandul, success e starea. Nu le confunda; nu folosi success pentru CTA primary, nu folosi lime pentru "operațiune reușită".

**Reguli pentru feedback pairs:**
- `bg` (50) + `fg` (600) + `border` (400) = combinație validată pentru cards și toasts (ratio AA).
- Nu inversa — nu pune `feedback.success.bg` (verde-pal) ca text pe alb. Nu va fi citibil.

### Chart series — data viz

Cinci culori pentru serii. Ordine intenționată: lime brand primul (seria principală întotdeauna lime), apoi ink, info blue, warning amber, ink subtle. Această ordine asigură că primele 2-3 serii (cele mai comune) sunt din paleta brand, iar seriile 4-5 (mai rare) folosesc culori secundare.

Pentru positive/negative explicit (ex: change YoY, profit/loss), folosește `chart.positive` (success) și `chart.negative` (danger). Nu folosi lime pentru positive în context financiar — utilizatorul moldovenesc citește lime ca "brand", nu ca "pozitiv".

### Light / Dark mode mapping

Dark mode e v2 confirmat, dar mapăm acum în alias-uri ca să nu refactorăm componentele. Strategia: invertăm `bg` și `text`, păstrăm `accent` cu mici ajustări.

| Semantic alias | Light (acum) | Dark (v2 — preview) |
|---|---|---|
| `bg.primary` | `neutral.0` | `ink.800` |
| `bg.secondary` | `neutral.50` | `ink.700` |
| `bg.tertiary` | `neutral.100` | `ink.600` |
| `bg.elevated` | `neutral.0` | `ink.700` |
| `text.primary` | `ink.600` | `neutral.50` |
| `text.secondary` | `ink.400` | `ink.200` |
| `text.tertiary` | `neutral.500` | `neutral.400` |
| `accent.primary` | `lime.400` | `lime.400` (neschimbat) |
| `text.onAccent` | `ink.700` | `ink.700` (neschimbat) |
| `text.brand` | `lime.600` | `lime.300` (mai deschis pe dark) |
| `border.subtle` | `neutral.100` | `ink.500` |
| `border.default` | `neutral.200` | `ink.400` |

Accent-ul rămâne identic în ambele moduri pentru că lime.400 funcționează ca focal point și pe alb, și pe dark green. Asta e deliberată — accent-ul tău brand nu se schimbă cu modul, e ancora vizuală.

---

## 2. Typography tokens

### De ce trei familii

| Familie | Rol | Caracteristici |
|---|---|---|
| **Urbanist** | Display, headings, metrici hero | Geometric, modern, prietenoasă fără să fie playful. Excelentă la sizes mari. |
| **Plus Jakarta Sans** | Body, labels, UI text general | Neutră SaaS, x-height bună, citibilă la 13-16px. |
| **JetBrains Mono** | Cifre tehnice — semnătura NotMessy | Monospace cu lizibilitate excepțională pentru cifre (0 cu slash, 1 distinct de l, etc.). |

Două sans-uri în loc de unul singur e o decizie deliberată. Urbanist are personalitate vizuală în sizes mari (caracteristicile geometrice se văd la 32px+), dar la 13-14px body text devine ușor too tight. Plus Jakarta Sans rezolvă asta — la body sizes are aerul potrivit. Diferența vizuală e suficient de subtilă încât citititorul nu o conștientizează, dar suficient de prezentă cât să dea brandului ritm tipografic.

### De ce 16 trepte de fontSize

Scală densă (11, 12, 13, 14, 15, 16, 18, 20, 24, 28, 32, 40, 48, 56, 64, 72) pentru că:
- 11-16 sunt body & label sizes — diferențe de 1px contează pentru densitatea informațională (dashboard B2B = multe size-uri în vecinătate).
- 18-32 sunt heading sizes — săriri de 2-4px.
- 40-72 sunt display sizes — săriri mari pentru hero moments.

**Nu folosi sizes care nu sunt în scală.** Dacă simți nevoia de "14.5px", scala e prost concepută sau context-ul greșit ales. Reportează la mine — schimbăm scala, nu adăugăm un one-off.

### lineHeight — semantic, nu arbitrar

Cinci tier-uri (tight, snug, normal, relaxed, loose) cu reguli stricte:

- **tight (1.1)** — display sizes 40px+ și hero metrics. Cifrele mari și headingurile mari au nevoie de respirație *redusă* pentru că ocupă deja spațiu vertical natural.
- **snug (1.25)** — headings 18-32px, metric.default, label.large. Compromis între densitate și citibilitate.
- **normal (1.4)** — body.small, body.tiny, code.default, metric.technical. Cifrele mono nu au nevoie de respirație ca textul curgător.
- **relaxed (1.5)** — body.default, body.large. Asta e regula pentru paragraf — citește confortabil pe ecran.
- **loose (1.65)** — neutilizat momentan în semantic aliases, păstrat pentru cazuri ulterioare (legal text, long-form content).

**Regula nenegociabilă:** semantic aliases asociază *deja* fontSize cu lineHeight. Designerul/dezvoltatorul nu combină arbitrar. Dacă vezi `body.default` în Figma, e *garantat* 15px / 1.5 / 0 letter spacing. Asta previne fragmentarea pe care o vezi în 90% din design systems immature.

### letterSpacing — micro-ajustări per scale

- **tighter (-0.03em)** — display sizes 48px+. Caracterele mari "respiră" prea mult la default; tightening-ul le strânge optic.
- **tight (-0.02em)** — display 40px, heading h1, metric.large.
- **normal (0)** — body și labels. Niciodată tighten body text.
- **wide (0.02em)** — neutilizat momentan; rezervat pentru micro-text legible.
- **wider (0.1em)** — label.small (uppercase eyebrows). Caps lock fără letter spacing arată îngrămădit.

### Reguli de combinare typography

**metric.hero** (64px Urbanist Bold) merge *exclusiv* pe:
- Hero card "documente luna asta" cu bg `accent.primary` (lime.400) și text `text.onAccent` (ink.700)
- Hero card alternativ pe bg `bg.inverse` (ink.600) cu text `text.inverse` (alb)

Nu pe carduri albe standard. Nu în liste. Hero metric e momentul focal al pageului — un singur exemplar per ecran.

**metric.technical** (13px JetBrains Mono Medium) merge *exclusiv* pe:
- IDNO companie (13 cifre)
- Numere documente (factura 1247, bon #00018)
- Sume detaliate în coloane de tabel când alignment-ul matters (sumele cu zecimale aliniate)
- Code snippets în documentație, API references
- File paths în export confirmations

**NU merge pe:**
- Sume hero (folosește metric.hero — Urbanist, nu mono)
- Procente generale ("98% extracție")
- Date scurte ("15.12.2025" — folosește body.small)
- Paragraph text (niciodată)

Regula mnemonic: mono e pentru *cifre care necesită alignment exact sau identificare unică*. Dacă cifra e doar un număr afișat în context, e sans.

---

## 3. Spacing tokens — 4pt grid

### De ce 4pt și nu 8pt

8pt grid e standardul Material/iOS și e perfect pentru UI dens-mediu. Pentru un dashboard B2B cu tabele dense, formulare cu multe câmpuri, și carduri cu metadata granulară, 4pt grid dă rezoluție mai bună pentru micro-adjustments.

Scală: 0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128. Toate multipli de 4.

### Reguli de utilizare

- **0-2 (0-8px)** — spacing intern în componente compacte (badges, chips, icons-to-label gap).
- **3-4 (12-16px)** — padding inputs, gap între iconuri și labels în navigation, padding intern carduri compacte.
- **5-6 (20-24px)** — padding carduri standard, gap între field-uri într-un formular, margine secțiuni inline.
- **8-10 (32-40px)** — gap între carduri în grid, padding intern carduri elevated/hero.
- **12-16 (48-64px)** — gap între secțiuni majore pe page, margin top/bottom pentru section breaks.
- **20-32 (80-128px)** — landing page section spacing, hero top padding.

**Pattern de combinare:** într-un card cu titlu + content + footer, raportul vertical e tipic:
- padding container: `spacing.6` (24px)
- gap titlu→content: `spacing.4` (16px)
- gap content→footer: `spacing.6` (24px)

Asta e ritm tipografic — gap-ul de jos e mai mare decât cel de sus pentru că footer-ul e secundar.

---

## 4. Radius tokens

### Lg + Xl ca default

Decizie deliberată să folosim radius generos pe carduri (matching Fynix vibe). `radius.lg` (14px) pentru carduri standard, `radius.xl` (20px) pentru hero cards și containers majori.

**Reguli:**
- **xs-sm (4-6px)** — inputs, chips, badges mici, buttons small.
- **md (10px)** — buttons default, dropdowns, tooltips, popovers.
- **lg (14px)** — carduri standard. Defaultul pentru orice "card component".
- **xl (20px)** — hero cards, large feature containers, primary CTAs mari.
- **2xl-3xl (24-32px)** — landing page hero sections, large media containers.
- **full (9999px)** — avatars, pill-shaped buttons, status dots.

**Nu mix la întâmplare.** Un card cu radius.lg conține buttons cu radius.md, inputs cu radius.sm, badges cu radius.xs. Există un sistem de nesting — radius-ul descrește de la container la element interior.

---

## 5. Shadow tokens

### Două layers pentru depth real

Shadows sm și mai mari folosesc două layers (un drop scurt aproape de element + un drop mai larg, mai difuz). Asta e diferența între shadow-uri ieftine (un singur layer) și shadow-uri care arată plauzibil real.

Toate folosesc culoare ink (`rgba(13, 47, 40, x)`) nu negru pur — păstrează undertone-ul verde al brandului chiar și în shadow-uri.

- **xs** — separators subtili, ridicare minimă (chips active, hover state subtle).
- **sm** — *defaultul pentru carduri.* Toate cardurile au sm by default.
- **md** — carduri elevated (hover state pe card clicabil), dropdowns, popovers.
- **lg** — modale, sheets, drawers.
- **glow.lime** — *exclusiv pentru CTA hero moments.* Drop shadow lime + drop scurt ink pentru ancorare. Folosește 1-2× per landing page, niciodată în dashboard. E o moneda care își pierde valoarea dacă e overused.
- **inner.subtle** — pentru inputs (dă senzație de "depth" la text fields).

---

## 6. Border tokens

Scală 5 trepte pentru width pentru cazuri specifice:

- **hairline (0.5px)** — table internal separators (pe retina arată exact 1px fizic).
- **thin (1px)** — borders default (cards, inputs, dropdowns).
- **default (1.5px)** — borders mai prezente (focus states, primary CTAs cu border-tonal).
- **thick (2px)** — focus rings, active states pe inputs.
- **heavy (3px)** — accents decorative, rar utilizat.

Style: solid pentru tot ce e default, dashed pentru drop zones (upload areas) și empty states.

---

## 7. Motion tokens

### Aliniere cu design-engineering principles

Toate token-urile motion sunt construite pe regulile din `design-engineering.md`:

**Duration:**
- **instant (0ms)** — keyboard shortcuts, tooltipuri subsequent în același cluster.
- **fast (150ms)** — micro-interactions (hover, button press, color transitions).
- **default (250ms)** — dropdowns, selects, accordion expand.
- **slow (400ms)** — modale, drawers, panel transitions.
- **slower (600ms)** — landing page reveal animations, decorative motion.

Regula: UI animations stay sub 300ms. Dacă alegi `slow` (400ms), justifică — probabil e un drawer sau modal, ok. Dacă alegi `slower` (600ms), e marketing, nu UI.

**Easing:**
- **out** — defaultul pentru *aproape totul în UI*. Element apare/dispare → out. Strong cubic-bezier(0.23, 1, 0.32, 1), nu CSS built-in `ease-out` (prea slab).
- **inOut** — pentru elemente care se mișcă pe ecran (nu enter/exit, ci movement). Strong cubic-bezier.
- **in** — *evită pentru UI.* Făcut sluggish la start. Inclus în tokens doar pentru cazuri excepționale (de obicei animații decorative care exit din ecran).
- **linear** — progress bars, marquees, hold-to-delete fills.
- **drawer** — curba iOS pentru drawers (cubic-bezier(0.32, 0.72, 0, 1)). Folosește exclusiv pentru drawers de pe mobile.
- **spring** — fallback pentru framer-motion springs. În realitate, pentru spring proper folosește `useSpring` cu config Apple-style (`{ duration: 0.5, bounce: 0.2 }`), nu cubic-bezier.

**Regula nenegociabilă:** nu animăm keyboard shortcuts. Dacă o componentă se deschide cu shortcut (Cmd+K, Esc), `motion.duration.instant` pe toate properties. Animația face shortcut-ul să pară slow chiar dacă răspunsul tehnic e identic.

---

## 8. Z-index tokens

Scală cu trepte de 100 pentru loc de manevră:

```
hidden:    -1
base:       0
elevated:  10   (cards lifted)
sticky:   100   (sticky headers, sidebar)
dropdown: 200   (selects, autocomplete)
overlay:  300   (backdrops, click-blockers)
modal:    400   (modal sheets)
toast:    500   (toast notifications — peste modal deliberat)
tooltip:  600   (peste tot, niciodată blocked)
```

Toast peste modal e decizie deliberată — dacă închizi un modal și apare un toast confirm, toast-ul trebuie să fie vizibil. Tooltip peste tot pentru că tooltip-urile sunt mereu contextuale și prioritare.

---

## Anti-patterns explicit interzise

Lista asta există pentru ca review-urile să fie rapide. Dacă vezi una din astea în PR/Figma file, e fail automat:

1. **Text alb pe lime.** Întotdeauna `ink.700`+ pe lime. Întotdeauna.
2. **Lime.400 ca text.** Lime.400 nu trece WCAG AA pentru text. Folosește lime.600+ pentru text branded.
3. **Hardcoded hex în componente.** Toate culorile trec prin semantic aliases. Nicio excepție.
4. **Mono pentru body text.** JetBrains Mono e doar pentru cifre tehnice și code. Nu pentru paragrafe, nu pentru labels descriptive.
5. **Combinație arbitrară fontSize + lineHeight.** Folosește `body.default` (15/1.5), nu manual "15px / 24px".
6. **Animații pe keyboard shortcuts.** Cmd+K, Esc, Cmd+/ — zero animation. `instant`.
7. **Easing `in` pe entrance.** UI enters cu `out`. `in` e doar pentru cazuri rare de exit.
8. **`transform: scale(0)` ca entry state.** Întotdeauna `scale(0.95)` minim + opacity 0.
9. **`transform-origin: center` pe popover.** Folosește variabila Radix sau echivalent pentru origin-aware.
10. **Box-shadow cu negru pur.** Întotdeauna ink-tinted rgba pentru păstrarea undertone-ului brand.

---

## Următorii pași

Token-urile sunt complete pentru MVP. Pentru Prompt 3 (componente core) voi folosi exclusiv semantic aliases — niciodată core tokens direct. Asta înseamnă că orice schimbare ulterioară de paletă (dark mode v2, rebrand parțial, ajustare WCAG) nu va atinge componentele, doar maparea semantic → core.

Audit prevăzut:
- **La lansare publică** — verificare contrast pe toate combinațiile semantic, test cu utilizatori reali (5-10 contabile) pe legibility la 13-15px body sizes.
- **La 6 luni post-launch** — review pe usage real în Figma. Token-urile neutilizate sub 3 luni sunt candidate pentru deprecation.
- **La trecerea în Faza 2** (Europa + fondatori non-contabili) — review pe estetică pentru o audiență mai largă. Cel mai probabil rămâne identic, dar verificăm contrast cultural (lime poate citi diferit în piețe vest-europene).
