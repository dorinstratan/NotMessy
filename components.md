# NotMessy — Component Library Spec

Versiune 0.1 (pre-launch). Toate token-urile referențiate aici sunt definite în `tokens.json` (Prompt 2). Componentele folosesc *exclusiv* semantic aliases, niciodată core tokens direct.

**Convenție notație:** `{token.path}` referențiază un semantic token. Ex: `{bg.primary}` = `semantic.colors.bg.primary`. Pentru core, prefix explicit: `{core.lime.400}`.

**Index navigare:**

Inputs & Actions: [Button](#1-button) · [Input field](#2-input-field) · [Select dropdown](#3-select-dropdown) · [Checkbox & Radio](#4-checkbox--radio) · [Switch / Toggle](#5-switch--toggle) · [Textarea](#6-textarea) · [Date Picker](#7-date-picker)

Display & Feedback: [Badge](#8-badge) · [Tag / Chip](#9-tag--chip) · [Avatar](#10-avatar) · [Card](#11-card) · [Toast](#12-toast--notification) · [Modal](#13-modal--dialog) · [Tooltip](#14-tooltip) · [Empty State](#15-empty-state) · [Loading States](#16-loading-states)

Data Display: [Table](#17-table) · [KPI Tile](#18-kpi-tile--metric-card) · [Pagination](#19-pagination)

Navigation: [Sidebar](#20-sidebar-navigation) · [Tabs](#21-tabs) · [Breadcrumb](#22-breadcrumb)

---

## 1. Button

### Anatomy

`container` → `[leading-icon?]` → `label` → `[trailing-icon?]` → `[loading-spinner?]`

### Variants

| Variant | Use case |
|---|---|
| `primary` | CTA principal per page (max 1) — "Exportă pentru 1C", "Adaugă firmă" |
| `secondary` | Acțiuni secundare — "Anulează", "Vezi cum funcționează" |
| `ghost` | Acțiuni terțiare în context dens — "Editează", "Vezi detalii" |
| `danger` | Acțiuni distructive — "Șterge documentul", "Elimină firmă" |
| `icon-only` | Toolbars, table row actions (cu tooltip obligatoriu) |

Sizes: `sm` (32px height), `md` (40px height — default), `lg` (48px height).

### States

`default` · `hover` · `active` · `focus-visible` · `disabled` · `loading`

### Token Mapping

| Part / State | Property | Token | Notă |
|---|---|---|---|
| **primary default** | bg | `{accent.primary}` | lime.400 |
| | text | `{text.onAccent}` | ink.700 — niciodată alb |
| | border | — | none |
| | shadow | `{shadows.sm}` | |
| **primary hover** | bg | `{accent.hover}` | lime.500 |
| **primary active** | bg | `{accent.pressed}` | lime.600 |
| | transform | `scale(0.97)` | |
| **primary focus-visible** | outline | `2px solid {border.focus}` | lime.500, offset 2px |
| **primary loading** | bg | `{accent.primary}` | |
| | text | `transparent` | label hidden, spinner show |
| **primary hero (landing CTA)** | shadow | `{shadows.glow.lime}` | rar, max 1-2 per landing |
| **secondary default** | bg | `{bg.primary}` | white |
| | text | `{text.primary}` | ink.600 |
| | border | `1px solid {border.default}` | neutral.200 |
| **secondary hover** | bg | `{bg.tertiary}` | neutral.100 |
| | border | `1px solid {border.strong}` | neutral.300 |
| **ghost default** | bg | `transparent` | |
| | text | `{text.primary}` | |
| | border | — | none |
| **ghost hover** | bg | `{bg.tertiary}` | neutral.100 |
| **danger default** | bg | `{feedback.danger.fg}` | danger.600 |
| | text | `{text.inverse}` | alb — danger e excepția |
| **danger hover** | bg | `{core.colors.danger.700}` | |
| **disabled (toate variants)** | bg | `{bg.tertiary}` | |
| | text | `{text.disabled}` | neutral.400 |
| | cursor | `not-allowed` | |
| **font (toate)** | typography | `{label.large}` | 14px / medium |
| **font sm** | typography | `{label.default}` | 13px / medium |
| **font lg** | typography | `{label.large}` + 1px | 15px / semibold |

### Spacing Specs

| Size | Height | Padding-X | Padding-Y | Icon size | Gap icon→label | Radius |
|---|---|---|---|---|---|---|
| sm | 32px | `{spacing.3}` 12px | `{spacing.1}` 4px | 14px | `{spacing.2}` 8px | `{radius.sm}` 6px |
| md | 40px | `{spacing.4}` 16px | `{spacing.2}` 8px | 16px | `{spacing.2}` 8px | `{radius.md}` 10px |
| lg | 48px | `{spacing.5}` 20px | `{spacing.3}` 12px | 18px | `{spacing.3}` 12px | `{radius.md}` 10px |

Icon-only: width = height (32/40/48px square).

### Behavior

- Transition: `transform {motion.duration.fast} {motion.easing.out}, background-color {motion.duration.fast} {motion.easing.out}` — exclusiv pe `transform` și `background-color`, nu `all`.
- Active state: `transform: scale(0.97)` (feedback de press obligatoriu, vezi design-engineering principle).
- Focus-visible cu outline (nu border) ca să nu shift-uiască layoutul.
- Loading: label devine `opacity: 0` (păstrează lățimea butonului), spinner centrat.
- Accessibility: `aria-busy="true"` în loading, `aria-disabled="true"` în disabled (nu doar `disabled` attribute pentru că disabled blochează focusul → screen readers nu citesc starea).
- Keyboard: Enter și Space activează. Disabled buttons sunt focusable (cu `aria-disabled`) ca să fie anunțate de screen reader.

### Usage Guidelines

**Folosește primary** pentru exact o acțiune per ecran/secțiune — acțiunea pe care utilizatorul vrea cel mai probabil să o facă acum. Două primary buttons concurează vizual.

**Folosește secondary** pentru "Anulează" lângă primary, sau pentru acțiuni egale în importanță (rar). Nu pentru CTA principal.

**Folosește ghost** în contexte dense (table row actions, card footer cu 3-4 acțiuni). Reduce vizual zgomotul.

**Folosește danger** doar pentru acțiuni distructive ireversibile. Niciodată ca primary pe page.

**NU folosi:** lime ca background pentru secondary (pierde funcția de "rar accent"). Buttons cu icon prea decorativ (📊). Caps lock în label.

### Examples

1. **Top bar dashboard:** `[ + Adaugă firmă ]` (primary md) lângă `[ Exportă ]` (secondary md). Primary atrage spre acțiunea principală; export e secundar.
2. **Document detail modal footer:** `[ Anulează ]` (secondary md) + `[ Confirmă procesare ]` (primary md). Layout horizontal cu gap 12px.
3. **Landing hero:** `[ Începe gratis ]` (primary lg cu `shadows.glow.lime`) + `[ Vezi demo ]` (ghost lg). Glow lime atrage atenția exact unde vrei conversia.

---

## 2. Input Field

### Anatomy

`container` → `[label]` → `[input-wrapper [leading-icon?] [prefix?] [native-input] [suffix?] [trailing-icon?] [clear-button?]]` → `[helper-text | error-text]`

### Variants

`default` · `with-icon` (leading sau trailing) · `with-prefix-suffix` (text fix non-editable, ex: "MDL" suffix pe sumă) · `with-helper` (helper text descriptiv sub input).

Sizes: `sm` (36px), `md` (44px — default), `lg` (52px).

### States

`default` · `hover` · `focus` · `filled` · `error` · `disabled` · `success` · `readonly`

### Token Mapping

| Part / State | Property | Token |
|---|---|---|
| **label** | typography | `{label.default}` |
| | color | `{text.primary}` |
| | margin-bottom | `{spacing.2}` 8px |
| **input-wrapper default** | bg | `{bg.primary}` |
| | border | `1px solid {border.default}` |
| | radius | `{radius.md}` 10px |
| | shadow | `{shadows.inner.subtle}` |
| **input-wrapper hover** | border | `1px solid {border.strong}` |
| **input-wrapper focus** | border | `1.5px solid {text.primary}` (ink.600) |
| | shadow | `0 0 0 3px {accent.subtle}` (lime.50 ring) |
| **input-wrapper error** | border | `1.5px solid {feedback.danger.border}` |
| | shadow | `0 0 0 3px {feedback.danger.bg}` |
| **input-wrapper success** | border | `1.5px solid {feedback.success.border}` |
| **input-wrapper disabled** | bg | `{bg.tertiary}` |
| | border | `1px solid {border.subtle}` |
| **native-input** | typography | `{body.default}` 15px |
| | color | `{text.primary}` |
| **placeholder** | color | `{text.tertiary}` |
| **prefix/suffix** | typography | `{body.small}` |
| | color | `{text.secondary}` |
| **leading/trailing icon** | size | 18px (md), 16px (sm), 20px (lg) |
| | color | `{text.secondary}` |
| **helper-text** | typography | `{body.tiny}` 12px |
| | color | `{text.secondary}` |
| | margin-top | `{spacing.2}` 8px |
| **error-text** | typography | `{body.tiny}` |
| | color | `{feedback.danger.fg}` |

**Cifre tehnice exception:** pentru inputs care primesc IDNO (13 cifre) sau numere documente, override typography pe input să fie `{metric.technical}` (mono). Asta dă vizual consistency cu coloanele de tabel.

### Spacing Specs

| Size | Height | Padding-X | Gap icon→input | Label gap | Helper gap |
|---|---|---|---|---|---|
| sm | 36px | `{spacing.3}` 12px | `{spacing.2}` 8px | `{spacing.2}` 8px | `{spacing.2}` 8px |
| md | 44px | `{spacing.4}` 16px | `{spacing.2}` 8px | `{spacing.2}` 8px | `{spacing.2}` 8px |
| lg | 52px | `{spacing.5}` 20px | `{spacing.3}` 12px | `{spacing.2}` 8px | `{spacing.2}` 8px |

### Behavior

- Transition: `border-color {motion.duration.fast} {motion.easing.out}, box-shadow {motion.duration.fast} {motion.easing.out}`. Niciodată `all`.
- Focus ring (lime.50 outer glow) apare *în plus* față de border. Două layers de feedback la focus, foarte subtile.
- Error state shake animation deliberată evitată — feedback prin culoare + text e suficient și mai puțin agresiv (Calm > Excitement).
- Clear button apare doar când input are valoare ȘI hover/focus pe wrapper. Dispare când gol.
- Auto-formatting pentru cifre tehnice: IDNO se formatează `1004600012345 → 1004 6000 12345` cu grupare vizuală.
- Accessibility: `<label for="id">` mereu (nu placeholder ca label). `aria-invalid="true"` pe error, `aria-describedby` link la error-text.

### Usage Guidelines

**Folosește prefix/suffix** pentru unități fixe ("MDL", "TVA %") — utilizatorul nu tastează unitatea, e parte din semantic.

**Folosește icon leading** pentru clarificare semantic (search icon, calendar icon). Nu pentru decorație.

**NU folosi** placeholder ca singurul label — placeholder dispare la typing și screen readers îl tratează inconsistent. Label vizibil întotdeauna.

**NU pune** mai mult de 1 input pe linie în formulare contabile dense — utilizatorul tabulează vertical, nu orizontal.

### Examples

1. **Formular firmă nouă:** `Label "IDNO companie"` + input md cu typography mono override + helper "13 cifre, format XXXX XXXX XXXXX". Auto-format la typing.
2. **Caută documente:** input md cu leading-icon search + placeholder "Caută după furnizor, sumă, IDNO..." + clear button trailing când are valoare.
3. **Sumă manuală:** input sm cu suffix "MDL" + label "Sumă document" + typography mono. Validare error: "Sumă obligatorie".

---

## 3. Select Dropdown

### Anatomy

`trigger` (button-like) → `[label?]` → `panel` (floating) → `search-input?` → `option-list [option-item [checkbox? icon? label? meta?]]` → `[footer-actions?]`

### Variants

`single-select` · `multi-select` (cu checkboxes pe options) · `searchable` (cu search input în panel) · `grouped` (options grupate cu group-headers) · combinațiile lor.

Sizes: `sm`, `md` (default), `lg` — aliniate cu Input.

### States

Trigger: `default` · `hover` · `focus` · `open` · `disabled` · `error`
Option: `default` · `hover` · `selected` · `disabled` · `focused` (keyboard nav)

### Token Mapping

| Part / State | Property | Token |
|---|---|---|
| **trigger default** | (identic cu Input wrapper) | vezi `Input` |
| **trigger open** | border | `1.5px solid {text.primary}` |
| | shadow | `0 0 0 3px {accent.subtle}` |
| **trigger chevron** | size | 16px |
| | color | `{text.secondary}` |
| | transition | `transform {motion.duration.fast} {motion.easing.out}` |
| **trigger chevron open** | transform | `rotate(180deg)` |
| **panel** | bg | `{bg.elevated}` |
| | border | `1px solid {border.subtle}` |
| | radius | `{radius.md}` 10px |
| | shadow | `{shadows.md}` |
| | padding | `{spacing.2}` 8px (vertical) |
| | min-width | trigger width |
| | max-height | 320px (scroll) |
| **search-input** | (identic Input sm fără border) | bg: `{bg.tertiary}` |
| **option-item default** | bg | `transparent` |
| | text | `{text.primary}` |
| | typography | `{body.default}` |
| | padding | `{spacing.2} {spacing.3}` (8px 12px) |
| | radius | `{radius.sm}` 6px |
| **option-item hover** | bg | `{bg.tertiary}` |
| **option-item selected** | bg | `{accent.subtle}` lime.50 |
| | text | `{text.primary}` |
| | font-weight | medium |
| **option-item focused (keyboard)** | bg | `{bg.tertiary}` |
| | outline | `1px solid {border.focus}` (inset) |
| **option-item checkmark** | color | `{accent.hover}` lime.500 |
| | size | 16px |
| **group-header** | typography | `{label.small}` uppercase |
| | color | `{text.tertiary}` |
| | padding | `{spacing.3} {spacing.3}` |

### Spacing Specs

- Panel offset de la trigger: `{spacing.1}` 4px gap.
- Panel `transform-origin`: top (când opens jos) sau bottom (când opens sus) — origin-aware, nu center.
- Option item height: 36px (compact density).
- Gap între checkbox și label în option: `{spacing.2}` 8px.

### Behavior

- Open animation: `opacity 0 → 1, transform scale(0.97) → scale(1)`, duration `{motion.duration.fast}` 150ms, easing `{motion.easing.out}`.
- `transform-origin` setat dinamic (Radix `--radix-select-content-transform-origin` sau echivalent).
- Keyboard: Arrow Up/Down navighează options, Enter selectează, Esc închide, typing filter în searchable.
- Multi-select: nu se închide la selectare, doar la click în afară sau Esc. Trigger arată "3 selectate" sau primele 1-2 + "+2".
- Accessibility: trigger e `<button>` cu `aria-haspopup="listbox"`, `aria-expanded`, panel e `role="listbox"`, options sunt `role="option"` cu `aria-selected`.

### Usage Guidelines

**Folosește searchable** când options > 8. Sub 8, searchul e overhead.

**Folosește grouped** pentru categorizare logică — ex: select categorie cheltuială grupată după "Operaționale | Investiții | Salarii".

**NU folosi** select pentru 2-3 opțiuni — folosește Radio sau Segmented Tabs.

**NU folosi** select multi pentru tag-uri arbitrare — folosește Combobox/Tag input.

### Examples

1. **Filter categorie în tabel documente:** select md searchable, grouped pe tip cheltuială. Display "Toate categoriile" când nimic selectat, "Combustibil" când 1, "3 categorii" când multi.
2. **Selectare firmă activă (top nav):** select md cu trigger care arată numele firmei + IDNO mic dedesubt (mono). Option items afișează același pattern.
3. **Selectare lună export:** select sm cu options "Aprilie 2026", "Martie 2026"... — single select, fără search.

---

## 4. Checkbox & Radio

### Anatomy

**Checkbox:** `container` → `box` → `[checkmark | indeterminate-line]` → `[label]` → `[helper-text?]`
**Radio:** `container` → `circle` → `[dot]` → `[label]` → `[helper-text?]`

### Variants

Standalone (în formular) sau în context (table row selection, list multi-select). Size unic — UX research arată că checkbox-uri în mai multe size-uri creează inconsistență.

### States

`default` · `hover` · `checked` · `indeterminate` (checkbox only) · `focused` · `disabled` · `error`

### Token Mapping

| Part / State | Property | Token |
|---|---|---|
| **box default (checkbox)** | size | 18×18px |
| | bg | `{bg.primary}` |
| | border | `1.5px solid {border.strong}` |
| | radius | `{radius.xs}` 4px |
| **box hover** | border | `1.5px solid {text.primary}` |
| | bg | `{bg.tertiary}` |
| **box checked** | bg | `{accent.primary}` lime.400 |
| | border | `1.5px solid {accent.hover}` lime.500 |
| **box indeterminate** | (la fel ca checked, dar afișează linie orizontală) | |
| **checkmark / line** | color | `{text.onAccent}` ink.700 |
| | size | 12×12px (centrat în box) |
| **box focused** | shadow | `0 0 0 3px {accent.subtle}` |
| **box disabled** | bg | `{bg.tertiary}` |
| | border | `1px solid {border.subtle}` |
| **circle (radio)** | size | 18×18px |
| | radius | `{radius.full}` |
| | (rest identic cu checkbox) | |
| **dot (radio checked)** | size | 8×8px |
| | bg | `{text.onAccent}` ink.700 |
| | radius | `{radius.full}` |
| **label** | typography | `{body.default}` |
| | color | `{text.primary}` |
| **helper-text** | typography | `{body.tiny}` |
| | color | `{text.secondary}` |

### Spacing Specs

- Gap box→label: `{spacing.2}` 8px.
- Padding hit area: minimum 24px vertical (touch target).
- Gap între checkboxes într-un grup: `{spacing.3}` 12px vertical.
- Helper text indent: aliniat cu label (skip box width).

### Behavior

- Transition: `background-color {motion.duration.fast} {motion.easing.out}, border-color {motion.duration.fast} {motion.easing.out}`.
- Check animation: checkmark apare cu `clip-path` reveal de la stânga la dreapta, duration 200ms `ease-out`. Fără bounce.
- Indeterminate → checked tranziție: linia se transformă în checkmark cu morph (sau cross-fade subtle cu blur 1px).
- Keyboard: Space toggleează. Tab navighează între checkboxes; în radio-group, Arrow keys navighează între opțiuni.
- Accessibility: `<input type="checkbox">` nativ + label clickabil. Pentru custom: `role="checkbox"`, `aria-checked` (`true | false | mixed` pentru indeterminate).

### Usage Guidelines

**Checkbox** pentru: selecție multiplă, toggle independent (ex: "Sunt de acord"), select-all pattern în tabele.

**Radio** pentru: selecție exclusivă între 2-5 opțiuni vizibile simultan.

**NU folosi** radio pentru > 5 opțiuni — folosește Select.

**NU folosi** checkbox pentru "fie A fie B" — folosește Radio.

### Examples

1. **Table select-all:** checkbox în header, indeterminate când 1-46 din 47 selectate, checked când 47/47.
2. **Setting "Notificări email":** checkbox standalone cu label + helper "Primești rezumat zilnic la 18:00".
3. **Tip TVA în formular factură:** radio group cu opțiuni "20%" / "8%" / "0%" / "Scutit". 4 opțiuni vizibile, exclusiv.

---

## 5. Switch / Toggle

### Anatomy

`container` → `track` → `thumb` → `[label?]` → `[helper-text?]`

### Variants

Size unic (32×18px track, 14×14px thumb). Variants minore: cu label inline (label dreapta) sau stacked (label deasupra cu switch sub).

### States

`off` · `on` · `hover` · `focused` · `disabled`

### Token Mapping

| Part / State | Property | Token |
|---|---|---|
| **track off** | bg | `{core.colors.neutral.300}` |
| | width | 32px |
| | height | 18px |
| | radius | `{radius.full}` |
| **track on** | bg | `{accent.primary}` lime.400 |
| **track hover off** | bg | `{core.colors.neutral.400}` |
| **track hover on** | bg | `{accent.hover}` lime.500 |
| **thumb** | size | 14×14px |
| | bg | `{bg.primary}` white |
| | shadow | `{shadows.sm}` |
| | radius | `{radius.full}` |
| | offset (off) | 2px from left |
| | offset (on) | 16px from left |
| **focus** | shadow track | `0 0 0 3px {accent.subtle}` |
| **disabled** | track | `{bg.tertiary}` |
| | thumb | `{bg.secondary}` |

### Spacing Specs

- Track height: 18px, width: 32px. Thumb 14×14 cu 2px margin.
- Gap switch→label: `{spacing.3}` 12px.

### Behavior

- Thumb movement: `transform: translateX(14px)` la on, transition `transform {motion.duration.fast} {motion.easing.out}`.
- Track color tranzitie simultană cu thumb.
- Click pe label sau track toggleează.
- Keyboard: Space toggleează. Tab focusable.
- Accessibility: `role="switch"`, `aria-checked`.

### Usage Guidelines

**Folosește switch** pentru setting binary cu efect *imediat* — "Notificări active", "Mod întunecat".

**NU folosi** switch pentru selecție în formular care necesită save explicit — folosește Checkbox. Switch implică "apply on toggle".

**NU folosi** switch pentru opțiuni cu mai mult de 2 stări.

### Examples

1. **Settings → Notificări:** switch "Email rezumat zilnic" + helper "Primești la 18:00 fiecare zi lucrătoare". Toggle = save imediat.
2. **Dashboard density toggle:** switch "Comfortable" ↔ "Compact" pentru table density. Apply on toggle.

---

## 6. Textarea

### Anatomy

`container` → `[label]` → `textarea-element` → `[footer [helper-text | error-text] [character-count?]]`

### Variants

`default` · `auto-resize` (grows cu content până la max-height) · `with-character-count` (afișează "120/500").

### States

Identice cu Input: `default` · `hover` · `focus` · `error` · `disabled` · `success`.

### Token Mapping

Identic cu Input field. Diferențe:

| Part | Property | Token |
|---|---|---|
| **textarea-element** | min-height | 96px (3 rows) |
| | max-height (auto-resize) | 240px |
| | padding | `{spacing.3} {spacing.4}` (12px 16px) |
| | typography | `{body.default}` |
| | line-height | `{lineHeights.relaxed}` 1.5 |
| | resize | `none` (manual resize disabled; auto-resize controlled) |
| **character-count** | typography | `{body.tiny}` |
| | color | `{text.tertiary}` |
| | text-align | right |
| **character-count near-limit** (>90%) | color | `{feedback.warning.fg}` |
| **character-count over-limit** | color | `{feedback.danger.fg}` |

### Spacing Specs

- Padding intern 12px vertical / 16px horizontal.
- Footer (helper + char count): row, justify-between, margin-top `{spacing.2}` 8px.

### Behavior

- Auto-resize: JavaScript-based, height ajustat la `scrollHeight` la fiecare input.
- Character count actualizat live.
- Transition pe focus identic cu Input.
- Accessibility: `<textarea>` nativ cu `<label for>`.

### Usage Guidelines

**Folosește auto-resize** când conținutul e variabil (ex: notă pe document — poate fi 5 cuvinte sau 5 paragrafe).

**Folosește character-count** când există limit business (ex: max 500 caractere pentru descriere export).

**NU folosi** textarea pentru date structurate care încap în Input — păstrează textarea pentru free-form text.

### Examples

1. **Notă pe document:** textarea auto-resize, min 2 rows, fără char count. Helper: "Adaugă context pentru această tranzacție".
2. **Mesaj export:** textarea cu char count 0/500. Inclus în PDF-ul de export ca header.

---

## 7. Date Picker

### Anatomy

**Trigger:** `container` → `[label]` → `trigger-button [calendar-icon] [date-text]` → `[helper-text?]`
**Panel:** `header [prev-month-btn] [month-year-label] [next-month-btn]` → `weekday-row` → `day-grid [day-cell]` → `[preset-shortcuts?]` → `[footer-actions?]`

### Variants

`single-date` · `date-range` (start + end, două calendare side-by-side pe desktop).

### States

Trigger: identic cu Input.
Day cell: `default` · `hover` · `selected` · `in-range` (between start/end) · `range-start` · `range-end` · `today` · `disabled` (out of month, sau in past pentru constraints).

### Token Mapping

| Part / State | Property | Token |
|---|---|---|
| **trigger** | (identic cu Input wrapper) | |
| **date-text** | typography | `{metric.technical}` mono — date sunt cifre tehnice |
| | color | `{text.primary}` |
| **panel** | bg | `{bg.elevated}` |
| | border | `1px solid {border.subtle}` |
| | radius | `{radius.lg}` 14px |
| | shadow | `{shadows.lg}` |
| | padding | `{spacing.4}` 16px |
| | width | 320px (single) / 640px (range) |
| **panel header label** | typography | `{label.large}` |
| | color | `{text.primary}` |
| **prev/next button** | (Button ghost icon-only sm) | |
| **weekday-row label** | typography | `{label.small}` uppercase |
| | color | `{text.tertiary}` |
| **day-cell default** | size | 36×36px |
| | typography | `{metric.technical}` |
| | color | `{text.primary}` |
| | radius | `{radius.full}` |
| **day-cell hover** | bg | `{bg.tertiary}` |
| **day-cell today** | border | `1px solid {accent.primary}` |
| **day-cell selected** | bg | `{accent.primary}` lime.400 |
| | color | `{text.onAccent}` ink.700 |
| | font-weight | semibold |
| **day-cell in-range** | bg | `{accent.subtle}` lime.50 |
| | radius | `{radius.none}` (în interiorul range) |
| **day-cell range-start/end** | bg | `{accent.primary}` |
| | radius | half-rounded spre exterior |
| **day-cell disabled** | color | `{text.disabled}` |
| | cursor | `not-allowed` |
| **preset-shortcuts** | (vertical list de Button ghost sm) | |

### Spacing Specs

- Day cell grid: 7 columns, gap 2px între cells.
- Panel padding intern 16px.
- Gap header→weekdays→grid: `{spacing.3}` 12px.
- Preset shortcuts column (range picker): width 140px, separator 1px stânga.

### Behavior

- Panel open animation: `opacity 0 → 1, scale 0.97 → 1`, duration 200ms ease-out, transform-origin de la trigger.
- Day hover: bg transition 100ms ease-out.
- Range selection: prima dată selectată = start, hover pe alte days arată preview range (in-range subtle), a doua selectată = end + close.
- Preset shortcuts pentru contabilitate: "Luna curentă", "Luna trecută", "Trimestrul curent", "Anul curent", "An fiscal".
- Keyboard: Arrow keys navighează days, Enter selectează, Page Up/Down skip month, Home/End skip la început/sfârșit săptămână.
- Accessibility: `role="dialog"` panel, `aria-label="Selectează data"`. Day cells au `aria-label` cu data verbală ("Luni, 15 aprilie 2026").

### Usage Guidelines

**Folosește single-date** pentru: data document, scadență, data declarație.

**Folosește date-range** pentru: filtre tabel ("documente între X și Y"), perioade raport, perioade export.

**Critic pentru contabilitate:** preset-urile trebuie să fie *contextuale lunii curente* — "Luna trecută" e cel mai folosit preset (export lunar). Pune-l primul.

**NU folosi** native date input — UX inconsistent între browsere, lipsă preset-uri.

### Examples

1. **Filter tabel documente:** date-range cu preset-uri default "Luna trecută" preselectat (cel mai comun case). Display "Aprilie 2026" în trigger.
2. **Data document manual:** single-date pentru bonuri introduse manual când OCR nu citește data. Default = azi.
3. **Perioadă export:** date-range cu preset "Trimestrul curent". Display "01.01.2026 - 31.03.2026" în trigger cu typography mono.

---

## 8. Badge

### Anatomy

`container` → `[status-dot?]` → `label` → `[trailing-icon?]`

### Variants — status badges pentru documente

| Variant | Use case | Status |
|---|---|---|
| `pending` | Document primit, în procesare | În așteptare |
| `processing` | OCR + parsing în curs | Procesare |
| `processed` | Date extrase, așteaptă verificare | Procesat |
| `verified` | Contabilul a confirmat | Verificat |
| `exported` | Inclus în export lunar | Exportat |
| `error` | Procesare eșuată | Eroare |

Size: `sm` only (badges sunt mereu mici).

### Token Mapping

| Variant | bg | text | border | dot |
|---|---|---|---|---|
| **pending** | `{core.colors.neutral.100}` | `{text.secondary}` | none | `{core.colors.neutral.400}` |
| **processing** | `{feedback.info.bg}` | `{feedback.info.fg}` | none | `{feedback.info.border}` |
| **processed** | `{accent.subtle}` lime.50 | `{core.colors.lime.700}` | none | `{accent.primary}` |
| **verified** | `{feedback.success.bg}` | `{feedback.success.fg}` | none | `{feedback.success.border}` |
| **exported** | `{core.colors.ink.50}` | `{text.primary}` | none | `{text.primary}` |
| **error** | `{feedback.danger.bg}` | `{feedback.danger.fg}` | none | `{feedback.danger.border}` |

| Part | Property | Token |
|---|---|---|
| **container** | padding | `{spacing.1} {spacing.2}` (4px 8px) |
| | radius | `{radius.sm}` 6px |
| | typography | `{label.small}` uppercase, wider letter-spacing |
| **status-dot** | size | 6×6px |
| | radius | `{radius.full}` |
| | margin-right | `{spacing.1}` 4px |
| **trailing-icon** | size | 12px |
| | margin-left | `{spacing.1}` 4px |

### Behavior

- Static — fără hover state (badges sunt informative, nu interactive).
- Excepție: badge clicabil → adaugă hover bg darken 4% (rar utilizat, evită în general).
- Status-dot poate avea micro-pulse pentru "processing" (animation infinite, 1.5s, opacity 1 → 0.5 → 1).
- Accessibility: `role="status"` pentru badges informative, `aria-live="polite"` pentru status changes.

### Usage Guidelines

**Folosește** o singură badge per document în table — statusul cel mai relevant.

**NU folosi** badges pentru categorii — folosește Tag/Chip (categorii pot fi multiple, tags suportă removable).

**NU folosi** caps lock în label dacă deja `label.small` are uppercase via CSS — dublu uppercase = inconsistent.

### Examples

1. **Coloana Status în table documente:** badge "Procesat" (lime tinted) pentru documente cu date extrase, "Verificat" (success tinted) pentru cele confirmate de contabil.
2. **Sidebar count:** badge "12" (pending variant) lângă "Documente noi" în nav, semnalând count.

---

## 9. Tag / Chip

### Anatomy

`container` → `[leading-icon?]` → `label` → `[remove-button?]`

### Variants

`default` (lime accent subtle), `neutral`, `info`, `success`, `warning`, `danger` — color variants. Removable on/off.

Size: `sm` (28px height) sau `md` (32px height — default).

### Token Mapping

| Variant | bg | text | border (subtle outlined version) |
|---|---|---|---|
| **default (lime)** | `{accent.subtle}` | `{core.colors.lime.700}` | `1px solid {core.colors.lime.200}` |
| **neutral** | `{bg.tertiary}` | `{text.primary}` | `1px solid {border.default}` |
| **info** | `{feedback.info.bg}` | `{feedback.info.fg}` | `1px solid {feedback.info.border}` |
| **success** | `{feedback.success.bg}` | `{feedback.success.fg}` | `1px solid {feedback.success.border}` |
| **warning** | `{feedback.warning.bg}` | `{feedback.warning.fg}` | `1px solid {feedback.warning.border}` |
| **danger** | `{feedback.danger.bg}` | `{feedback.danger.fg}` | `1px solid {feedback.danger.border}` |

| Part | Property | Token |
|---|---|---|
| **container** | padding | `{spacing.1} {spacing.3}` (4px 12px) — md |
| | radius | `{radius.md}` 10px |
| | typography | `{label.default}` 13px medium |
| **leading-icon** | size | 14px |
| | margin-right | `{spacing.1}` 4px |
| **remove-button** | size | 14×14px |
| | margin-left | `{spacing.1}` 4px |
| | color | `{text.secondary}` |
| **remove-button hover** | color | `{feedback.danger.fg}` |

### Behavior

- Remove animation: `opacity 1 → 0, scale 1 → 0.95`, duration 150ms ease-out, apoi DOM removal cu margin collapse (transition 200ms).
- Keyboard: Backspace pe tag focused = remove (în context input multi-select).
- Accessibility: remove button e `<button aria-label="Elimină X">`.

### Usage Guidelines

**Folosește tag** pentru categorii multiple (un document poate avea tags "Combustibil" + "Decembrie 2025" + "Recurrent").

**Folosește removable** în context unde user-ul gestionează filtre active.

**NU folosi** tag pentru status — folosește Badge.

### Examples

1. **Filtre active deasupra tabel:** "Furnizor: Linella" × · "Categorie: Combustibil" × · "Aprilie 2026" × — toate removable.
2. **Categorie document:** tag default (lime tinted) cu icon mic și label "Combustibil". Click → filter table.

---

## 10. Avatar

### Anatomy

`container` → `[image | initials | placeholder-icon]` → `[status-dot?]`

### Variants

`image`, `initials` (fallback când lipsește imagine), `placeholder-icon` (fallback când lipsesc și inițialele).

Sizes: `xs` (20px), `sm` (28px), `md` (36px — default), `lg` (44px), `xl` (64px).

Status dot: optional, `online | away | offline | busy`.

### Token Mapping

| Part / Variant | Property | Token |
|---|---|---|
| **container** | radius | `{radius.full}` |
| | bg (fallback) | `{accent.subtle}` lime.50 |
| | overflow | hidden |
| **image** | object-fit | cover |
| **initials** | typography | varies cu size, semibold |
| | color | `{core.colors.lime.700}` |
| | text-transform | uppercase |
| **placeholder-icon** | size | 60% of container |
| | color | `{text.tertiary}` |
| **status-dot** | size | 25% of container |
| | border | `2px solid {bg.primary}` (white ring around) |
| | radius | `{radius.full}` |
| | position | bottom-right |
| | bg (online) | `{feedback.success.fg}` |
| | bg (away) | `{feedback.warning.fg}` |
| | bg (busy) | `{feedback.danger.fg}` |
| | bg (offline) | `{core.colors.neutral.400}` |

### Spacing Specs

| Size | Container | Initials font-size |
|---|---|---|
| xs | 20×20px | 9px |
| sm | 28×28px | 11px |
| md | 36×36px | 13px |
| lg | 44×44px | 16px |
| xl | 64×64px | 22px |

### Behavior

- Image lazy-load cu placeholder fallback (initials) afișat până la load.
- Image error → fallback la initials.
- Lipsa nume → fallback la placeholder-icon (user generic).
- Accessibility: `alt` cu numele persoanei. Dacă decorativ, `alt=""`.

### Usage Guidelines

**Folosește initials** pentru persoanele firmei (angajați care trimit bonuri pe Telegram + nume).

**Folosește image** când e disponibilă (din Telegram profile photo).

**Folosește xl** pentru profile pages. `md` default în table rows. `sm` în lists dense.

### Examples

1. **Coloana "Trimis de" în table documente:** avatar sm cu image din Telegram + nume "Andrei C." alături. Status dot omis în table (densitate).
2. **User menu top-right:** avatar md (image utilizator logged in) cu status dot online.
3. **Detail document modal:** avatar lg al persoanei care a trimis + numele + timestamp.

---

## 11. Card

### Anatomy

`container` → `[header [icon? title] [actions?]]` → `body` → `[footer]`

### Variants

| Variant | Use case |
|---|---|
| `default` | Cards standard în dashboard (KPI containers, info blocks) |
| `elevated` | Cards interactive (clicabile, hover state) |
| `interactive` | Cards care expand sau navighează la click |
| `accent-hero` | Hero card cu bg lime — exclusiv 1 per page |

### Token Mapping

| Variant / Part | Property | Token |
|---|---|---|
| **default container** | bg | `{bg.elevated}` |
| | border | `1px solid {border.subtle}` |
| | radius | `{radius.lg}` 14px |
| | shadow | `{shadows.sm}` |
| | padding | `{spacing.6}` 24px |
| **elevated** | shadow | `{shadows.md}` |
| **interactive default** | shadow | `{shadows.sm}` |
| | cursor | pointer |
| **interactive hover** | shadow | `{shadows.md}` |
| | transform | `translateY(-2px)` |
| | transition | `transform {motion.duration.default} {motion.easing.out}, box-shadow {motion.duration.default} {motion.easing.out}` |
| **accent-hero container** | bg | `{accent.primary}` lime.400 |
| | border | none |
| | radius | `{radius.xl}` 20px |
| | shadow | `{shadows.sm}` |
| | padding | `{spacing.8}` 32px (mai generos pentru hero) |
| | text-color | `{text.onAccent}` ink.700 |
| **header title** | typography | `{heading.h4}` 18px semibold |
| | color | `{text.primary}` |
| **header actions** | (Button ghost icon-only sm) | |
| **body** | typography | `{body.default}` |
| **footer** | padding-top | `{spacing.4}` 16px |
| | border-top | `1px solid {border.subtle}` |

### Spacing Specs

- Padding intern default 24px. Pe `accent-hero`: 32px (mai mult breathing room pentru numerele hero).
- Gap header→body: `{spacing.4}` 16px.
- Gap body→footer: `{spacing.4}` 16px.
- Gap între cards în grid: `{spacing.4}` 16px sau `{spacing.6}` 24px (preferred pentru dashboard).

### Behavior

- Interactive cards: hover ridicare cu translateY + shadow upgrade. Active: translateY(0) + scale(0.99).
- Pattern signature (din Prompt 1, decision: grid emergent + linii cu offset) apare ca SVG background pe `accent-hero` și ca utility background pe carduri elevate selectate. Pattern opacity 8-15%.
- Accessibility: interactive cards sunt `<button>` sau `<a>`, nu `<div onClick>`.

### Usage Guidelines

**Folosește accent-hero** pentru exact UN card per page — focal point (ex: "Documente luna asta: 247").

**Folosește default** pentru carduri informative statice.

**Folosește interactive** când întregul card e clicabil (ex: card "Vezi firma X" → naviga la detalii firmă).

**NU folosi** multiple accent-hero pe page — pierde funcția de focal point.

### Examples

1. **Dashboard top:** accent-hero card stânga ("247 documente • aprilie 2026" — metric.hero) + 3 default cards dreapta ("Cheltuieli totale: 184,520 MDL", "Verificate: 198", "În așteptare: 12").
2. **Lista firme:** grid de interactive cards, fiecare cu numele firmei, IDNO mono, count documente luna asta, mini status. Click pe card → page firmă.
3. **Detail document:** default card cu image bon stânga + extracted data dreapta (furnizor, sumă mono, TVA mono, dată mono).

---

## 12. Toast / Notification

### Anatomy

`container` → `[icon]` → `content [title? message]` → `[action-button?]` → `[close-button]`

### Variants

`success` · `warning` · `error` · `info` · `default` (neutral).

Cu action button sau fără. Auto-dismiss cu timer sau persistent (mai ales pentru error care necesită acțiune).

### States

`entering` · `visible` · `exiting` · `hovered` (pauză auto-dismiss).

### Token Mapping

| Variant / Part | Property | Token |
|---|---|---|
| **container default** | bg | `{bg.elevated}` |
| | border | `1px solid {border.default}` |
| | radius | `{radius.lg}` 14px |
| | shadow | `{shadows.md}` |
| | padding | `{spacing.4}` 16px |
| | min-width | 320px |
| | max-width | 480px |
| **success variant** | border-left | `4px solid {feedback.success.border}` |
| **warning variant** | border-left | `4px solid {feedback.warning.border}` |
| **error variant** | border-left | `4px solid {feedback.danger.border}` |
| **info variant** | border-left | `4px solid {feedback.info.border}` |
| **icon** | size | 20px |
| | color (variant-matched) | `{feedback.X.fg}` |
| **title** | typography | `{label.large}` semibold |
| | color | `{text.primary}` |
| **message** | typography | `{body.small}` |
| | color | `{text.secondary}` |
| **action-button** | (Button ghost sm sau secondary sm) | |
| **close-button** | (Button ghost icon-only sm) | |

### Spacing Specs

- Padding 16px.
- Gap icon→content: `{spacing.3}` 12px.
- Gap title→message: `{spacing.1}` 4px.
- Gap content→action: `{spacing.4}` 16px (action align right).
- Toast stack gap vertical: `{spacing.2}` 8px.

### Behavior

- Enter animation: `translateY(100%) opacity(0) → translateY(0) opacity(1)`, duration `{motion.duration.slow}` 400ms, easing `{motion.easing.out}`.
- Use CSS transitions, NU keyframes (Sonner principle — interruptibility pentru toasts care apar rapid).
- Auto-dismiss default 5s (10s pentru error variants). Pauză la hover.
- Swipe-to-dismiss pe mobile cu velocity-based threshold (Math.abs(distance)/time > 0.11).
- Stack: max 3 toasts vizibile, restul queued.
- Accessibility: `role="status"` pentru success/info, `role="alert"` pentru error/warning. `aria-live="polite"` sau `assertive` corespunzător.

### Usage Guidelines

**Folosește toast** pentru feedback la acțiuni — confirmation, error, sync status.

**NU folosi** toast pentru info pe care utilizatorul *trebuie* să o vadă — folosește Modal sau inline alert.

**NU folosi** toast cu acțiuni distructive (fără undo) — folosește Modal de confirmare.

**Folosește acțiune undo** când posibil ("Document șters. Undo?") — pattern superior confirmării prealabile.

### Examples

1. **Export reușit:** success toast cu icon check, title "Export complet", message "247 documente exportate în decembrie-2025.xlsx", action "Deschide fișier".
2. **Eroare procesare:** error toast persistent (no auto-dismiss), title "Procesare eșuată pentru #1247", message "Imagine prea închisă", action "Vezi document".
3. **Undo pattern:** default toast după ștergere, message "Document șters", action "Anulează" (5s window).

---

## 13. Modal / Dialog

### Anatomy

`overlay` → `dialog [header [title close-button]] [body] [footer [secondary-action primary-action]]`

### Variants

Sizes: `sm` (400px), `md` (560px — default), `lg` (760px).

Tipuri: `confirmation` (mini, focused), `form` (input-uri), `content` (display informații, ex: detail document).

### States

`entering` · `visible` · `exiting`.

### Token Mapping

| Part | Property | Token |
|---|---|---|
| **overlay** | bg | `rgba(13, 47, 40, 0.5)` (ink-tinted) |
| | backdrop-filter | `blur(4px)` |
| | z-index | `{zIndex.overlay}` 300 |
| **dialog container** | bg | `{bg.elevated}` |
| | radius | `{radius.xl}` 20px |
| | shadow | `{shadows.lg}` |
| | z-index | `{zIndex.modal}` 400 |
| | max-height | `90vh` |
| **header** | padding | `{spacing.6} {spacing.6} {spacing.4}` |
| | border-bottom | `1px solid {border.subtle}` (când body scrollează) |
| **header title** | typography | `{heading.h2}` 24px semibold |
| | color | `{text.primary}` |
| **header close-button** | (Button ghost icon-only md) | top-right |
| **body** | padding | `{spacing.6}` 24px |
| | overflow-y | auto |
| **footer** | padding | `{spacing.4} {spacing.6}` |
| | border-top | `1px solid {border.subtle}` |
| | display | flex, justify-end, gap `{spacing.3}` 12px |

### Spacing Specs

- Min margin de la viewport edge: `{spacing.8}` 32px (desktop), 0 fullscreen pe mobile.
- Padding header/body/footer 24px horizontal.
- Vertical: header 24/16, body 24, footer 16/24.

### Behavior

- Enter animation: overlay fade 200ms, dialog `opacity(0) scale(0.95) → opacity(1) scale(1)` 250ms ease-out, transform-origin `center` (modale stay centered — vezi design-engineering note).
- Exit: reverse, 150ms (faster than enter — design-engineering: asymmetric timing).
- Focus trap: focus mutat la primul element focusable în dialog, Tab/Shift+Tab loop intern.
- Esc închide (unless dialog confirmation cu pierdere date — confirmă prima).
- Click overlay închide (configurabil).
- Body scroll lock pe document când modal open.
- Accessibility: `role="dialog"` (sau `alertdialog` pentru confirmation), `aria-labelledby` la title, `aria-modal="true"`.

### Usage Guidelines

**Folosește modal** pentru acțiuni care necesită context fără să părăsești page-ul curent.

**Folosește sm confirmation** pentru "Ești sigur că vrei să ștergi?" — primary danger, secondary cancel.

**Folosește md form** pentru "Adaugă firmă nouă", "Editează document".

**Folosește lg content** pentru "Detaliu document" cu image preview + extracted data side-by-side.

**NU folosi** modal pentru flow-uri lungi (>5 fields complex) — folosește page dedicat sau drawer.

**NU folosi** modal peste modal — refactor flow-ul.

### Examples

1. **Confirmare ștergere:** sm modal, title "Șterge documentul?", body "Această acțiune nu poate fi anulată. Documentul #1247 va fi eliminat permanent.", footer secondary "Anulează" + danger "Șterge".
2. **Adaugă firmă:** md modal cu form (input IDNO, input nume, select tip activitate, input cod fiscal opțional).
3. **Detaliu document:** lg modal — stânga thumbnail bon (zoomable), dreapta extracted data în card-uri (furnizor, sumă mono, TVA breakdown mono, dată mono, categorie tag, status badge), footer "Verifică" primary + "Editează" secondary.

---

## 14. Tooltip

### Anatomy

`trigger` (element parent) → `tooltip-content [text] [arrow]`

### Variants

Position: `top` (default) · `right` · `bottom` · `left`. Auto-flip dacă nu încape în viewport.

### States

`hidden` · `entering` · `visible` · `exiting`.

### Token Mapping

| Part | Property | Token |
|---|---|---|
| **tooltip-content** | bg | `{core.colors.ink.700}` |
| | color | `{text.inverse}` white |
| | typography | `{body.tiny}` 12px |
| | padding | `{spacing.2} {spacing.3}` (8px 12px) |
| | radius | `{radius.sm}` 6px |
| | shadow | `{shadows.md}` |
| | max-width | 240px |
| | z-index | `{zIndex.tooltip}` 600 |
| **arrow** | size | 8×8px (rotated square) |
| | bg | `{core.colors.ink.700}` |

### Spacing Specs

- Gap tooltip→trigger: `{spacing.2}` 8px.
- Arrow centrat pe trigger (sau pe edge dacă tooltip e shifted).

### Behavior

- Show delay: 500ms (prevent accidental).
- **Skip delay on subsequent:** dacă alt tooltip a fost open în ultimele 500ms, următoarele apar instant (design-engineering principle).
- Enter animation: `opacity 0 → 1, scale 0.95 → 1`, duration 125ms ease-out, transform-origin = side opus față de poziție (tooltip top → origin bottom).
- Skip animation pe subsequent tooltips (`transition-duration: 0ms`).
- Hide delay: 0ms (instant disappear pe mouse leave).
- Accessibility: `role="tooltip"`, `aria-describedby` pe trigger. Tooltip apare și pe focus (keyboard), nu doar hover.

### Usage Guidelines

**Folosește tooltip** pentru informație contextuală scurtă — explicații pe icon buttons, abrevieri, status hints.

**NU folosi** tooltip pentru informație critică — utilizatorii pe touch devices nu o vor vedea.

**NU folosi** tooltip cu conținut interactiv (link-uri, butoane) — folosește Popover.

**Folosește pe icon-only buttons** întotdeauna (accessibility — screen reader-ul citește label-ul din tooltip).

### Examples

1. **Icon button în table:** "Editează document" tooltip pe icon edit, "Șterge document" pe icon trash.
2. **IDNO label:** tooltip "Numărul de identificare al companiei (13 cifre)" la hover pe IDNO label în formulare.
3. **Status badge:** tooltip "Procesat de AI, așteaptă verificare manuală" la hover pe badge "Procesat".

---

## 15. Empty State

### Anatomy

`container` → `illustration` → `heading` → `description` → `[action-button]`

### Variants

`page-empty` (full page, ex: "Niciun document încă"), `card-empty` (în interior card), `table-empty` (în interior table body).

### Token Mapping

| Part | Property | Token |
|---|---|---|
| **container** | text-align | center |
| | padding | `{spacing.10}` 40px (page) / `{spacing.6}` 24px (card) |
| | max-width | 480px (centered) |
| **illustration** | size | 120×120px (page) / 80×80px (card) |
| | margin-bottom | `{spacing.5}` 20px |
| | color | `{text.tertiary}` |
| **heading** | typography | `{heading.h3}` 20px semibold |
| | color | `{text.primary}` |
| | margin-bottom | `{spacing.2}` 8px |
| **description** | typography | `{body.default}` 15px |
| | color | `{text.secondary}` |
| | margin-bottom | `{spacing.5}` 20px |
| **action-button** | (Button primary md) | |

### Behavior

- Static. Nu necesită animation.
- Excepție: illustration poate avea micro-motion subtle dacă reprezintă "pending action" (ex: bot Telegram cu mesaj pulsating subtle).

### Usage Guidelines

**Critic: empty state e oportunitate de onboarding.** Nu doar "Niciun rezultat" — explică ce ar trebui să se întâmple și cum.

**Folosește illustration simplă** — line icon mare, nu ilustrații complexe (mențin Calm aesthetic).

**Folosește action button** când acțiunea e clară.

**NU folosi** empty state plictisitor pe pagina principală — primul rezultat al utilizatorului trebuie să fie satisfăcător.

### Examples

1. **Dashboard, prima logare:** illustration bot Telegram (line icon), heading "Trimite primul bon prin Telegram", description "Adaugă prima firmă, apoi invită bot-ul `@NotMessyBot` în grupul ei.", action "Adaugă firmă" (primary lg).
2. **Table cu filtre fără rezultate:** illustration search, heading "Niciun document găsit", description "Încearcă să modifici filtrele sau perioada.", action "Resetează filtre" (ghost md).
3. **Pagina firmă fără documente:** illustration document gol, heading "Documente vor apărea aici", description "Toate bonurile trimise în grupul Telegram al acestei firme vor fi procesate automat.", action "Vezi instrucțiuni" (ghost md).

---

## 16. Loading States

### Anatomy & Variants

Patru sub-componente:

**A. Spinner** — circular indicator pentru încărcări scurte (<3s).
**B. Skeleton** — placeholder gri pentru conținut în loading (mai bun perceptual decât spinner pentru data grids).
**C. Progress bar** — determinate, pentru operații cu progress cunoscut (export, upload).
**D. Indeterminate progress** — linear animation pentru operații fără progress cunoscut.

### Token Mapping

#### A. Spinner

| Part | Property | Token |
|---|---|---|
| **container** | size | sm 16px / md 24px / lg 40px |
| | color | `{text.secondary}` (default) sau `{accent.primary}` (branded) |
| | stroke-width | 2px (sm/md), 3px (lg) |

#### B. Skeleton

| Part | Property | Token |
|---|---|---|
| **container** | bg | `{bg.tertiary}` |
| | radius | inherits din parent (match shape — circle pentru avatar, lg pentru card) |
| | animation | shimmer gradient `linear-gradient` |

#### C. Progress bar

| Part | Property | Token |
|---|---|---|
| **track** | bg | `{bg.tertiary}` |
| | height | 6px (sm) / 8px (md) |
| | radius | `{radius.full}` |
| **fill** | bg | `{accent.primary}` lime.400 |
| | radius | `{radius.full}` |
| | transition | `width {motion.duration.default} {motion.easing.out}` |
| **label** (procent) | typography | `{metric.technical}` mono — "67%" |

#### D. Indeterminate progress

| Part | Property | Token |
|---|---|---|
| **track** | (același) | |
| **fill** | bg | `linear-gradient` lime.400 cu 30% width, sliding |
| | animation | `slide 1.5s linear infinite` |

### Behavior

- Spinner rotation: 0.8s linear infinite. **Fast spin** intentional — fast spinner = perceived faster load.
- Skeleton shimmer: gradient `neutral.100 → neutral.50 → neutral.100` slide 1.5s linear infinite.
- Progress bar fill: smooth transition la fiecare update. Niciodată micșorat (one-way only).
- Indeterminate slide: `translateX(-100%) → translateX(400%)` 1.5s linear infinite.
- **Critic:** dacă loading durează <300ms, nu afișa loading state deloc — flash-ul e mai distractiv decât așteptarea.
- Pentru >300ms și <3s: skeleton.
- Pentru >3s: skeleton + progress bar dacă există progress știut.
- Accessibility: `role="status"` cu `aria-label="Loading..."` (sau context-specific). `aria-live="polite"`.

### Usage Guidelines

**Folosește skeleton** pentru tabele, card lists, paginated content — utilizatorul vede structura înainte de date, percepție de viteză.

**Folosește spinner** pentru acțiuni inline (button submit, save).

**Folosește progress bar** pentru export, upload, batch operation cu progress cunoscut.

**Folosește indeterminate** pentru "syncing" sau operații lungi fără progress cunoscut.

**NU folosi** multiple spinners pe ecran simultan.

### Examples

1. **Table documente loading:** 10 rows skeleton (avatar circle + 2 text bars per row).
2. **Export în curs:** progress bar md cu label "247/247 documente • 67%" (mono), action "Anulează export".
3. **Procesare OCR pe document:** spinner sm lângă "Procesare..." text în card.

---

## 17. Table

### Anatomy

`container` → `[toolbar [search-input filters bulk-actions density-toggle]]` → `table [header [select-all-checkbox column-headers]] [body [row [select-checkbox cells]]] [empty-state | loading-state]` → `[pagination]`

### Variants

`density`: `comfortable` (48px row) sau `compact` (36px row) — toggle în toolbar.

### States

Row: `default` · `hover` · `selected` · `focused`
Header column: `default` · `hover` · `sorted-asc` · `sorted-desc`

### Token Mapping

| Part / State | Property | Token |
|---|---|---|
| **container** | bg | `{bg.primary}` |
| | border | `1px solid {border.subtle}` |
| | radius | `{radius.lg}` 14px |
| | overflow | hidden |
| **toolbar** | padding | `{spacing.4}` 16px |
| | border-bottom | `1px solid {border.subtle}` |
| | bg | `{bg.secondary}` |
| **header row** | bg | `{bg.secondary}` neutral.50 |
| | height | 44px |
| | position | sticky, top 0 |
| | border-bottom | `1px solid {border.default}` |
| **header cell** | typography | `{label.small}` uppercase wider |
| | color | `{text.tertiary}` |
| | padding | `{spacing.3} {spacing.4}` |
| | cursor (sortable) | pointer |
| **header cell hover** | bg | `{bg.tertiary}` |
| | color | `{text.primary}` |
| **header cell sorted** | color | `{text.primary}` |
| | + sort-indicator | icon arrow |
| **body row default** | bg | `{bg.primary}` |
| | border-bottom | `1px solid {border.subtle}` |
| | height | 48px (comfortable) / 36px (compact) |
| **body row hover** | bg | `{bg.secondary}` |
| **body row selected** | bg | `{accent.subtle}` lime.50 |
| **body row focused (keyboard)** | outline | `2px solid {border.focus}` inset |
| **cell default** | padding | `{spacing.3} {spacing.4}` |
| | typography | `{body.small}` 13px |
| | color | `{text.primary}` |
| **cell numeric (sume, IDNO, doc#, date)** | typography | `{metric.technical}` mono 13px |
| | text-align | right (sume) / left (IDNO, doc#) |
| **cell thumbnail (image bon)** | size | 32×40px (compact) / 40×48px (comfortable) |
| | radius | `{radius.xs}` 4px |
| | object-fit | cover |
| **cell badge container** | (Badge component) | |
| **cell avatar+name** | gap | `{spacing.2}` 8px |
| | typography (name) | `{body.small}` |
| **cell actions** | (Button ghost icon-only sm × 2-3) | |
| | gap | `{spacing.1}` 4px |
| | opacity | 0 default, 1 on row hover |

### Spacing Specs

- Padding cell vertical: 12px (comfortable) / 6px (compact). Horizontal 16px.
- Thumbnail bon column: 56px wide (comfortable) / 48px (compact).
- Actions column: 96px wide, sticky right (optional).
- Select column: 48px wide cu checkbox centrat.

### Behavior

- Sticky header pe scroll vertical.
- Sort: click pe header sortable toggle asc → desc → none.
- Row selection: checkbox click selectează doar acel row. Shift+click selectează range. Select-all header.
- Density toggle: smooth transition height (200ms ease-out) — vezi design-engineering pentru asymmetric.
- Actions reveal on row hover (opacity 0 → 1, fade 150ms).
- Empty state când zero rows. Loading state când fetch (10 skeleton rows).
- Pagination integrată în footer container.
- Accessibility: `<table>` semantic. `<th scope="col">` în header. Sortable headers cu `aria-sort="ascending|descending|none"`. Row selection cu `aria-selected`. Keyboard nav: Tab între cells, Arrow keys între rows.

### Usage Guidelines

**Folosește table** pentru date structurate care necesită comparare verticală (multe documente, fiecare cu același set de fields).

**Cifre tehnice obligatoriu mono** — sume, IDNO, doc#, date.

**Sume right-aligned** pentru comparare cu alte sume.

**Default density comfortable** pentru utilizatori noi. Compact pentru power users (poate fi pref persistată per user).

**Acțiuni hidden pe hover** pentru a reduce zgomot vizual la scan rapid.

**NU folosi** table pentru list de item-uri non-structurate — folosește Card grid.

### Examples

1. **Documente luna asta:** table comfortable, columns [Checkbox · Thumbnail · Furnizor · Categorie (tag) · Sumă (mono right) · TVA (mono right) · Data (mono) · Trimis de (avatar+name) · Status (badge) · Actions]. 47 rows, sticky header, sort pe Data desc default.
2. **Listă firme:** table compact, columns [Nume firmă · IDNO (mono) · Documente luna asta (mono right) · Total cheltuieli (mono right) · Status · Actions].
3. **Audit log:** table compact, columns [Timestamp (mono) · User (avatar+name) · Acțiune · Document # (mono) · IP (mono)]. Mono pe tot ce e cifră tehnică.

---

## 18. KPI Tile / Metric Card

### Anatomy

`container` → `[icon? label]` → `metric-value` → `[trend [arrow value comparison-label]]` → `[sparkline?]`

### Variants

`default` (white card), `accent-hero` (lime bg — focal point), `inverse` (ink-600 bg).

### Token Mapping

| Variant / Part | Property | Token |
|---|---|---|
| **default container** | bg | `{bg.elevated}` |
| | border | `1px solid {border.subtle}` |
| | radius | `{radius.lg}` 14px |
| | shadow | `{shadows.sm}` |
| | padding | `{spacing.6}` 24px |
| **accent-hero container** | bg | `{accent.primary}` lime.400 |
| | radius | `{radius.xl}` 20px |
| | padding | `{spacing.8}` 32px |
| | text default | `{text.onAccent}` ink.700 |
| **label** | typography | `{label.default}` 13px medium |
| | color | `{text.secondary}` (default) / `{text.onAccent}` opacity 0.8 (accent-hero) |
| | margin-bottom | `{spacing.3}` 12px |
| **metric-value (default)** | typography | `{metric.large}` 40px display bold |
| | color | `{text.primary}` |
| **metric-value (accent-hero)** | typography | `{metric.hero}` 64px display bold |
| | color | `{text.onAccent}` |
| **trend container** | display | flex, align-center, gap `{spacing.2}` |
| | margin-top | `{spacing.3}` 12px |
| **trend arrow** | size | 16px |
| | color (positive) | `{chart.positive}` |
| | color (negative) | `{chart.negative}` |
| **trend value** | typography | `{metric.technical}` mono 13px medium |
| | color (positive) | `{chart.positive}` |
| | color (negative) | `{chart.negative}` |
| **trend comparison-label** | typography | `{body.tiny}` |
| | color | `{text.tertiary}` |
| **sparkline** | height | 32px |
| | stroke | `{accent.primary}` (default) / `{text.onAccent}` (accent-hero) |
| | stroke-width | 1.5px |
| | margin-top | `{spacing.4}` 16px |

### Spacing Specs

- Padding intern 24px (default) / 32px (accent-hero).
- Gap label→metric: 12px.
- Gap metric→trend: 12px.
- Gap trend→sparkline: 16px.

### Behavior

- Static în general. Sparkline poate avea entry animation (clip-path reveal stânga→dreapta, 600ms ease-out) la load.
- Trend arrow rotation: `transform: rotate(180deg)` pentru down vs up — un singur icon, două orientări.
- Accent-hero may include pattern signature (grid emergent) ca SVG background subtle în spatele metricii.
- Accessibility: `role="region"` cu `aria-label` descriptiv ("Documente aprilie 2026: 247, în creștere cu 8% față de martie").

### Usage Guidelines

**Folosește accent-hero** pentru metrica principală a pagini (exclusiv 1 per ecran).

**Folosește default** pentru metrici secundare în grid (3-4 lângă accent-hero).

**Folosește trend** când comparația temporală adaugă context — luna trecută, anul trecut.

**Folosește sparkline** doar când există trend longitudinal interesant (ultimele 7-12 puncte).

**NU folosi** mai multe accent-hero pe page.

**NU folosi** metric.hero (64px) pe default card — păstrează pentru accent-hero exclusiv.

### Examples

1. **Dashboard top hero:** accent-hero "Documente aprilie 2026", value "247" (metric.hero), trend "↑ 8% vs martie" (mono positive), sparkline subtle alb pe lime.
2. **KPI grid secundar:** 3 default cards lângă hero — "Total cheltuieli: 184,520.50 MDL" (metric.large mono pe sumă), "Verificate: 198", "În așteptare: 12".
3. **Card firmă în lista firme:** default card cu label "Cheltuieli luna asta", value "12,450 MDL" (metric.default sans + mono ar funcționa — alegerea e sans aici pentru că e overview, nu detaliu).

---

## 19. Pagination

### Anatomy

`container` → `[total-count]` → `[page-size-select]` → `controls [first-btn prev-btn page-numbers next-btn last-btn]` → `[jump-to-page-input]`

### Variants

`default` (cu toate elementele), `compact` (doar prev/next + current page).

### Token Mapping

| Part | Property | Token |
|---|---|---|
| **container** | padding | `{spacing.4} {spacing.6}` |
| | border-top | `1px solid {border.subtle}` |
| | bg | `{bg.secondary}` |
| | display | flex, justify-between |
| **total-count** | typography | `{body.small}` |
| | color | `{text.secondary}` |
| **page-size-select** | (Select component sm) | |
| **page-number button** | (Button ghost icon-only sm — 32×32) | |
| | typography | `{metric.technical}` mono 13px |
| **page-number button active** | bg | `{accent.subtle}` lime.50 |
| | color | `{text.primary}` |
| | font-weight | semibold |
| **prev/next button** | (Button ghost icon-only sm) | |
| **prev/next button disabled** | (Button disabled state) | |
| **jump-to-page-input** | (Input sm, width 56px) | typography mono |

### Spacing Specs

- Gap între page buttons: `{spacing.1}` 4px.
- Gap între secțiuni (count | controls | jump): `{spacing.4}` 16px.

### Behavior

- Page numbers visible: max 7 (current + 2 before/after + first/last cu ellipsis dacă gap).
- Click page number → fetch + scroll top.
- Keyboard: Tab navighează, Enter activează, Arrow keys între page numbers.
- Accessibility: `nav aria-label="Pagination"`. Page buttons cu `aria-current="page"` pe activ.

### Usage Guidelines

**Folosește default** pe table cu >50 rezultate.

**Folosește compact** când spațiu limitat (sidebar list, mobile).

**Default page size:** 25 (good for compact density), opțiuni 25/50/100.

**Critic pentru contabilitate:** page size mare (100) pentru contabili power-users care vor să vadă tot lunarul fără paginat.

### Examples

1. **Table documente footer:** "247 documente • Afișează 25 / 50 / 100 • Page 1 of 10 • [<] [1] [2] [3] [4] ... [10] [>] • Sări la pagina [__]".
2. **Compact pe mobile:** "Page 3 of 10 [<] [>]" doar.

---

## 20. Sidebar Navigation

### Anatomy

`container` → `header [logo workspace-switcher]` → `nav-sections [section [section-label] [nav-item [icon label badge?] [submenu]]]` → `footer [user-menu collapse-toggle]`

### Variants

`expanded` (default, 240px width), `collapsed` (64px width, icon-only).

### States

Nav-item: `default` · `hover` · `active` · `focused`

### Token Mapping

| Part / State | Property | Token |
|---|---|---|
| **container** | bg | `{bg.secondary}` neutral.50 |
| | border-right | `1px solid {border.subtle}` |
| | width | 240px (expanded) / 64px (collapsed) |
| | transition | `width {motion.duration.default} {motion.easing.out}` |
| **header** | padding | `{spacing.5} {spacing.4}` |
| | border-bottom | `1px solid {border.subtle}` |
| **logo** | size | 32×32 (icon mark din lockup) |
| **workspace-switcher** | (Select trigger style, ghost) | |
| | label | numele contabilului + count firme mono |
| **section-label** | typography | `{label.small}` uppercase wider |
| | color | `{text.tertiary}` |
| | padding | `{spacing.4} {spacing.4} {spacing.2}` |
| **nav-item default** | padding | `{spacing.2} {spacing.4}` |
| | height | 40px |
| | border-radius | `{radius.md}` 10px |
| | color | `{text.secondary}` |
| | margin | `{spacing.1}` (vertical) `{spacing.3}` (horizontal) |
| **nav-item hover** | bg | `{bg.tertiary}` |
| | color | `{text.primary}` |
| **nav-item active** | bg | `{accent.subtle}` lime.50 |
| | color | `{text.primary}` |
| | font-weight | semibold |
| | + indicator | 3px lime.400 left border |
| **nav-item icon** | size | 18px |
| | margin-right | `{spacing.3}` 12px |
| **nav-item label** | typography | `{body.default}` 15px |
| **nav-item badge** | (Badge sm) | margin-left auto |
| **footer** | padding | `{spacing.4}` |
| | border-top | `1px solid {border.subtle}` |
| **user-menu** | (Avatar md + name + dropdown chevron) | |
| **collapse-toggle** | (Button ghost icon-only sm) | |

### Spacing Specs

- Padding container intern 12px horizontal (nav items au margin 12px ca să nu lipească de margine).
- Nav item height 40px (touch-friendly).
- Gap între sections: `{spacing.4}` 16px.

### Behavior

- Collapse animation: width 240 → 64px transition 250ms ease-out. Labels fade out parallel (opacity 1 → 0 150ms).
- Tooltips pe nav items când collapsed (label din tooltip).
- Active state visual indicator: lime accent subtle + left border lime.400 3px.
- Counter badges pentru "documente noi" — live updated, pulse animation subtle la increment.
- Submenu expand: chevron rotate 180deg, items slide-in cu stagger 30ms.
- Accessibility: `<nav aria-label="Main navigation">`. Active item cu `aria-current="page"`.

### Usage Guidelines

**Folosește expanded** default pe desktop ≥1280px.

**Folosește collapsed** pe desktop <1280px sau user preference.

**Folosește counter badges** pentru "acțiuni necesare" — documente neverificate, erori de revizuit. Nu pentru count general.

**NU folosi** mai mult de 7 nav items principale (Miller's law). Grupează în secțiuni.

### Examples

1. **Sidebar expanded:** Header [Logo + Workspace switcher "Maria Țurcanu • 11 firme"], Section "Principal" → "Dashboard" / "Documente" (badge 12) / "Firme" / "Export", Section "Setări" → "Cont" / "Notificări" / "Echipa", Footer [Avatar + dropdown].
2. **Sidebar collapsed:** Doar iconuri cu tooltips. Lățime 64px.

---

## 21. Tabs

### Anatomy

`container` → `tab-list [tab [icon? label badge?]]` → `tab-panel`

### Variants

`line` (underline indicator pe tab activ — default, formal), `segmented` (pill background pe tab activ — playful, dense).

### States

Tab: `default` · `hover` · `active` · `focused` · `disabled`

### Token Mapping

#### Line tabs

| Part / State | Property | Token |
|---|---|---|
| **tab-list** | border-bottom | `1px solid {border.default}` |
| | gap | `{spacing.2}` 8px |
| **tab default** | padding | `{spacing.3} {spacing.4}` (12px 16px) |
| | typography | `{label.large}` 14px medium |
| | color | `{text.secondary}` |
| | border-bottom | `2px solid transparent` |
| | margin-bottom | -1px (overlap border-bottom-ul tab-list) |
| **tab hover** | color | `{text.primary}` |
| **tab active** | color | `{text.primary}` |
| | font-weight | semibold |
| | border-bottom | `2px solid {accent.primary}` lime.400 |
| **tab disabled** | color | `{text.disabled}` |

#### Segmented tabs

| Part / State | Property | Token |
|---|---|---|
| **tab-list** | bg | `{bg.tertiary}` |
| | radius | `{radius.md}` 10px |
| | padding | `{spacing.1}` 4px |
| | display | inline-flex |
| **tab default** | padding | `{spacing.2} {spacing.4}` (8px 16px) |
| | radius | `{radius.sm}` 6px |
| | typography | `{label.default}` 13px medium |
| | color | `{text.secondary}` |
| **tab active** | bg | `{bg.primary}` white |
| | color | `{text.primary}` |
| | shadow | `{shadows.xs}` |
| **tab active indicator slide** | transition | `transform {motion.duration.fast} {motion.easing.out}` |

### Spacing Specs

- Line tabs gap 8px între, padding 12/16.
- Segmented tabs padding container 4px, padding tab 8/16.

### Behavior

- Line tab indicator: underline transition pe activ change — width și position smooth, 200ms ease-out.
- **Advanced pattern (clip-path):** pentru segmented tabs cu color transitions perfecte, duplicate tab-list ca "active layer" și clip cu `clip-path: inset()` ajustat pe activ — vezi design-engineering note.
- Tab panel content: nu animăm tranziția între panels (Calm > Excitement), doar render swap.
- Keyboard: Tab focus pe tablist, Arrow Left/Right între tabs, Enter/Space activează.
- Accessibility: `role="tablist"`, `role="tab"` cu `aria-selected`, `role="tabpanel"` cu `aria-labelledby` link la tab.

### Usage Guidelines

**Folosește line tabs** pentru navigare între views distincte cu conținut diferit (Detalii / Istorie / Audit log pe page firmă).

**Folosește segmented tabs** pentru toggle între views ale aceluiași content (densitate Comfortable/Compact, sortare A-Z/Z-A).

**NU folosi** tabs pentru mai mult de 5 opțiuni — folosește Select sau secondary navigation.

### Examples

1. **Page firmă:** line tabs [Documente · Detalii · Echipă · Setări].
2. **Filter view documente:** segmented tabs [Toate · Procesate · Verificate · În eroare] — count badges per tab.

---

## 22. Breadcrumb

### Anatomy

`container` → `[item [link | text] separator]` → `last-item (current page)`

### Token Mapping

| Part | Property | Token |
|---|---|---|
| **container** | typography | `{body.small}` 13px |
| | display | flex, align-center, gap `{spacing.2}` |
| | padding | none (inherits page padding) |
| **item link** | color | `{text.secondary}` |
| | text-decoration | none |
| **item link hover** | color | `{text.primary}` |
| | text-decoration | underline |
| **last-item (current)** | color | `{text.primary}` |
| | font-weight | medium |
| **separator** | color | `{text.tertiary}` |
| | icon | chevron-right 14px |

### Spacing Specs

- Gap între items: `{spacing.2}` 8px.
- Margin-bottom de la page header: `{spacing.4}` 16px.

### Behavior

- Static. Link items au hover state.
- Pe overflow (path lung), truncate cu ellipsis în mijloc: "Dashboard / ... / Detalii document".
- Accessibility: `<nav aria-label="Breadcrumb">`, `<ol>` lista, current page cu `aria-current="page"`.

### Usage Guidelines

**Folosește** pe pages adâncite în ierarhie (level 3+).

**NU folosi** pe pages level 1-2 — sidebar e suficient.

**NU folosi** breadcrumb cu mai mult de 4 levels — refactor IA.

### Examples

1. **Page detail document:** Dashboard / Firme / SRL Linella / Document #1247.
2. **Page setări echipă:** Dashboard / Setări / Echipă.

---

## Anexa A — Token mapping shortcuts

Pentru componente nelistate aici dar care vor apărea în patterns (Prompt 4), folosește aceste shortcuts:

| Shortcut | Combinație |
|---|---|
| **Card pattern** | bg.elevated + border.subtle 1px + radius.lg + shadows.sm + padding spacing.6 |
| **Branded button** | accent.primary bg + text.onAccent + radius.md + padding 16/8 + shadow.sm |
| **Input wrapper** | bg.primary + border.default 1px + radius.md + inner-shadow.subtle |
| **Hover lift** | translate-Y -2px + shadows.md (de la sm) + transition 250ms out |
| **Focus ring** | 3px solid accent.subtle (lime.50 outer) + border 1.5px ink.600 |
| **Status indicator** | dot 6×6 + radius.full + bg color from feedback variant |

## Anexa B — Anti-patterns explicit

Aplicabile la toate componentele:

1. **Două primary buttons concurente pe ecran** — primary e singular per context.
2. **Text alb pe lime** — întotdeauna `text.onAccent` (ink.700).
3. **Hardcoded culori în componente** — folosește semantic aliases.
4. **`transition: all`** — specifică exact `transform, opacity, background-color, etc.`
5. **`transform: scale(0)` pe entry** — minimum `scale(0.95)` + opacity 0.
6. **`transform-origin: center` pe popovers/dropdowns/tooltips** — origin-aware (de la trigger). Modale sunt excepție.
7. **`ease-in` pe entry** — UI enters cu `ease-out`.
8. **Animații pe keyboard shortcuts** — instant 0ms.
9. **Multiple modal layer** — refactor flow.
10. **Modal foarte mare cu form complex** — folosește dedicated page.
11. **Mono pentru body text** — mono e doar pentru cifre tehnice.
12. **Caps lock fără letter-spacing** — uppercase needs wider letter-spacing.
13. **Tooltip cu interactive content** — folosește Popover.
14. **Empty state generic ("Niciun rezultat")** — explică ce trebuie făcut și cum.

---

## Următorii pași

Componentele core sunt complete pentru MVP. Pentru Prompt 4 (patterns compuse — dashboard, document detail, lista firme), voi compune din componentele de aici fără să introduc primitive noi. Dacă apare nevoie reală de componentă nouă în patterns, o adăugăm aici prin amendment.

Audit prevăzut:
- **La build first prototype** — test legibility tabel cu 47 rows reale, verificare contrast pe lime backgrounds cu utilizatori reali.
- **La lansare publică** — review pe componentele cu cea mai mare frecvență de utilizare (Button, Input, Table, Badge). Optimizare per ce vedem că oamenii folosesc cel mai des.
- **La trecerea Faza 2** — review accessibility complet și pe text inputs care primesc input non-RO (engleză, română din România).
