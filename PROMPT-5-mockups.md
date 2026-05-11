# Prompt 5 — Key Screen Mockups (NotMessy)

> Folosește acest prompt în Claude Design (sau în chat-ul Emil dacă faci mockup-uri în text) DUPĂ ce ai încărcat DESIGN.md ca asset.

---

## Instrucțiuni de folosire

**În Claude Design:**
1. Deschide proiect nou în organizația ta cu design system NotMessy publicat
2. Atașează DESIGN.md la chat (dacă nu e deja design system organization-wide)
3. Paste prompt-ul de mai jos
4. Generează ecranele unul câte unul (NU le cere pe toate odată — fiecare merită atenție)
5. Iterează pe fiecare folosind inline comments

**În chat normal (fallback):**
- Paste prompt-ul ca un singur mesaj
- Vei primi descrieri Figma-ready (coordonate, dimensiuni, ierarhie) — recreezi manual în Figma

---

## PROMPT 5

```
Sunt Dorin, fondatorul NotMessy — platformă AI de captură contabilă din Telegram pentru contabili din Republica Moldova. Design system-ul NotMessy e publicat (DESIGN.md atașat / sau setat la nivel de organizație).

═══════════════════════════════════════
CONTEXT RAPID
═══════════════════════════════════════

Brand: lime accent rar (#9FE070) + ink-green typography (#0D2F28) + JetBrains Mono pentru cifre tehnice (IDNO, sume tabel, document IDs). NU folosi lime ca fundal dominant — max 1-2 elemente lime per ecran. Sume mari în KPI tiles = Urbanist SANS, nu mono. Sume în tabele = mono. IDNO = mono. Body text = Plus Jakarta Sans.

Lista canonică de componente folosite (definite în DESIGN.md component library):
Button (primary/secondary/ghost/danger/icon-only) · Input · Select · Checkbox · Radio · Switch · Textarea · DatePicker · Badge · Tag · Avatar · Card (default/elevated/interactive/accent-hero) · Toast · Modal · Tooltip · EmptyState · Spinner · Skeleton · ProgressBar · Table · KPITile · Pagination · Sidebar · Tabs · Breadcrumb

Lista canonică de pattern-uri (definite în DESIGN.md):
DocumentCard (row/tile/compact-row) · CompanyCard · ActivityRow · TaxCalendarTile · AIAssistantPanel · ConfidenceIndicator · DropZone · ConfirmationModal · OnboardingStep · FilterBar

Voice & tone: limba RO, vocabular contabil moldovenesc (firmă, bon, IDNO, TVA, declarație), exemple cu nume reale (SRL Bistro Centru, SA Linella, SRL Mara Construct). Niciodată "AI magic", niciodată emojis în UI.

═══════════════════════════════════════
LIVRABIL
═══════════════════════════════════════

Construiește 6 ecrane KEY ale produsului. Pentru fiecare:

1. **Frame setup** — canvas size + auto-layout direction + bg
2. **Layout skeleton** — zone majore cu coordonate (x, y, w, h)
3. **Region-by-region breakdown** — pentru fiecare zonă: bg, border, radius, shadow (toate ca tokens), conținut element-cu-element, spacing exact, typography exactă (semantic alias), iconuri (nume + size + color)
4. **Component references** — explicit "Folosește Button/primary/md cu label '...' și icon ... în stânga (16px, text.onAccent)"
5. **Conținut realist** — nume firmă moldovenești, sume MDL, date aprilie 2026, IDNO valid (13 cifre), persoane cu nume RO

═══════════════════════════════════════
ECRANUL 1 · APP-18 · DASHBOARD GLOBAL — PANOU COMPANII
═══════════════════════════════════════

Cel mai important ecran al produsului. Maria aterizează aici după login. Vede toate 8 firme client. Pentru fiecare: KPI cheltuieli lună, trend %, număr documente, alertă dacă există documente "de verificat".

**Frame:** Desktop 1440×900, bg neutral.0 (alb).

**Layout:**
- Sidebar: x=0, y=0, w=240, h=900 (component Sidebar din library)
- Topbar: x=240, y=0, w=1200, h=72
- Content: x=240, y=72, w=1200, h=828, padding 32px

**Topbar:**
- Left: Breadcrumb "Panou companii"
- Center: Search input (lățime 480px, leading icon search, placeholder "Caută companie sau document ⌘K")
- Right: notification icon-button (cu dot indicator dacă există), Button primary cu icon Plus "+ Adaugă companie"

**Sidebar workspace:**
- Logo NotMessy sus (lockup orizontal, 40px height) cu padding 20px
- Section "Workspace":
  - Panou companii (active state — lime accent.subtle bg, lime border-left 3px, text.brand)
  - Toate documentele (cu counter badge "47")
  - Rapoarte
  - Calendar taxe
- Section "Companii (8)":
  - Bistro Centru (counter "3")
  - Mara Construct
  - Atelier Foto (counter "1")
  - TransExpres SRL (counter "5")
  - Cafenea Capitala (counter "2")
  - "+ 3 mai multe" (text.tertiary)
- Bottom: user avatar + nume "Maria Ionescu" + subtext "Plan Pro · 8/12 firme" + settings icon

**Content (Panou companii):**
- H1 "Panou companii" + subtext "Aprilie 2026 · 8 firme active" (heading.h1 + body.small)
- Spacing 24px
- KPI summary bar — 4 KPITile pe rând orizontal, gap 16px:
  - "Total cheltuieli aprilie" · 184,250 MDL · ↑ 12% vs martie (positive)
  - "Documente luna asta" · 327 · ↑ 8% vs martie
  - "Taxe datorate" · 28,420 MDL · scadență 25 apr (warning)
  - "De verificat" · 9 documente · accesează →
- Spacing 32px
- Grid de Company Cards 4 coloane × 2 rânduri, gap 20px. Fiecare card 280×260px:
  - Bistro Centru (SRL · IDNO 1018600028193 mono) · 30,450 MDL · ↑ 8% vs martie · 47 docs · ⚠ 3 de verificat
  - Mara Construct (SRL · IDNO 1013600025478 mono) · 47,200 MDL · ↓ 5% vs martie · 89 docs
  - Atelier Foto (PFA · IDNO 1019605012453 mono) · 8,140 MDL · ↑ 22% vs martie · 23 docs · ⚠ 1 de verificat
  - TransExpres SRL (SRL · IDNO 1011603018752 mono) · 62,800 MDL · ↑ 3% vs martie · 78 docs · ⚠ 5 de verificat
  - Cafenea Capitala (SRL) · 18,950 MDL · ↑ 14% · 42 docs · ⚠ 2 de verificat
  - Linella Distribuție · 24,100 MDL · ↓ 2% · 31 docs
  - DigitalCraft Studio · 12,680 MDL · ↑ 18% · 27 docs
  - "+ Adaugă firmă" (Empty state tile cu drop zone subtle — pentru a 9-a firmă)

═══════════════════════════════════════
ECRANUL 2 · APP-19 · COMPANY DETAIL DASHBOARD
═══════════════════════════════════════

Click pe o companie deschide acest ecran. Inspirat din mockup-urile mele anterioare 03.1 și 03.2 (Bistro Centru). 

**Frame:** Desktop 1440×900.

**Layout:**
- Sidebar identic cu ecran 1 (Bistro Centru activ în lista de Companii)
- Topbar identic + breadcrumb "Panou companii / Bistro Centru"
- Content cu padding 32px

**Header zone:**
- H1 "Bistro Centru" + subtext "SRL · IDNO 1018600028193 (mono) · Aprilie 2026"
- Tabs sus: "APR 2026 (active)" · "MAR" · "FEB" · "Q2" · "YTD"
- Right: Button secondary "Export ↓" + Button primary "Vezi toate documentele →"

**KPI row** — 4 KPITile orizontal:
- "Total cheltuieli" · 30,450 MDL (metric.large SANS, focal) · +8% vs Mar
- "Cash flow estimat" · +4,280 MDL · Pozitiv (success badge)
- "Taxe datorate" · 8,240 MDL · Scadență 25 Apr (warning)
- "Documente luna" · 47 · 3 de verificat (warning text link)

**Section 1 — Cheltuieli pe categorie (Card default, lățime 60%):**
- H3 "Cheltuieli pe categorie" + label.small "6 categorii"
- H2 "Aprilie 2026"
- Bar chart orizontal (donut alternative pe toggle), 6 rânduri:
  - Materii prime: bar 80% width, 12,400 MDL (mono right)
  - Utilități: bar 31%, 4,820 MDL
  - Salarii: bar 53%, 8,200 MDL
  - Transport: bar 14%, 2,140 MDL
  - Marketing: bar 12%, 1,800 MDL
  - Altele: bar 7%, 1,090 MDL

**Sidebar dreapta (lățime 40%, două Card-uri verticale):**

**Card "Cine a trimis ce":**
- 3 ActivityRow:
  - Avatar Andrei P. + "24 docs · fondator" + 14,820 MDL (mono right)
  - Avatar Roxana M. + "18 docs · fondator" + 9,240 MDL
  - Avatar Mihai T. + "5 docs · angajat" + 4,390 MDL

**Card "Ultimele documente" (cu indicator Live pulse):**
- 4 ActivityRow compact:
  - Logo Selgros + "Materii prime · Andrei P. · 14:32" + 420 MDL (mono right)
  - Logo Enel + "Utilități · Roxana M. · 12:18" + 840 MDL
  - Logo Dedeman + "? · Mihai T. · 11:04" + 320 MDL + Badge warning "VERIFICĂ"
  - Logo METRO + "Materii prime · Andrei P. · 10:22" + 1,120 MDL
- Footer link: "Vezi toate (47) →"

**Section 2 — Cash flow simplificat (Card default jos, lățime full):**
- H3 "Cash flow simplificat" + Tabs mini "Intrări · Cheltuieli"
- H4 "Ultimele 7 luni"
- Bar chart simplu cu 7 bars: OCT, NOV, DEC, IAN, FEB, MAR, APR (color: chart.series.1)

═══════════════════════════════════════
ECRANUL 3 · APP-21 · DOCUMENT DETAIL
═══════════════════════════════════════

Review individual document. Split layout: stânga 60% poza zoom-abilă, dreapta 40% câmpurile extrase de AI ca formular editabil.

**Frame:** Desktop 1440×900.

**Layout:**
- Sidebar identic
- Topbar: Breadcrumb "Panou companii / Bistro Centru / Documente / #1247"
- Content split 60/40 cu gap 32px, padding 32px

**Left panel (poza document):**
- Background neutral.50 cu padding 24px
- Image viewer 720×640px cu zoom controls (overlay top-right: zoom in/out/fit/reset icon-buttons)
- Imagine bon Selgros vizibilă (placeholder cu detalii: SELGROS CASH & CARRY · 25.04.2026 14:32 · items list)
- Footer toolbar (bottom-left): "Imagine originală" link + "Descarcă ↓" + "Rotește ↻"

**Right panel (formular):**
- Top: ConfidenceIndicator percentage badge "98% sigur" (success) + timestamp mono "Procesat: 14:32:14"
- H3 "Date extrase"
- Form fields (toate Input sau Select, label deasupra, helper-text dedesubt):

| Câmp | Componentă | Valoare | Notă |
|---|---|---|---|
| Furnizor | Input cu icon edit trailing | "SELGROS CASH & CARRY SRL" | helper: "Detectat automat" |
| IDNO furnizor | Input technical (mono) | "1003600133235" | helper: "13 cifre — validat" success |
| Sumă totală | Input cu suffix "MDL" + mono | "420.00" | helper: "Extras din linia: TOTAL 420.00 MDL" |
| TVA | Input cu suffix "MDL" + mono + label.small adițional "20%" | "70.00" | helper: "Cota standard" |
| Data | DatePicker single | "25.04.2026" | mono |
| Categorie | Select cu options predefinite + opțiune custom | "Materii prime" (Tag in option) | |
| Trimis de | readonly Avatar + nume | Andrei P. (fondator) | |
| Plată | Select | "Card bancar Visa" | |
| Tip document | Select | "Bon fiscal" | |

- Spacing 16px
- Action row (sticky bottom):
  - Button danger "Respinge" (left)
  - Button secondary "Editează" + Button primary "Aprobă document" (right)

**Bottom: History (Card default expandable):**
- H4 "Istoric modificări (2)"
- 2 ActivityRow:
  - Avatar Andrei P. + "A trimis documentul · Telegram grup · 25.04 14:32"
  - Avatar AI bot + "Procesat automat · 98% confidence · 14:32:14"

═══════════════════════════════════════
ECRANUL 4 · APP-20 · TOATE DOCUMENTELE
═══════════════════════════════════════

Tabel mare cu toate documentele (cross-firme sau filtrat). Critical pentru testul ergonomic — 47 rânduri trebuie ușor de scanat.

**Frame:** Desktop 1440×900.

**Layout:**
- Sidebar (Toate documentele activ în nav)
- Topbar identic
- Content padding 32px

**Header:**
- H1 "Toate documentele" + body.small "327 documente · aprilie 2026"
- Right: Button secondary "Export ↓" + Button primary "Import manual ↑"

**FilterBar (sticky sub header):**
- Search input flex 1 (max 400px) cu icon search + placeholder "Caută furnizor, IDNO, sumă, persoană"
- DatePicker range chip: "01.04 — 30.04.2026"
- Select chip: "Toate firmele (8)" cu dropdown
- Select chip: "Toate categoriile"
- Select chip: "Toate persoanele"
- Select chip: "Status: Toate"
- Spacer
- Sort dropdown: "Sortează: Cele mai recente ↓"
- Tabs segmented mini: List / Grid (List active)
- Active filters row dedesubt: 2 Tag chips removable ("Aprilie 2026 ×", "Cu verificare necesară ×") + link "Șterge filtre"

**Table (Table component, comfortable density 48px rows):**

Coloane (header row, bg.secondary, sticky):
| Sel ☐ | Furnizor ↕ | Categorie | Sumă (mono) ↕ | TVA (mono) | Data ↕ (mono) | Trimis de | Status | • |
|---|---|---|---|---|---|---|---|---|

20 rânduri exemple — mix de firme și statuses:

1. ☐ Selgros C&C [Materii prime tag] 420.00 70.00 25.04.2026 Andrei P. (Bistro) [Procesat] •••
2. ☐ Enel SA [Utilități tag] 840.00 168.00 24.04.2026 Roxana M. (Bistro) [Procesat] •••
3. ☐ Dedeman SA [Materiale] 1,250.00 250.00 24.04.2026 Vasile B. (Mara) [De verificat warning] •••
4. ☐ METRO C&C [Materii prime] 1,120.00 224.00 24.04.2026 Andrei P. (Bistro) [Procesat] •••
5. ☐ Linella SA [Alimente] 380.50 76.10 23.04.2026 Maria C. (Cafenea) [Procesat] •••
... (continuă cu 15 rânduri similare cu varietate de firme/categorii/statuses)

Pagination footer: "1-20 din 327" + Pagination component cu 17 pagini.

═══════════════════════════════════════
ECRANUL 5 · APP-16 · ONBOARDING STEP 3 (ADAUGĂ BOT TELEGRAM)
═══════════════════════════════════════

Step-by-step pentru a invita @NotMessyBot în grupul Telegram al firmei. Critical pentru activation — dacă utilizatorul nu termină acest pas, produsul nu funcționează.

**Frame:** Desktop 1440×900, bg neutral.50 (centered card layout).

**Layout:**
- No sidebar (onboarding e fullscreen)
- Top topbar minimalist: NotMessy logo + progress indicator "Pas 3 din 4" + Link "Salvează și continuă mai târziu" (text.tertiary)
- Center: OnboardingStep container max-width 920px

**Header:**
- Label small "PAS 3 DIN 4" (uppercase, lime.600, letterspacing 0.02em)
- H1 "Invită bot-ul în grupul Telegram al firmei Bistro Centru"
- Body large "Bot-ul ascultă pozele trimise în grup și le procesează automat. Maximum 2 minute."

**Split layout (60/40):**

**Left — Instructions (4 sub-steps):**

Step 3.1 (cu Number badge "1" în lime accent.subtle):
- H4 "Deschide Telegram pe telefon sau desktop"
- body.default "Folosește contul tău Telegram personal — același cu care comunici cu fondatorii firmei."
- Body small text.tertiary "Compatibil cu Telegram Web, Desktop și Mobile."

Step 3.2 (Number badge "2"):
- H4 "Creează grup pentru Bistro Centru" (dacă nu există deja)
- body.default "În Telegram, click «New Group». Adaugă fondatorii și angajații care vor trimite bonuri. Numește grupul «Bistro Centru – Bonuri» sau cum preferi."
- Body small text.tertiary "Recomandăm minim 2 persoane în grup la final."

Step 3.3 (Number badge "3"):
- H4 "Caută @NotMessyBot și adaugă-l ca admin"
- body.default "În setările grupului → Add Member → caută @NotMessyBot → adaugă. Apoi promovează-l la admin cu permisiunile «Delete messages» și «Pin messages»."
- Card mic info (info trio bg/border): "De ce admin? Bot-ul trebuie să șteargă mesaje de control intern și să fixeze sumarul zilei la finalul fiecărei zile."

Step 3.4 (Number badge "4"):
- H4 "Trimite primul bon ca test"
- body.default "După ce ai adăugat bot-ul, trimite o poză cu un bon real în grup. NotMessy răspunde automat în 5-10 secunde cu confirmare."

**Right — Phone mockup:**
- Telegram chat mockup vizualizat ca image (320×640px iPhone mockup)
- Conține preview-ul grupului "Bistro Centru – Bonuri" cu 3 membri și bot-ul adăugat, plus exemplu de conversație (utilizator trimite poză bon, bot răspunde "✓ Procesat. Selgros · 420 MDL · Materii prime")

**Footer (sticky bottom):**
- Button secondary "← Înapoi (Pas 2)" left
- Spacer cu text.tertiary "Ai blocat? Vorbește cu suportul →"
- Button primary "Am terminat → Continuă cu test live (Pas 4)"

═══════════════════════════════════════
ECRANUL 6 · MKT-27 · LANDING PAGE (Hero + Features)
═══════════════════════════════════════

Marketing page principală. Trebuie să convertească contabili moldoveni reci în trial signups.

**Frame:** Desktop 1440×3200 (long scroll), bg neutral.0.

**Section 1 — Navbar (sticky, 72px height):**
- Left: Logo NotMessy lockup
- Center: Nav links (text.secondary, hover text.primary): "Cum funcționează" · "Prețuri" · "Pentru cabinete" · "Resurse"
- Right: Button ghost "Login" + Button primary "Începe gratuit"

**Section 2 — Hero (1440×720, padding 80px):**
- Split 50/50

**Left text:**
- Eyebrow Tag "▴ Pentru contabili din Moldova" (lime accent.subtle bg, text.brand)
- H1 display.hero (Urbanist 800 / 72px) "Bonurile firmelor tale, structurate automat din Telegram."
- Body large (18px) max-width 540px: "Invită bot-ul în grupul fiecărei firme. Angajații trimit poze cu bonuri. Tu primești date curate, exportabile direct pentru 1C. Fără introducere manuală."
- CTA row:
  - Button primary lg "Începe gratuit 14 zile →" CU shadow.glow.lime (hero variant)
  - Button secondary lg "Vezi demo (2 min)"
- Body small text.tertiary: "Fără card. Setup în 10 minute. Anulează oricând."

**Right — Hero visual:**
- Compoziție: dashboard mockup (Company Detail Bistro Centru — preview) cu tilt subtle 3D (perspective transform)
- Suprapus în colț: phone mockup Telegram cu conversație (poză bon trimisă → răspuns bot)
- Background: signature pattern "Emergent Grid" pe lime.400 bg, radius xl, max width 640px

**Section 3 — Social proof (160px height, bg neutral.0):**
- Body small text.tertiary centered: "Folosit de contabili care administrează peste 250 firme în Moldova"
- Row logos (5 firme demo / cabinete partener): grayscale subtle, opacity 0.6

**Section 4 — How it works (3 cards horizontal, padding 96px 80px):**
- H2 display.medium "Cum funcționează"
- 3 Cards (default variant, padding 32px):

Card 1:
- Icon container (60×60px lime.subtle bg, radius lg) cu icon "Telegram" 24px text.brand
- H3 "1. Invită bot-ul"
- Body "Adaugă @NotMessyBot în grupul Telegram al fiecărei firme client. 2 minute per firmă."

Card 2:
- Icon container "Camera" 
- H3 "2. Angajații trimit poze"
- Body "Fondatorii și angajații trimit poze cu bonuri/facturi în grup, ca de obicei. Nu schimbă nimic la fluxul lor."

Card 3:
- Icon container "Sparkles" (lime)
- H3 "3. AI extrage datele"
- Body "Sumă, TVA, furnizor, dată — în 5-10 secunde. Apare în dashboard. Tu verifici doar excepții."

**Section 5 — Feature deep-dive (alternating left/right, 3 features, 600px height each):**

Feature 1 — "Multi-firmă fără efort":
- Left: text + bullet list
- Right: screenshot Panou companii

Feature 2 — "Pentru contabilitate moldovenească reală":
- Left: text + screenshot mic 1C export
- Right: pictogramă schemă (Telegram → AI → 1C/Edelweiss)

Feature 3 — "Transparență, nu magie":
- Left: text despre confidence scores + audit trail
- Right: screenshot Document Detail cu confidence indicator vizibil

**Section 6 — Pricing teaser (padding 96px 80px, bg neutral.50):**
- H2 "Prețuri simple, scalează cu tine"
- 3 pricing cards horizontal (PricingCard variant of Card pattern):
  - Starter: 29 €/lună · max 3 firme · 200 documente/lună
  - Pro (highlighted, accent border lime.400): 79 €/lună · max 12 firme · 1500 documente/lună · 14 zile trial
  - Cabinet: Personalizat · firme nelimitate · white-label optional
- Button under cards: "Vezi prețuri detaliate →"

**Section 7 — Testimonial:**
- Card mare 800×320px, bg accent.subtle (lime.50)
- Quote mare (Urbanist 32px italic): "Înainte petreceam 50 ore pe lună introducând bonuri în 1C. Acum verific 5 ore. NotMessy mi-a redat duminicile."
- Avatar + nume + rol: "Olga Crețu · Contabilă independentă · 11 firme client"

**Section 8 — Final CTA (320px height, bg ink.600, text neutral.0):**
- H2 display.large neutral.0 "Începe să economisești săptămâna asta."
- Body large neutral.200 "Setup gratuit în 10 minute. Primele 14 zile gratis."
- Button primary lg "Începe gratuit →" (lime, ca de obicei)

**Section 9 — Footer:**
- Standard footer cu 4 coloane: Produs / Companie / Resurse / Legal
- Bottom row: logo + copyright + social links

═══════════════════════════════════════
DELIVERABLE SUPLIMENTARE
═══════════════════════════════════════

La sfârșit, generează:

**A. Icon library list** — 30 iconuri necesare pentru produs, grupate pe categorii:
- Navigation (8): home, companies, documents, reports, calendar, settings, help, logout
- Documents (6): receipt, invoice, file, folder, upload, download
- Status (4): check, alert, error, info
- Actions (6): edit, delete, copy, share, filter, sort
- Data (3): chart, trend up, trend down
- Communication (3): telegram, mail, bell

Recomandă librărie: **Lucide** (default) sau **Phosphor light**. Pentru iconuri custom (Telegram logo, 1C logo, bon fiscal MD) — extinde cu set propriu.

**B. Illustration system** — 4 ilustrații pentru empty states + onboarding:
1. "Niciun document încă" — empty state pentru company dashboard nou
2. "Bot-ul nu e încă adăugat" — onboarding step 3 success state
3. "Toate documentele procesate" — empty state pentru filtru "De verificat"
4. "Eroare conexiune" — fallback error

Stil: line-art ink.300, 1.5-2px stroke, 1 accent lime.400 dot/line per ilustrație, no fills, no people. Subiecte: folder + paper airplane (1), bot icon + chat bubble (2), check + sparkle (3), broken cable + magnifier (4).

**C. Figma file structure recomandată:**
- 📄 Cover
- 🎨 Tokens (linked Tokens Studio file)
- 🧩 Components (22 components în frame separate)
- 🔧 Patterns (10 patterns)
- 📱 Screens — Bot Telegram (12)
- 💻 Screens — Web App (14)
- 🌐 Screens — Marketing (4)
- ✉️ Screens — Email (2)
- 🗂 Archive (versiuni anterioare)

**D. Checklist final 10 puncte** — ce să verific în Figma după ce am construit tot, înainte să încep dev UI luna 2:

1. Toate componentele referenția semantic tokens (nu core direct)?
2. Lime apare ca accent rar (max 1-2 elemente per ecran)?
3. JetBrains Mono e folosit EXCLUSIV pe cifre tehnice (IDNO, sume tabel, document IDs)?
4. Sume mari în KPI tiles sunt Urbanist SANS (nu mono)?
5. Toate textele primary folosesc ink.600 (nu neutral.900)?
6. Pe lime backgrounds, text e ink.700 (niciodată alb)?
7. Toate ecranele au empty state + loading state + error state design?
8. Voice & tone respectat: zero "AI magic", zero emojis în UI, vocabular contabil RO?
9. Toate exemplele folosesc nume firme moldovenești reale + IDNO valid 13 cifre?
10. Confidence indicators apar pe toate punctele unde AI extrage date?
```

---

## Notes pentru tine

**Cost expectat în Claude Design:** generarea celor 6 ecrane consumă probabil 30-50% din alocația ta săptămânală Pro/Max (ecranele 1-2 sunt cele mai grele — dashboard density). Recomand să le generezi în ordine: 1, 2, 3, 4, 5, 6. Dacă rămâi fără alocație după 4-5 ecrane, rest poți face manual în Figma din specul text.

**Iterare în Claude Design:** după ce generează un ecran, NU cere imediat ecranul următor. Iterează pe ăla — click inline comment pe orice element care nu arată cum vrei, scrie comentariu specific ("tighten spacing between KPI tiles to 16px") — Claude Design execută. Maximum 5-7 iterări per ecran înainte să mergi mai departe.

**Export final:** după ce ecranele arată cum vrei, exportă ca HTML bundle (pentru documentație) + handoff la Claude Code (pentru când începi dev-ul luna 2). Conform research-ului meu, Claude Design suportă export HTML, PPTX, PDF, și handoff direct la Claude Code — asta înseamnă că mockup-urile devin direct input pentru implementarea React în luna 2.
