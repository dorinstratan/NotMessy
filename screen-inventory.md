# NotMessy — Complete Screen Inventory

Versiune 0.1. 32 ecrane (12 Bot Telegram + 14 Web App + 4 Marketing + 2 Email) organizate pe prioritate de development.

**Prioritate:**
- **P0** — MVP must-have (săpt 1-4 development). Lansare imposibilă fără.
- **P1** — launch must-have (săpt 5-8). Trebuie să existe la lansare publică, dar putem testa beta închis fără.
- **P2** — post-launch. Adăugate iterativ după validare.

**Convenție:** [Component] referențiază componentă din Prompt 3. {Pattern} referențiază pattern din Prompt 4.

---

## Sumar prioritizare

| Prioritate | Count | Categorie |
|---|---|---|
| **P0** | 18 | 9 Bot + 7 Web App + 0 Marketing + 2 Email |
| **P1** | 10 | 2 Bot + 5 Web App + 3 Marketing |
| **P2** | 4 | 1 Bot + 2 Web App + 1 Marketing |
| **Total** | 32 | |

Marketing complet (4 ecrane) e P1+ deliberat — landing page nu blochează MVP-ul intern cu beta closed.

---

## A. Bot Telegram UX (12 stări conversaționale)

Bot-ul Telegram nu are "ecrane" UI clasice. Sunt stări conversaționale — mesaje text + inline keyboards. Brand consistency se manifestă prin: nume bot (`@NotMessyBot`), avatar (icon mark din lockup), tone-ul mesajelor (Neutral-professional, vezi Brand Foundations), formatare markdown consistent.

### BOT-01 · /start initial — primul mesaj la adăugare în grup

| Attribute | Value |
|---|---|
| **Categorie** | Bot |
| **Prioritate** | P0 |
| **User goal** | Contabilul (sau angajat firmă) înțelege ce face bot-ul și cum să-l folosească după ce-l adaugă în grup. |
| **Format mesaj** | Text formatat markdown · inline keyboard cu 2-3 butoane primare |
| **Conținut** | Salut firmei (auto-detect numele grupului dacă posibil). Explicație în 3 propoziții ce face bot-ul. Inline keyboard: [Cum trimit bonuri?] [Vezi dashboard] [Schimbă firma asociată]. |
| **Edge cases** | Bot adăugat fără admin rights → mesaj "Am nevoie de admin rights ca să procesez pozele". Bot adăugat în grup deja conectat → "Acest grup e deja conectat la firma [X]. Folosește /companie pentru a schimba." |
| **Tone exemple** | "Salut! Sunt NotMessy. Trimite-mi poze cu bonuri sau facturi și voi extrage automat suma, TVA, furnizor și data. Verificate apoi în dashboard de [nume contabil]." |

### BOT-02 · /help command

| Attribute | Value |
|---|---|
| **Categorie** | Bot |
| **Prioritate** | P0 |
| **User goal** | Utilizatorul vrea să vadă comenzile disponibile fără să iasă din Telegram. |
| **Format mesaj** | Text formatat markdown cu listă comenzi |
| **Conținut** | Listă cu /comandă + descriere scurtă. Grupare logică (Documente, Rapoarte, Setări). |
| **Edge cases** | — |

### BOT-03 · Confirmare primire mesaj (auto)

| Attribute | Value |
|---|---|
| **Categorie** | Bot |
| **Prioritate** | P0 |
| **User goal** | Utilizatorul confirmă vizual că bot-ul a recepționat poza (feedback imediat). |
| **Format mesaj** | Reaction emoji pe mesajul user-ului (👀 sau 📄) sau reply text scurt "Primit. Procesez..." |
| **Conținut** | Minimal — doar acknowledge primire. |
| **Edge cases** | Poză multiple în un singur mesaj → reply "Primit 3 poze. Procesez fiecare separat." |
| **Behavior** | Apare în <2s de la primire. Bot e perceput rapid. |

### BOT-04 · Confirmare document procesat cu success (auto)

| Attribute | Value |
|---|---|
| **Categorie** | Bot |
| **Prioritate** | P0 |
| **User goal** | Utilizatorul vede ce a extras AI-ul și confirmă că datele sunt corecte. |
| **Format mesaj** | Reply pe mesajul original cu extracted data formatată + inline keyboard |
| **Conținut** | "✅ Document #1247 procesat. **Furnizor:** Linella · **Sumă:** 184.50 MDL · **TVA:** 30.75 MDL (20%) · **Data:** 15.04.2026 · **Categorie:** Alimentație (auto-detectat). Confidence: 92%". Inline keyboard: [Vezi în dashboard] [Editează] [Categorie greșită?]. |
| **Edge cases** | Document neclasificat (categorie necunoscută) → keyboard cu opțiuni rapide categorii. |
| **Tone** | Direct, cu emoji minimal (doar checkmark pentru confirmare vizuală). Cifre tehnice formatate consistent. |

### BOT-05 · Document procesat cu confidence scăzut

| Attribute | Value |
|---|---|
| **Categorie** | Bot |
| **Prioritate** | P0 |
| **User goal** | Utilizatorul e alertat că extracția necesită verificare manuală. |
| **Format mesaj** | Reply cu warning + extracted data + inline keyboard de corectare |
| **Conținut** | "⚠️ Document #1248 procesat cu încredere scăzută (62%). Verifică manual: **Furnizor:** ?? · **Sumă:** ~150 MDL · **Data:** 15.04.2026. Imagine prea închisă pentru detalii sigure." Inline keyboard: [Editez în dashboard] [Trimit poză mai bună] [Marchează ca neprocesabil]. |
| **Edge cases** | Poză total ilizibilă → "Nu am putut citi nimic din această poză. Rog retrimite cu lumină mai bună sau introdu manual." |

### BOT-06 · Document neidentificat (text fără poză)

| Attribute | Value |
|---|---|
| **Categorie** | Bot |
| **Prioritate** | P1 |
| **User goal** | Utilizatorul primește feedback că mesajul text nu a fost procesat. |
| **Format mesaj** | Reply scurt |
| **Conținut** | "Procesez doar poze cu bonuri/facturi. Trimite o imagine sau folosește /help pentru comenzi disponibile." |
| **Edge cases** | Text care pare conținut document (ex: "184.50 lei Linella 15.04") → "Ai vrut să adaugi un document manual? Folosește /adauga sau dashboard-ul web." |

### BOT-07 · /astazi — sumar zi curentă

| Attribute | Value |
|---|---|
| **Categorie** | Bot |
| **Prioritate** | P1 |
| **User goal** | Fondator/angajat verifică rapid câte documente au trimis azi și ce total. |
| **Format mesaj** | Text formatat markdown + inline keyboard |
| **Conținut** | "**Astăzi (15.04.2026):** 7 documente · Total 1,247.80 MDL · 5 procesate, 2 necesită verificare." Inline keyboard: [Detalii dashboard]. |
| **Edge cases** | Zero documente azi → "Niciun document trimis astăzi. Trimite primul!" |

### BOT-08 · /raport — link spre dashboard

| Attribute | Value |
|---|---|
| **Categorie** | Bot |
| **Prioritate** | P0 |
| **User goal** | Acces rapid de la Telegram la web dashboard cu auth-token integrat. |
| **Format mesaj** | Reply cu URL deep-link |
| **Conținut** | "Vezi raportul complet pentru [Numele firmei]: [URL token-uat 24h valabilitate]". Token semnat pentru evitare share neautorizat. |
| **Edge cases** | User fără cont web → mesaj "Doar contabilul firmei poate accesa dashboard-ul." |

### BOT-09 · /companie — schimbă firma asociată grupului

| Attribute | Value |
|---|---|
| **Categorie** | Bot |
| **Prioritate** | P1 |
| **User goal** | Re-asociere grup la altă firmă (caz rar dar real — grup folosit greșit). |
| **Format mesaj** | Reply cu inline keyboard listă firme |
| **Conținut** | "Acest grup e asociat cu **[Firma curentă]**. Schimbă la:" + inline keyboard cu firmele din portofoliul contabilului (max 8 vizibile, paginate). |
| **Edge cases** | Doar contabilul poate schimba (verificare user_id). Alți utilizatori → "Doar contabilul poate modifica această setare." |

### BOT-10 · Error message — bot offline / cădere AI

| Attribute | Value |
|---|---|
| **Categorie** | Bot |
| **Prioritate** | P0 |
| **User goal** | Utilizatorul înțelege că problema e temporară și ce să facă. |
| **Format mesaj** | Reply scurt cu instrucțiune clară |
| **Conținut** | "Probleme tehnice temporare. Poza ta a fost salvată — o voi procesa imediat ce sistemul revine. Status: [link status page]". |
| **Edge cases** | Cădere prelungită (>1h) → notification proactivă în grupuri active "Sistem indisponibil. Estimat 30 min." |

### BOT-11 · Notificare proactivă — taxe scadente

| Attribute | Value |
|---|---|
| **Categorie** | Bot |
| **Prioritate** | P2 |
| **User goal** | Contabilul primește reminder fără să verifice dashboard. |
| **Format mesaj** | Mesaj proactiv în grupul firmei (opt-in din setări) + inline keyboard |
| **Conținut** | "📅 Scadență TVA aprilie 2026 în 7 zile (25.04.2026). Sumă estimată: 12,450 MDL. Documente lipsă: 3 (verifică)." Inline keyboard: [Vezi detalii] [Marchează ca plătit]. |
| **Edge cases** | Toate documentele verificate, sumă completă → tone pozitiv "Pregătit pentru declarație TVA. Toate documentele verificate." |

### BOT-12 · /setup — onboarding contabil nou

| Attribute | Value |
|---|---|
| **Categorie** | Bot |
| **Prioritate** | P0 |
| **User goal** | Contabilul nou care primește invitație de la coleg poate iniția setup direct din Telegram. |
| **Format mesaj** | Reply cu link deep-onboarding web |
| **Conținut** | "Bun venit! Pentru a configura contul, completează aici: [URL onboarding]. Te ghidez pas cu pas." |
| **Edge cases** | Contabil deja înregistrat → "Ești deja conectat ca [nume]. Folosește /raport pentru dashboard." |

---

## B. Web App (14 ecrane)

### APP-01 · Login

| Attribute | Value |
|---|---|
| **Categorie** | Web App |
| **Prioritate** | P0 |
| **User goal** | Contabilul accesează dashboard-ul în 2-3 secunde. |
| **Componente** | [Card] elevated · [Input] email · [Input] password · [Button] primary "Intră în cont" · [Button] ghost "Magic link în loc de parolă" · text-link "Ai uitat parola?" |
| **Pattern-uri** | — |
| **Layout** | Single column centered, max-width 400px. Logo NotMessy centrat sus. Card alb cu form. Footer link "Creează cont" sub card (P1: signup direct, P0: doar invite-based). |
| **Edge cases** | **Loading**: spinner pe button submit. **Error**: "Email sau parolă greșite" inline error. **Empty fields**: validation pe blur. **Magic link sent**: confirmation toast + screen "Verifică emailul tău" cu CTA "Retrimite". |

### APP-02 · Onboarding wizard step 1 — date contabil

| Attribute | Value |
|---|---|
| **Categorie** | Web App |
| **Prioritate** | P0 |
| **User goal** | Contabilul setează profilul de bază în <30s. |
| **Componente** | [Card] · [Input] × 4 (Nume complet, Email pre-filled, Telefon, Companie/Cabinet) · [Button] primary "Continuă" |
| **Pattern-uri** | {Onboarding Step} step 1/4 |
| **Layout** | Pattern Onboarding Step standard. |
| **Edge cases** | **Validation**: nume obligatoriu, email pre-filled non-editable, telefon opțional, companie opțional. **Error**: invalidare inline pe blur. |

### APP-03 · Onboarding wizard step 2 — adaugă prima companie

| Attribute | Value |
|---|---|
| **Categorie** | Web App |
| **Prioritate** | P0 |
| **User goal** | Contabilul adaugă prima firmă client în <1 min. |
| **Componente** | [Card] · [Input] IDNO (mono auto-format) · [Input] Nume firmă · [Select] Tip activitate · [Button] primary "Continuă" · text-link "Adaug mai târziu" |
| **Pattern-uri** | {Onboarding Step} step 2/4 |
| **Layout** | Pattern Onboarding Step standard. |
| **Edge cases** | **Validation IDNO**: 13 cifre exact, auto-format `XXXX XXXX XXXXX`. Invalid → "IDNO trebuie să aibă 13 cifre". **Duplicate IDNO**: "Această firmă există deja în contul tău" cu link "Vezi firma". **Skip**: opțional, dar warning "Nu vei putea testa fără cel puțin o firmă". |

### APP-04 · Onboarding wizard step 3 — adaugă bot la grup Telegram

| Attribute | Value |
|---|---|
| **Categorie** | Web App |
| **Prioritate** | P0 |
| **User goal** | Contabilul conectează bot-ul la grupul firmei adăugate, cu instrucțiuni clare. |
| **Componente** | [Card] · numbered list 1-2-3 cu instrucțiuni · [Button] secondary "Copiază @username bot" · [Loading State] spinner pentru polling · [Button] primary "Bot adăugat, continuă" |
| **Pattern-uri** | {Onboarding Step} step 3/4 |
| **Layout** | Card cu 3 steps numerotate vizuale. Instrucțiune 1 cu link "Deschide Telegram pe desktop", instrucțiune 2 cu copy button pentru `@NotMessyBot`, instrucțiune 3 "Trimite /start în grup". Live status în partea de jos: "Aștept conexiunea..." cu spinner subtle. |
| **Edge cases** | **Auto-detect bot connection**: polling la 3s, când detectat → button "Continuă" activ + success state inline. **Skip option**: rar, doar dacă explicit (utilizatorul nu are Telegram). **Error connection**: "Nu detectez conexiunea. Asigură-te că bot-ul e admin." |

### APP-05 · Onboarding wizard step 4 — test cu bon de exemplu

| Attribute | Value |
|---|---|
| **Categorie** | Web App |
| **Prioritate** | P0 |
| **User goal** | Contabilul vede live cum funcționează produsul, validează experiența completă. |
| **Componente** | [Card] · instrucțiune "Trimite primul bon" · live preview area · [Document Card] (variant tile) când document apare · [Button] primary "Vezi dashboard" |
| **Pattern-uri** | {Onboarding Step} step 4/4 · {Document Card} tile (live preview) |
| **Layout** | Card cu split: stânga instrucțiune + animație subtle "așteptăm primul bon", dreapta placeholder pentru live preview. Când document apare → swap la Document Card tile cu thumbnail + extracted data. |
| **Edge cases** | **No document after 5 min**: gentle nudge "Ai dificultăți? [Vezi tutorial video]". **Document processing failed**: "Procesare eșuată — bonul de test poate fi prea complex. Continuă oricum cu [Vezi dashboard]." |

### APP-06 · Dashboard global — panou companii

| Attribute | Value |
|---|---|
| **Categorie** | Web App |
| **Prioritate** | P0 |
| **User goal** | Contabilul vede status global al tuturor firmelor în <5s și prioritizează acțiuni. |
| **Componente** | [Sidebar Navigation] · [KPI Tile] accent-hero · [KPI Tile] default × 3 · [Company Card] × N · [Activity Row] × 5 · [Empty State] |
| **Pattern-uri** | {Company Card} grid · {Activity Row} feed |
| **Layout** | Sidebar stânga (240px expanded). Main content: top hero row cu accent-hero KPI "247 documente • aprilie 2026" (mare lime) + 3 default KPI cards alături ("Cheltuieli totale", "De verificat", "Erori"). Mid: "Panou companii" — grid 3-4 cols cu Company Card tiles, max 12 vizibile, "Vezi toate" link. Bottom: "Activitate recentă" — feed 5 Activity Rows. |
| **Edge cases** | **Empty**: contabil nou fără companii adăugate → empty state "Adaugă prima firmă" cu CTA primary. **Loading**: skeleton pe KPI + cards 200ms+. **Single company**: skip grid de companii, direct la Company detail dashboard ca default landing. |

### APP-07 · Company detail dashboard

| Attribute | Value |
|---|---|
| **Categorie** | Web App |
| **Prioritate** | P0 |
| **User goal** | Contabilul vede toate datele unei firme specifice — documente, cheltuieli, scadențe, persoane. |
| **Componente** | [Breadcrumb] · [Tabs] line · [KPI Tile] × 4 · [Table] documente · [Tax Calendar Tile] × 2-3 · [Activity Row] feed |
| **Pattern-uri** | {Document Card} row în table · {Tax Calendar Tile} · {Activity Row} |
| **Layout** | Breadcrumb sus "Dashboard / Companii / SRL Linella". Title page cu nume firmă + IDNO mono. Tabs line: [Overview · Documente · Echipă · Setări · Scadențe]. Pe Overview (default): KPI Tiles top (cheltuieli luna, vs luna trecută, TVA datorat, documente pending). Mid: ultimele 10 documente ca Table. Right column: scadențe apropiate (3 Tax Calendar Tiles compact). |
| **Edge cases** | **Empty docs**: empty state cu CTA "Trimite primul bon prin Telegram" (link la step 3 onboarding pentru reminder). **No upcoming tax**: skip secțiunea sau "Niciun deadline apropiat". |

### APP-08 · Toate documentele — listă completă cu filtre

| Attribute | Value |
|---|---|
| **Categorie** | Web App |
| **Prioritate** | P0 |
| **User goal** | Contabilul găsește documentele specifice în 200+ folosind filtre. |
| **Componente** | [Filter Bar] · [Table] cu 47-N rows · [Pagination] · [Empty State] |
| **Pattern-uri** | {Filter Bar} · {Document Card} row |
| **Layout** | Filter Bar full-width sus (sticky). Below: Table comfortable density default cu toate coloanele Document Card row. Toggle density top-right. Pagination footer table. |
| **Edge cases** | **Empty (no filters)**: Empty State "Niciun document încă". **Empty (filtered)**: "Niciun document găsit pentru filtrele active" cu CTA "Resetează filtre". **Loading**: 10 skeleton rows. **Large dataset (1000+)**: virtualized scrolling, pagination 100/page. |

### APP-09 · Document detail — review individual

| Attribute | Value |
|---|---|
| **Categorie** | Web App |
| **Prioritate** | P0 |
| **User goal** | Contabilul verifică un document specific — poza + extracted data, editează dacă necesar. |
| **Componente** | [Modal] lg sau page dedicated · image preview · [Card] × N pentru fiecare field extras · [Confidence Indicator] bar · [Button] primary "Verifică" · [Button] secondary "Editează" · [Button] danger ghost "Șterge" |
| **Pattern-uri** | {Confidence Indicator} bar + field-level · {Confirmation Flow} pentru delete |
| **Layout** | Layout split 60/40 (image stânga, data dreapta). Image: zoomable lightbox-style, cu rotate button. Data dreapta: cards stacked — "Furnizor", "Sumă", "TVA", "Data", "Categorie", "Persoană trimițătoare", cu Confidence Indicator per field. Footer cu actions. Sticky top: breadcrumb + document # mono. |
| **Edge cases** | **Multiple pages document**: tabs sau pagination pentru pagini documente multi-page. **Edit mode**: fields devin inputs editable, primary button devine "Salvează". **Editat ulterior**: revision history visible în card "Istorie modificări". **AI confidence < 70%**: highlight roșu pe field-uri cu probleme + suggestion "Verifică manual TVA-ul". |

### APP-10 · Calendar fiscal — taxe scadente

| Attribute | Value |
|---|---|
| **Categorie** | Web App |
| **Prioritate** | P1 |
| **User goal** | Contabilul vede toate scadențele fiscale pe toate companiile într-o vizualizare cronologică. |
| **Componente** | [Filter Bar] simplified · [Tax Calendar Tile] × N · [Tabs] segmented "Lună/Trimestru/An" |
| **Pattern-uri** | {Tax Calendar Tile} grid · {Filter Bar} simplified |
| **Layout** | Toggle segmented view "Lună curentă / Trimestru / An" top. Filter bar cu Companie + Tip taxă filters. Main view: grid cronologic de Tax Calendar Tiles. Tiles overdue sus, urmează upcoming sortate pe dată. |
| **Edge cases** | **No scadențe**: empty state "Toate la zi · Niciun deadline apropiat". **Loading**: skeleton tiles. **Filter no results**: "Niciun deadline pentru filtrele active". |

### APP-11 · Rapoarte — export pentru 1C / Excel / PDF

| Attribute | Value |
|---|---|
| **Categorie** | Web App |
| **Prioritate** | P0 |
| **User goal** | Contabilul exportă documentele lunii pentru integrare în 1C sau pentru raport către client. |
| **Componente** | [Card] × 3-4 (tipuri export) · [Select] perioadă · [Select] companie · [Checkbox] group (categorii/statusuri incluse) · [Button] primary "Generează export" · [Loading State] progress bar |
| **Pattern-uri** | {Confirmation Flow} pentru export-uri mari (>500 documente) |
| **Layout** | Top selector: companie + perioadă (DateRange). Mid: cards cu opțiuni export — "Excel pentru 1C", "PDF Declarație", "CSV generic". Fiecare card cu checkbox filtre incluse (toate categoriile, toate statusurile). Bottom: action button + preview "247 documente vor fi incluse". |
| **Edge cases** | **Large export (>500 docs)**: progress bar live + email cu link când terminat. **No documents in period**: warning "Niciun document în perioada selectată". **Export failed**: error toast + retry. |

### APP-12 · AI Assistant — chat cu produsul

| Attribute | Value |
|---|---|
| **Categorie** | Web App |
| **Prioritate** | P1 |
| **User goal** | Contabilul întreabă natural language întrebări complexe despre documente. |
| **Componente** | [Card] page container · [Input] textarea · message bubbles custom · [Tag] suggested prompts · [Loading State] typing indicator |
| **Pattern-uri** | {AI Assistant Panel} variant `page` |
| **Layout** | Page dedicated cu pattern AI Assistant Panel page variant. Max-width 800px center. History stânga collapse (P2). |
| **Edge cases** | **First time**: suggested prompts vizibile + welcome message AI. **No history**: "Începe o conversație nouă". **AI offline**: "AI temporar indisponibil. Încercați mai târziu." |

### APP-13 · Setări — profil contabil, plan, billing

| Attribute | Value |
|---|---|
| **Categorie** | Web App |
| **Prioritate** | P1 |
| **User goal** | Contabilul gestionează profil, schimbă plan, vizualizează facturi. |
| **Componente** | [Tabs] line · [Card] × N · [Input] × N · [Button] · [Table] facturi |
| **Pattern-uri** | — |
| **Layout** | Tabs line: [Profil · Plan · Facturare · Notificări · Securitate]. Pe Profil: form date personale + avatar upload. Pe Plan: current plan card hero + alternative plans tiles + CTA upgrade/downgrade. Pe Facturare: table facturi cu download PDF per row. Pe Notificări: switches pentru email/Telegram per tip notificare. Pe Securitate: change password, 2FA setup, active sessions. |
| **Edge cases** | **No payment method**: warning banner sus "Adaugă metodă plată pentru continuitate". **Plan downgrade**: confirmation flow cu impact info ("Vei pierde acces la X firmă"). |

### APP-14 · Setări companie — IDNO, persoane autorizate, categorii custom

| Attribute | Value |
|---|---|
| **Categorie** | Web App |
| **Prioritate** | P1 |
| **User goal** | Contabilul configurează detalii granulare per firmă. |
| **Componente** | [Tabs] line · [Card] · [Input] · [Table] persoane · [Tag] removable categorii · [Button] |
| **Pattern-uri** | {Confirmation Flow} pentru remove persoană · {Filter Bar} simplified pentru documente firmă |
| **Layout** | Tabs line: [Date firmă · Echipă · Categorii · Telegram · Avansate]. Date firmă: IDNO, nume, adresă, tip activitate, cod fiscal. Echipă: table cu persoanele care trimit bonuri (din Telegram detected + manual added). Categorii: list cu tag-uri removable + add new. Telegram: grup conectat info + reconnect option. Avansate: schimbă bot custom, șterge firmă (danger zone). |
| **Edge cases** | **Delete company**: triple-confirmation cu type-to-confirm pattern ("scrie 'SRL Linella' pentru a confirma"). |

---

## C. Marketing (4 ecrane)

### MKT-01 · Landing principal

| Attribute | Value |
|---|---|
| **Categorie** | Marketing |
| **Prioritate** | P1 |
| **User goal** | Vizitator (contabil prospect) înțelege ce face NotMessy în <10s și se înscrie. |
| **Componente** | [Card] accent-hero (hero CTA) · [Button] primary lg cu glow lime · [KPI Tile] mock · [Card] features · [Avatar] testimonials · [Card] pricing preview · [Button] secondary lg |
| **Pattern-uri** | {Document Card} tile (în screenshot/mock) · {Company Card} tile (mock) |
| **Layout** | Hero section: H1 "Bonurile firmelor tale, structurate automat din Telegram" + sub-headline + CTA primary lg cu shadows.glow.lime + secondary "Vezi demo". Right: animated mock al Telegram → dashboard transformation. Below: 3 features cards (Telegram-native, AI extraction, Export 1C). Social proof: "Folosit de X contabili pentru Y firme". Pricing preview: 3 plan tiles cu link "Vezi toate planurile". Bottom: final CTA + footer. |
| **Edge cases** | Mobile responsive (NO — desktop only conform decizie. Sub 1024px → "Deschide pe desktop" message). |

### MKT-02 · Pricing page

| Attribute | Value |
|---|---|
| **Categorie** | Marketing |
| **Prioritate** | P1 |
| **User goal** | Prospect compară planurile și decide care i se potrivește. |
| **Componente** | [Card] × 3 (planuri) · [Badge] "Most popular" · [Button] primary "Începe gratis" · table comparativă features · [Card] FAQ accordion |
| **Pattern-uri** | — |
| **Layout** | Hero scurt "Planuri pentru fiecare contabil". 3 plan cards side-by-side: Starter (1 firmă, free trial), Pro (până la 15 firme), Agency (unlimited + features avansate). Middle card highlight cu badge "Cel mai popular". Each card: nume plan, preț mare mono, listă features cu check icons, CTA primary. Below: tabel comparativ detaliat features per plan. Bottom: FAQ. |
| **Edge cases** | Toggle anual/lunar billing → preț update cu transition smooth. Annual default selected cu "Economisești 20%" badge. |

### MKT-03 · About / Despre

| Attribute | Value |
|---|---|
| **Categorie** | Marketing |
| **Prioritate** | P2 |
| **User goal** | Prospect cu mai multă rezistență învață cine e în spatele produsului, construiește încredere. |
| **Componente** | [Card] manifest · [Avatar] team members · text long-form · [Button] CTA contact |
| **Pattern-uri** | — |
| **Layout** | Manifest section cu story-ul produsului. Team section cu avatare + bio scurt per persoană. Valori brand (din Brand Foundations). Bottom CTA "Hai să vorbim" (contact). |
| **Edge cases** | — |

### MKT-04 · Blog / Resurse

| Attribute | Value |
|---|---|
| **Categorie** | Marketing |
| **Prioritate** | P1 |
| **User goal** | Contabil caută info despre automatizare contabilă, găsește NotMessy SEO-prin. |
| **Componente** | [Card] tile per articol · [Filter Bar] simplified · [Tag] categorii articole · [Pagination] |
| **Pattern-uri** | — |
| **Layout** | Header "Resurse pentru contabilii moldoveni". Filter pe categorii (Automatizare, Conformitate, 1C, Best practices). Grid 3 cols cu Article Cards (thumbnail + title + excerpt + author + date + read time). Pagination footer. Sidebar dreapta cu "Articole populare" + "Subscribe newsletter". |
| **Edge cases** | **Empty (no articles match filter)**: "Niciun articol pentru filtru. Vezi toate." **Article single page**: layout long-form + share buttons + related articles. |

---

## D. Email Templates (2)

### EMAIL-01 · Welcome email

| Attribute | Value |
|---|---|
| **Categorie** | Email |
| **Prioritate** | P0 |
| **User goal** | Contabilul nou înțelege următorii pași imediat după signup. |
| **Componente** | Email-safe HTML cu inline CSS · button primary CTA |
| **Layout** | Header cu logo. Greeting personalizat "Bună, [Nume]". Body: scurt explanation 3-4 propoziții despre ce urmează (3 steps onboarding rămase). CTA primary "Continuă setup" link la onboarding. Footer cu social + unsubscribe. |
| **Conținut** | Tone Neutral-professional (Stripe-style). Concis, actionable. |
| **Edge cases** | Test rendering pe Gmail, Outlook, Apple Mail. Dark mode email support. |

### EMAIL-02 · Weekly digest

| Attribute | Value |
|---|---|
| **Categorie** | Email |
| **Prioritate** | P0 |
| **User goal** | Contabilul primește sumar săptămânal fără să acceseze dashboard-ul. |
| **Componente** | Email-safe HTML · mock al KPI Tiles inline · button "Vezi dashboard" |
| **Layout** | Header logo + "Săptămâna [X-Y]". KPI section cu 3-4 metrici inline (cifre mono pe email — fallback Arial Mono dacă JetBrains nu loadează). "Top firme cu activitate" listă. "Scadențe apropiate" listă. CTA primary "Vezi dashboard complet". Unsubscribe footer. |
| **Conținut** | Trimis luni dimineața 8:00. Conține data pentru săptămâna trecută luni-duminică. |
| **Edge cases** | **Zero activitate**: digest skip (nu trimite email gol). **First week (no historical comparison)**: skip trend %. **User unsubscribed**: respect immediate. |

---

## Sumar implementare prioritizat

### Sprint 1 (săpt 1-2) — Foundation

**P0 critice pentru a avea ceva runnable:**
- BOT-01 /start, BOT-03 confirmare primire, BOT-04 confirmare success
- APP-01 Login
- APP-02 + APP-03 + APP-04 + APP-05 onboarding full flow
- EMAIL-01 Welcome

### Sprint 2 (săpt 3-4) — Core functionality

**P0 pentru workflow complet:**
- BOT-02 /help, BOT-05 low confidence, BOT-08 /raport, BOT-10 errors, BOT-12 /setup
- APP-06 Dashboard global, APP-07 Company detail, APP-08 Documente list, APP-09 Document detail
- APP-11 Rapoarte (export 1C)
- EMAIL-02 Weekly digest

### Sprint 3 (săpt 5-6) — Beta launch

**P1 pentru launch public:**
- BOT-06 unknown messages, BOT-09 /companie
- APP-10 Calendar fiscal, APP-12 AI Assistant, APP-13 Setări, APP-14 Setări companie
- MKT-01 Landing, MKT-02 Pricing

### Sprint 4 (săpt 7-8) — Polish & launch

**P1 finalizate + P2 selective:**
- BOT-07 /astazi, BOT-11 notificări proactive
- MKT-04 Blog

### Post-launch (săpt 9+)

**P2:**
- MKT-03 About
- Improvements iterative pe baza feedback users beta

---

## Audit checklist pre-Prompt 5 (mockup-uri)

Înainte de a face mockup-uri vizuale pe ecranele de mai sus, verifică:

1. ✅ Fiecare ecran are user goal clar (1 propoziție).
2. ✅ Componentele referențiate există în Prompt 3 (sau le adăugăm înainte).
3. ✅ Pattern-urile referențiate există în patterns.md.
4. ✅ Edge cases (empty, loading, error) prevăzute pentru fiecare ecran.
5. ✅ Prioritate clară — știm ce mock-uim primul.

**Pentru Prompt 5 (mockup-uri):** voi propune să facem mockup-uri pe topurile prioritare (P0) — APP-06 (Dashboard global), APP-07 (Company detail), APP-09 (Document detail), MKT-01 (Landing). Acestea sunt cele mai vizibile și definesc identitatea vizuală. Restul ecranelor pot fi extrapolate consistent dacă aceste 4 sunt stabilite corect.

Alternativ, dacă vrei alte 4 ecrane prioritare, spune-mi care înainte de Prompt 5.
