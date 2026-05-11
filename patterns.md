# NotMessy — Composed Patterns

Versiune 0.1. Pattern-urile aici se compun *exclusiv* din componentele definite în `components.md` (Prompt 3). Dacă un pattern cere o componentă inexistentă, amendăm components.md, nu construim ad-hoc.

**Convenție:** [Component] referențiază componentă din Prompt 3. {token} referențiază semantic token din Prompt 2.

---

## 1. Document Card

Cardul care reprezintă un bon/factură procesat — atomul vizual cel mai frecvent în aplicație. Maria îl vede de sute de ori pe zi.

### Când se folosește

- În table view pe "Toate documentele" → variant `row`
- În grid view alternative → variant `tile`
- În feed activitate ca preview compact → variant `compact-row`

### Componente compozante

[Avatar] (sm — persoana care a trimis) · thumbnail image bon · [Badge] status · [Tag] categorie · [Confidence Indicator] (pattern #6) · [Button] icon-only ghost (actions)

### Layout — variant `row` (în table)

Înălțime row 48px (comfortable) sau 36px (compact). Coloane în această ordine:

| Col | Width | Conținut | Typography | Alignment |
|---|---|---|---|---|
| Select | 48px | [Checkbox] | — | center |
| Thumbnail | 56px | Image 32×40px, radius `{radius.xs}` | — | center |
| Furnizor | flex 1 (min 180px) | Nume furnizor pe row 1, IDNO furnizor mono mic pe row 2 | `{body.small}` + `{metric.technical}` 11px | left |
| Categorie | 140px | [Tag] default lime variant | `{label.default}` | left |
| Sumă | 120px | Sumă cu unitate ("184.50 MDL") | `{metric.technical}` | **right** |
| TVA | 100px | TVA cu procent ("30.75 / 20%") | `{metric.technical}` | right |
| Data | 96px | DD.MM.YYYY | `{metric.technical}` | left |
| Trimis de | 160px | [Avatar] sm + nume scurt | `{body.small}` | left |
| Status | 120px | [Badge] | — | left |
| Actions | 96px | 2-3 [Button] ghost icon-only sm | — | right |

**Confidence indicator** — apare ca dot color 4×4px lângă thumbnail (top-right corner), nu ocupă coloană proprie. Logica vizuală: dot color comunică încrederea fără să adauge zgomot.

### Layout — variant `tile` (în grid)

Card cu padding `{spacing.4}` 16px, radius `{radius.lg}`, shadow `{shadows.sm}`. Lățime 280px, înălțime auto.

Structură verticală:
- Top: thumbnail bon 248×160px (fit width, aspect 3:2), radius `{radius.md}`
- Body: furnizor (typography `{label.large}`) + IDNO mono mic + [Tag] categorie inline
- Footer: row cu sumă mare (typography `{metric.default}` mono right) + [Badge] status left
- Hover state: shadow upgrade la `{shadows.md}`, translateY -2px

### Layout — variant `compact-row` (în feed)

Înălțime 56px, layout flex orizontal:
- [Avatar] sm trimițător (gap `{spacing.3}` 12px)
- Center: row 1 "Andrei C. a trimis bon de la **Linella**" (`{body.small}`, bold pe furnizor), row 2 "acum 2 min · IDNO 1004600012345" (`{body.tiny}` mono pe IDNO)
- Right: sumă "184.50 MDL" (`{metric.technical}` semibold) + [Badge] status below

### Variants

1. **`row`** — table dense, scanning vertical pe sume.
2. **`tile`** — grid visual pentru review, când vrei să vezi thumbnail-urile.
3. **`compact-row`** — feed activitate, focus pe context narativ.

### Spacing & dimensiuni critice

- Thumbnail aspect ratio: 3:4 (verticală — bonurile sunt mai mereu verticale, factura standard A4 e aproape verticală).
- Gap între cells în row: padding intern 12px vertical / 16px horizontal.
- Pe hover row: bg `{bg.secondary}`, actions reveal (opacity 0 → 1, 150ms ease-out).
- Selected row: bg `{accent.subtle}` lime.50.

### Behavior

- Click pe row (oriunde înafară de actions/checkbox) → deschide modal Document Detail (lg).
- Click pe thumbnail → deschide preview image fullscreen (lightbox).
- Hover thumbnail 500ms → tooltip cu image preview mai mare (300×400px floating).
- Actions: [Verifică] (primary), [Editează], [Șterge] — ghost icon-only cu tooltips obligatorii.

---

## 2. Company Card / Tile

Reprezintă o firmă client în panoul de companii. Maria are 8-15 din astea pe dashboard-ul principal.

### Când se folosește

- Dashboard global "Panou companii" — grid 3-4 columns
- Workspace switcher dropdown — variant compact
- Company list page — variant row alternativ

### Componente compozante

[Card] interactive · [KPI Tile] embedded · [Badge] sau dot status · [Avatar] (logo firmă fallback initials)

### Layout — variant `tile` (default, dashboard grid)

Card lățime 320px, înălțime ~200px, padding `{spacing.6}` 24px, radius `{radius.lg}`, shadow `{shadows.sm}`. Hover state: shadow `{shadows.md}` + translateY -2px.

Structură:
- **Header row** (flex justify-between):
  - Left: [Avatar] md (logo sau initials firmă) + column [nume firmă (typography `{heading.h4}` 18px semibold) + IDNO 13 cifre mono `{metric.technical}` 11px color `{text.tertiary}`]
  - Right: [Button] ghost icon-only sm (chevron sau menu)
- **Divider:** 1px `{border.subtle}` margin-top `{spacing.4}`
- **Metrics row** (margin-top `{spacing.4}`, flex justify-between):
  - Left: label "Cheltuieli luna asta" (`{label.small}` uppercase wider, `{text.tertiary}`) + value "12,450 MDL" (`{metric.default}` mono, `{text.primary}`)
  - Right: trend "↑ 8%" (mono small, `{chart.positive}`)
- **Action row** (margin-top `{spacing.3}`):
  - Counter "247 documente" (`{body.small}`) + spacer + indicator "12 de verificat" — [Badge] pending variant dacă > 0

### Layout — variant `row` (lista verticală)

Înălțime 72px, flex orizontal:
- [Avatar] md (gap 16px)
- Col [nume firmă + IDNO mono mic]
- flex spacer
- Mini metric "247 docs" + sumă mono right-aligned
- [Badge] status
- [Button] ghost icon-only

### Layout — variant `compact` (workspace switcher)

Înălțime 48px, padding `{spacing.2}` 8px. [Avatar] sm + nume firmă + IDNO mono pe row dedesubt.

### Variants

1. **`tile`** — overview dashboard, focus pe metrici per firmă.
2. **`row`** — lista densă cu multe firme.
3. **`compact`** — dropdown switching.

### States

- Default cu metrici afișate.
- Loading: skeleton 200ms+ delay (vezi Loading States).
- Empty (firmă fără documente luna asta): metrici afișate cu "—" și sub-text "Niciun document luna asta".
- Alert (>5 documente neverificate sau scadență fiscală apropiată): border-left 3px `{feedback.warning.border}`.

### Behavior

- Click tile → naviga la Company detail dashboard.
- Hover: lift translateY -2px, shadow upgrade.
- Counter "X de verificat" e clicabil separat → naviga direct la filtered view documente "în așteptare verificare".

---

## 3. Activity Row

Feed de activitate cronologică — apare în dashboard principal ("Ultimele documente") și pe company detail. Maria scan-uiește feed-ul ca să vadă "ce s-a întâmplat azi/săptămâna asta".

### Când se folosește

- Dashboard principal — secțiune "Activitate recentă" (max 10 items)
- Company detail — secțiune "Ultimele documente"
- AI Assistant — context "Documente menționate"

### Componente compozante

[Avatar] sm · text combinat ·[Badge] mic opțional

### Layout

Înălțime 56px, padding vertical `{spacing.3}` 12px. Flex orizontal cu items:

- [Avatar] sm 28×28px — persoană care a trimis (gap `{spacing.3}` 12px)
- Center column (flex 1):
  - Row 1: descriere narativă "**Andrei C.** a trimis bon de la **Linella**" — typography `{body.small}` 13px, nume și furnizor bold, separator color `{text.primary}`
  - Row 2: meta "acum 2 min · #1247" — typography `{body.tiny}` 12px, color `{text.tertiary}`, # număr document în mono
- Right column:
  - Sumă "184.50 MDL" — typography `{metric.technical}` 13px semibold, color `{text.primary}`, alignment right
  - Status mic dedesubt: [Badge] sm sau dot color

### Variants

1. **`default`** — folosirea standard descrisă mai sus.
2. **`minimal`** — fără sumă, doar narativ + timestamp. Pentru log audit.
3. **`with-thumb`** — adaugă thumbnail 32×40px între avatar și text. Pentru context visual mai bogat.

### Spacing critice

- Gap între rows: `{spacing.1}` 4px (toate items au margin separator subtle 1px `{border.subtle}`).
- Sau alternative: fără margin separator, doar `border-bottom 1px {border.subtle}` per row.

### Behavior

- Hover: bg `{bg.secondary}` neutral.50.
- Click row → deschide Document Detail modal.
- Sume cu trend: arrow inline (`↑ 184.50 MDL` în verde dacă e creștere vs document similar precedent — feature avansat, P2).
- Timestamp live update: "acum 2 min" devine "acum 5 min" fără reload (interval 60s).

---

## 4. Tax Calendar Tile

Reprezentă o scadență fiscală într-un calendar fiscal. Critic pentru contabili — sunt elementele pe care le verifică în fiecare lună.

### Când se folosește

- Calendar fiscal page — grid cronologic
- Dashboard widget "Scadențe apropiate" — listă verticală top 3-5
- Notification de bot Telegram — variant text-only

### Componente compozante

[Card] · text mare mono pentru dată · [Badge] status · [Button] secondary

### Layout

Card lățime 240px, înălțime ~180px, padding `{spacing.6}` 24px, radius `{radius.lg}`, shadow `{shadows.sm}`.

Structură verticală:
- **Date hero:** dată mare "25.04" (`{metric.large}` 40px display bold mono — excepție de la "mono e doar pentru cifre tehnice" pentru că data e definiția unei cifre tehnice), color `{text.primary}`. Anul mic dedesubt "2026" (`{body.tiny}` `{text.tertiary}`).
- **Tip taxă:** "TVA aprilie 2026" — typography `{heading.h4}` 18px semibold, color `{text.primary}`, margin-top `{spacing.3}` 12px.
- **Sumă datorată:** "12,450.00 MDL" — typography `{metric.default}` mono semibold, color `{text.primary}`.
- **Footer row:** [Badge] status (paid/pending/overdue) + spacer + [Button] secondary sm "Vezi detalii".

### Variants

1. **`paid`** — bg default, [Badge] success "Plătit", check icon top-right corner subtle.
2. **`pending`** — bg default, [Badge] info "În așteptare". Apare ≤7 zile înainte scadență.
3. **`overdue`** — bg `{feedback.danger.bg}` (danger.50), border-left 3px `{feedback.danger.border}`, [Badge] danger "Restant", icon avertizare. Atrage atenția fără să țipe.
4. **`upcoming`** — variant default, neutral, mai mult de 7 zile până scadență.

### Spacing critice

- Padding generos 24px pentru breathing room — fiecare tile e o decizie importantă, nu zgomot.
- Gap între tiles în grid: `{spacing.4}` 16px.

### Behavior

- Click pe tile → naviga la detail scadență (info despre cum se calculează, link la documente relevante).
- Hover: shadow upgrade `{shadows.md}`.
- Overdue variant: subtle pulse pe border-left (opacity 0.7 → 1 → 0.7, 2s linear infinite) — singura animație continuă acceptabilă pentru că reprezintă urgență reală.

---

## 5. AI Assistant Panel

Chat-like UI unde Maria poate întreba lucruri precum "câte facturi de la Selgros luna trecută?". Pattern important pentru utilizatori power.

### Când se folosește

- Pagina dedicată "AI Assistant"
- Side panel pe orice page (toggleable cu shortcut Cmd+K)
- Inline pe Document Detail ca "explică acest document"

### Componente compozante

[Input] textarea · [Card] (pentru bubbles) · [Tag] (pentru suggested prompts) · [Loading State] spinner · [Button] icon-only

### Layout

Panel lățime 480px (side panel) sau full-width pe page dedicated (max-width 800px center).

Structură verticală:
- **Header** (sticky top, 56px height, padding 16px, border-bottom `1px {border.subtle}`):
  - "AI Assistant" + icon sparkle subtle + spacer + close [Button] ghost icon-only.
- **Conversation body** (flex 1, scroll y, padding 24px):
  - Stream de message bubbles user + AI alternativ.
  - Auto-scroll la jos pe new message.
- **Suggested prompts** (vizibil la primul access sau when input empty, gap 8px wrap):
  - [Tag] clicabile: "Câte facturi luna asta?" / "Cele mai mari cheltuieli aprilie" / "Documente neverificate de Andrei" / "Cheltuieli pe categorie aprilie".
- **Input zone** (sticky bottom, padding 16px, border-top `1px {border.subtle}`):
  - [Input] textarea auto-resize cu placeholder "Întreabă orice despre documentele tale...", min-height 56px.
  - Trailing button send (icon arrow) — devine activ când input non-empty.

### Bubble — user message

- Align right, max-width 80% panel width.
- Bg `{accent.subtle}` lime.50, color `{text.primary}`, radius `{radius.lg}` cu corner-bottom-right `{radius.xs}` (variant "tail" subtle).
- Padding `{spacing.3} {spacing.4}` 12/16.
- Typography `{body.default}`.

### Bubble — AI message

- Align left, max-width 80% panel width.
- Bg `{bg.primary}` white, border `1px {border.subtle}`, color `{text.primary}`, radius `{radius.lg}` cu corner-bottom-left `{radius.xs}`.
- Padding `{spacing.4}` 16px.
- Typography `{body.default}`.
- Poate conține: text + embedded [Document Card] compact-row inline + [KPI Tile] inline mini + table mic inline.
- Footer bubble: actions row (margin-top `{spacing.3}`):
  - [Button] ghost icon-only sm — copy, regenerate, thumbs-up, thumbs-down.

### Loading state AI

- Bubble AI cu 3 dots animate (typing indicator): 3 cercuri 6×6 cu animation `pulse` staggered 200ms delay între ele.
- Duration: până vine response.

### Variants

1. **`page`** — full page dedicated, max-width 800px center, suggested prompts mai vizibile.
2. **`side-panel`** — 480px slide-in din dreapta, overlay slight pe content.
3. **`inline-context`** — embedded în Document Detail, pre-filled cu context document.

### Spacing critice

- Gap între bubbles: `{spacing.4}` 16px.
- Padding intern bubble: 12/16.
- Suggested prompts wrap cu gap 8px.

### Behavior

- Stream response token-by-token (typing effect) — duration variabil, sub 300ms per chunk.
- Auto-scroll smooth pe new message: `scrollIntoView({behavior: 'smooth'})`, duration 200ms ease-out.
- Suggested prompts disappear after first user message; revin doar pe "New chat" button.
- Shortcut Cmd+K toggleează panel.
- Esc închide panel.
- Cmd+Enter în textarea trimite mesajul (Enter face new line).
- Accessibility: `role="log"` pe conversation body cu `aria-live="polite"`. Each bubble e `role="article"`.

---

## 6. Confidence Indicator

Micro-pattern care comunică încrederea AI-ului în extracție. Apare ca semnal subtle dar critic — Maria vede instant dacă documentul necesită verificare manuală.

### Când se folosește

- Document Card row (dot mic lângă thumbnail)
- Document Detail (bar full + percent)
- Field-level (mini badge lângă fiecare field extras)

### Componente compozante

Custom micro — combinație de dot, bar, sau percent display.

### Variant `dot` (cel mai compact)

- Size: 6×6px circle, radius `{radius.full}`.
- Position: top-right corner pe thumbnail Document Card (cu 2px white ring pentru contrast).
- Culori după threshold:
  - **>= 90%** → `{feedback.success.fg}` verde (high confidence)
  - **70-89%** → `{feedback.warning.fg}` amber (medium)
  - **< 70%** → `{feedback.danger.fg}` roșu (low — necesită verificare)
- Tooltip pe hover: "Confidence extracție: 87%" (mono pe procent).

### Variant `bar` (în Document Detail)

- Container: width 100%, height 6px, bg `{bg.tertiary}`, radius `{radius.full}`.
- Fill: width = confidence%, bg color după threshold (același mapping ca dot).
- Label dedesubt: "Confidence 87%" (`{label.small}` uppercase, color `{text.secondary}`) + percent în mono "87%" right-aligned.
- Asociat cu link "De ce?" (ghost button mic) care deschide explicație popover.

### Variant `field-level` (per field extras)

- Mini badge lângă field value în Document Detail.
- Pentru "Sumă: 184.50 MDL" cu confidence 95% — badge mic verde "95%" inline.
- Pentru fields cu confidence < 70% — badge roșu + icon warning + tooltip "AI nu e sigur, verifică manual".

### Spacing critice

- Dot pe thumbnail: poziționat absolut top-right cu offset `{spacing.1}` 4px.
- Bar height: 6px (nu mai mult — vrem subtle).
- Field-level badge: padding `{spacing.1} {spacing.2}` (4px 8px), typography `{label.small}` mono.

### Behavior

- Static în UI — nu animat (Calm > Excitement).
- Hover dot → tooltip cu procent exact.
- Click "De ce?" pe bar variant → popover cu detalii ("Sumă identificată cu 95%, TVA cu 70% — verifică TVA manual").
- Accessibility: `role="meter"` cu `aria-valuenow`, `aria-valuemin="0"`, `aria-valuemax="100"`. `aria-label="Încredere extracție 87%"`.

### Anti-pattern

NU afișa procentul pe Document Card row default — face zgomot vizual. Dot color e suficient pentru scanning. Procentul apare doar pe hover/click sau în Detail.

---

## 7. Drop Zone for Upload

Pattern pentru upload manual de documente (când contabilul vrea să adauge un bon scanat de pe desktop, nu prin Telegram).

### Când se folosește

- Document Detail empty state ("Niciun document — încarcă primul").
- Modal "Adaugă document manual".
- Bulk import — companie cu mulți bonuri istorice.

### Componente compozante

Custom container cu dashed border + [Button] secondary fallback + [Empty State] structure.

### Layout

Container full-width parent, min-height 280px, padding `{spacing.10}` 40px.

Structură:
- **Border** `2px dashed {border.default}` neutral.200, radius `{radius.lg}` 14px.
- **Bg default:** `{bg.secondary}` neutral.50.
- **Center column** (flex column, align-center, gap `{spacing.4}` 16px):
  - Icon upload mare 64px, color `{text.tertiary}`.
  - Heading "Trage fișierele aici" — typography `{heading.h3}` 20px semibold, color `{text.primary}`.
  - Sub-text "sau click pentru a selecta de pe computer" — typography `{body.default}`, color `{text.secondary}`.
  - Format hint "PNG, JPG, PDF · max 10MB" — typography `{body.tiny}`, color `{text.tertiary}`.
  - [Button] secondary md "Selectează fișiere" — fallback click-to-upload.

### States

- **Default** — descris mai sus.
- **Dragover active** — bg `{accent.subtle}` lime.50, border `2px dashed {border.brand}` lime.400, icon color `{accent.hover}`. Transition 150ms ease-out.
- **Uploading** — overlay cu spinner + progress bar. Border solid (nu dashed). "Încărcare 3 din 5..." text.
- **Success** — instant transition la list de fișiere uploaded cu success indicators. Apoi auto-clear după 2s.
- **Error** — border `{feedback.danger.border}`, icon error, text "Fișier prea mare" sau "Format nesuportat".

### Variants

1. **`large`** — full page, 280px min-height (descris).
2. **`compact`** — 160px min-height, mai puțin verbose. Pentru modal mic.
3. **`inline`** — 80px height, foarte compact, pentru "adaugă document" inline într-un row.

### Behavior

- Drag enter (anywhere pe document): drop zone highlight cu border + bg accent. Subtle animation 150ms.
- Drop: animație "fișierele cad" — uploaded items apar cu stagger 50ms (vezi design-engineering stagger).
- Click oriunde pe drop zone → native file picker.
- Multiple files: progress bar global "3 din 5 încărcate" + individual progress mini per fișier.
- Accessibility: `<input type="file">` nativ ascuns vizual dar prezent pentru screen readers. Drop zone `role="button"` cu `aria-label`. Keyboard: Enter/Space pe drop zone trigger picker.

### Anti-pattern

NU afișa drop zone permanent pe pagina principală documente — Telegram e canalul primar, dropzone-ul ar sugera că upload manual e workflow-ul. Drop zone apare doar contextual: empty state, "adaugă document" action explicit, bulk import.

---

## 8. Confirmation Flow

Pattern pentru acțiuni distructive sau irreversibile. Maria nu trebuie să șteargă documente accidental — confirmarea e plasa de siguranță.

### Când se folosește

- Ștergere document
- Ștergere firmă (extrem — ar șterge toate documentele firmei)
- Export final care nu poate fi anulat
- Eliminare persoană autorizată dintr-o firmă
- Resetare setări

### Componente compozante

[Modal] sm (variant alertdialog) · [Button] secondary "Anulează" · [Button] danger "Confirmă"

### Layout

Modal size `sm` 400px, padding 24px header, 24px body, 16/24 footer.

Structură:
- **Header:** icon warning 24px (color `{feedback.danger.fg}` pentru distrutive, `{feedback.warning.fg}` pentru reversibile) + title bold "Șterge documentul?" — typography `{heading.h2}` 24px semibold.
- **Body:**
  - Paragraph clar despre ce se întâmplă: "Documentul #1247 (Linella · 184.50 MDL · 15.04.2026) va fi eliminat permanent. Această acțiune nu poate fi anulată."
  - Typography `{body.default}` 15px, color `{text.primary}`.
  - Document referenced exact, cu detalii suficiente ca utilizatorul să confirme că e cel corect (NU "Acest document" — totdeauna identifier).
- **Optional:** checkbox "Înțeleg că această acțiune e ireversibilă" pentru acțiuni catastrophic (ștergere firmă). Confirm button disabled până check.
- **Footer:** flex justify-end, gap `{spacing.3}` 12px:
  - [Button] secondary md "Anulează" (auto-focus).
  - [Button] danger md "Șterge" — text matches verbul acțiunii exact (NU "Confirmă" generic, ci "Șterge"/"Elimină"/"Resetează").

### Variants

1. **`distructive-reversible`** — pattern standard cu undo toast după execuție. "Documentul șters. Undo?" 5s window.
2. **`distructive-irreversible`** — fără undo. Confirmation flow obligatoriu cu checkbox.
3. **`risky-reversible`** — pentru acțiuni care necesită gândire dar nu sunt distructive (ex: "Mutați toate documentele la Verificat?"). Button primary, nu danger.

### Spacing critice

- Padding intern modal: 24px standard.
- Gap title→body: 16px.
- Gap body→footer: 24px (footer separat vizual).

### Behavior

- Esc → activează "Anulează" (default fallback).
- Enter → activează butonul focused (auto-focus pe secondary pentru safety).
- Click overlay → "Anulează" (configurabil pe risky actions: pe ireversibile, click overlay nu închide, doar buton).
- Animation: modal apare cu scale 0.95 → 1 + opacity 0 → 1, 250ms ease-out, transform-origin center.
- După confirm → modal închide instant + toast cu rezultat + (pentru reversibile) action "Undo".
- Accessibility: `role="alertdialog"` (nu doar dialog), `aria-labelledby` title, focus trap obligatoriu, primul focus pe "Anulează" (safe default).

### Anti-pattern

NU folosi confirmation pentru acțiuni reversibile fără cost — ex: "Marchează ca verificat" e reversibil, undo via toast e suficient. Confirmation pentru fiecare click face Maria oarbă la confirmation prompts ("confirmation fatigue").

---

## 9. Onboarding Step

Pattern pentru wizard 4-step la primul login. Maria trebuie să configureze 4 lucruri: profilul ei, prima companie, bot-ul Telegram, primul test.

### Când se folosește

- Onboarding flow primul login (4 steps obligatorii).
- Configurare nouă firmă în context (steps 2-3 reused).
- Onboarding "Echipa" (P2) când invită colegi contabili.

### Componente compozante

Progress indicator custom · [Card] (content container) · [Button] primary "Continuă" · [Button] ghost "Înapoi" · [Button] ghost text-link "Skip" (rar, doar steps optional).

### Layout

Page full-screen, content centered max-width 560px.

Structură verticală:
- **Top progress indicator** (sticky top, 64px height, bg `{bg.primary}`, border-bottom `1px {border.subtle}`):
  - Center: 4 steps reprezentate ca [step-number circle + label] · connector line între ele.
  - Active step: circle `{accent.primary}` bg + `{text.onAccent}` number, label `{text.primary}` bold.
  - Completed step: circle `{feedback.success.bg}` cu check icon, label `{text.secondary}`.
  - Upcoming step: circle `{bg.tertiary}` cu number, label `{text.tertiary}`.
  - Connector line: 2px height, color `{border.default}` (upcoming) sau `{accent.primary}` (completed).
- **Content area** (padding 80px vertical, center align):
  - Step title — typography `{display.small}` 40px display bold, color `{text.primary}`.
  - Step description — typography `{body.large}` 18px, color `{text.secondary}`, margin-top `{spacing.4}`.
  - [Card] container cu form content sau instrucțiuni — margin-top `{spacing.10}` 40px.
- **Footer action bar** (sticky bottom, 80px height, bg `{bg.primary}`, border-top `1px {border.subtle}`, padding 16/24):
  - Flex justify-between.
  - Left: [Button] ghost "Înapoi" (hidden pe step 1).
  - Right: [Button] primary md "Continuă" (sau "Termină" pe step 4).
  - Optional center: [Button] ghost text-link "Skip pentru moment" (doar pe steps opționale).

### Step-specific content

**Step 1 — Date contabil:**
- Card content: form cu fields [Nume complet, Email, Telefon (opțional), Companie/cabinet contabil].
- Validation inline.

**Step 2 — Prima companie:**
- Card content: form cu fields [IDNO companie (mono input cu auto-format), Nume firmă, Tip activitate (select)].
- Helper text: "Poți adăuga mai multe firme după onboarding."

**Step 3 — Bot Telegram:**
- Card content: instrucțiuni step-by-step vizuale (numerotate 1-2-3):
  1. "Deschide grupul Telegram al firmei [X]"
  2. "Adaugă bot-ul @NotMessyBot ca admin"
  3. "Trimite /start în grup"
- Sub-text: "Aplicația va detecta automat când bot-ul e adăugat."
- Loading state: după ce user confirmă, polling pentru detecție bot — spinner + "Aștept să te conectezi la bot..."

**Step 4 — Primul test:**
- Card content: "Trimite primul bon în grupul Telegram acum."
- Live preview: când bot-ul primește prima poză, card-ul afișează thumbnail + extracted data în real-time (success state).
- CTA "Vezi documentul în dashboard" → terminat onboarding.

### Variants

1. **`required`** — flow obligatoriu, Skip ascuns.
2. **`optional`** — Skip vizibil pentru fiecare step.
3. **`recovery`** — utilizatorul revine la onboarding incomplet (login + onboarding nefinalizat). Progress preservat.

### Behavior

- Progress indicator click pe step completed → naviga la acel step (editare). Future steps neclickabile.
- Smooth scroll la top pe step change.
- Transition step: cross-fade content 300ms ease-out (content fade out → în, NU slide).
- Validation: primary button disabled până form valid pe steps cu form.
- Step 3 polling: check la 3s pentru bot connection. Loading state subtle (spinner mic în corner).
- Accessibility: progress indicator e `<ol>` cu `aria-current="step"` pe active. Steps completed cu `aria-label="Step 1: completat"`.

### Anti-pattern

NU forța mai mult de 4 steps în onboarding inițial. Dacă apar mai multe necesități, mută în "Setări post-onboarding". Onboarding lung = abandonare.

NU pune date opționale în steps required — opțional rămâne opțional ("Telefon" în step 1 e gol-acceptabil).

---

## 10. Filter Bar

Pattern pentru "Toate documentele" — Maria filtrează frecvent: per firmă, perioadă, status, categorie. Filter bar e centrul comenzii pentru navigare în 200+ documente.

### Când se folosește

- Page "Toate documentele" — primary location.
- Company detail "Documente firmă X" — variant simplified (firmă deja pre-filtered).
- Calendar fiscal — filtering pe firme + tipuri taxă.

### Componente compozante

[Input] search · [Tag] removable (filtre active) · [Select] dropdown (filtre adăugare) · [Button] secondary · [Button] ghost.

### Layout

Container full-width, padding `{spacing.4}` 16px, bg `{bg.secondary}`, border-bottom `1px {border.subtle}` (când deasupra table).

Structură pe două rows:

**Row 1 — primary controls** (flex orizontal, gap `{spacing.3}` 12px, align-center):
- [Input] search md cu leading icon search, placeholder "Caută după furnizor, sumă, IDNO...", flex-grow 1 max-width 400px.
- Spacer.
- [Select] sm "Sortează: Data ↓" — opțiuni "Data ↓/↑", "Sumă ↓/↑", "Furnizor A-Z".
- [Button] secondary sm "Adaugă filtru" cu icon plus (deschide popover cu filtre disponibile).
- View toggle [Tabs] segmented sm — opțiuni "List" / "Grid" cu icons.
- [Button] secondary md "Exportă" cu icon download.

**Row 2 — active filters chips** (flex wrap, gap `{spacing.2}` 8px, margin-top `{spacing.3}` 12px, vizibil doar când există filtre active):
- [Tag] default removable "Furnizor: Linella" × · "Categorie: Combustibil" × · "Aprilie 2026" × · "Sumă > 1000 MDL" ×.
- La end: [Button] ghost text-link sm "Resetează toate filtrele".

### Filter types disponibile

Când utilizatorul click "Adaugă filtru":
- **Perioadă** → date range picker cu preset-uri ("Luna trecută" first).
- **Furnizor** → multi-select searchable din lista furnizori.
- **Companie** → multi-select din lista firme (default: toate).
- **Persoană trimițătoare** → multi-select din angajații care au trimis.
- **Categorie** → multi-select grouped pe tipuri cheltuieli.
- **Status** → multi-select din badges (Procesat, Verificat, etc.).
- **Sumă range** → two inputs min-max cu mono typography.
- **Confidence** → slider 0-100% pentru filter pe încrederea AI.
- **TVA tip** → multi-select (20%, 8%, 0%, Scutit).

### Variants

1. **`default`** — full filter bar (descris).
2. **`simplified`** — pentru company detail unde firmă deja filtered. Skip filter "Companie".
3. **`compact`** — pentru sidebar narrow sau modal. Single row, no view toggle.

### Spacing critice

- Padding container 16px.
- Gap controls 12px.
- Filter chips gap 8px.
- Search input max-width 400px (nu mai lat — restul spațiu pentru alte controls).

### Behavior

- Search input: debounced 300ms, instant filter pe typing.
- Filter add: popover apare cu animație scale 0.97 → 1 + opacity, 150ms ease-out, transform-origin de la butonul "Adaugă filtru".
- Filter chip removable: × button click → remove cu fade 150ms + width collapse.
- "Resetează toate filtrele" → clear all, show empty state filter row.
- Filters persistate în URL params — utilizatorul poate share link la "documente filtered".
- Sort change: smooth re-order rows cu FLIP technique (Framer Motion) — items nu apar/dispar, doar se rearanjează cu transition 300ms ease-out.
- Accessibility: search input `aria-label="Caută documente"`. Filter chips cu `role="status"` (informativ). Remove button cu `aria-label="Elimină filtru X"`.

### Anti-pattern

NU adăuga filtre prea ascunse — cele 3-4 cele mai comune (Perioadă, Status, Companie) trebuie să fie 1-click. Restul în popover "Adaugă filtru".

NU permite > 10 filtre active simultan — performanță și cognitive load. Soft warning la 8.

---

## Anexa — Pattern composition rules

Pentru compunere consistentă în Prompt 5 (mockup-uri ecrane):

1. **Hero pe page** — exactly UN element cu `accent.primary` background per ecran (KPI Tile accent-hero sau accent CTA). Niciodată mai mult.
2. **Cifre tehnice mereu mono** — în orice context (table cell, tile metric, badge, tooltip, inline text).
3. **Sume right-aligned** când apar în coloane multiple (table). Left-aligned când sunt singular în context.
4. **Status badges singular** per row/card — un singur badge status. Pentru taxonomie multiplă (categorii, tags), folosește Tags, nu Badges.
5. **Empty states pe toate views care pot fi goale** — niciodată "white screen" fără context. Întotdeauna heading + description + action când posibil.
6. **Loading states** pe toate fetch-uri > 300ms. Skeleton preferat pentru data grids, spinner pentru actions inline.
7. **Confirmation modals doar pentru ireversibile**. Restul folosesc undo pattern via toast.

Aceste reguli sunt input direct pentru audit-ul mockup-urilor în Prompt 5.
