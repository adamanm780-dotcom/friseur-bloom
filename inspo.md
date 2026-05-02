# Inspo — bloom's Friseure (Branche: Friseur / Beauty)

## Übergeordnete Richtung
Editorial-Beauty mit Pastell-Cream-Palette und großem Serif-Wordmark, das über Beauty-Close-Ups gelegt wird. Statt dunklem Heavy-Luxury (würde zu Juwelier passen) wählen wir einen **softeren, magazinhaften Look**: warmes Beige als Body-BG, deep-blush oder rosé-bronze als Akzent, riesige Cormorant-Headlines die teilweise über Bilder ragen, viel Weißraum, leichte Fotografie. Der Markenname „bloom" wird typografisch als Hero-Statement gespielt.

## Referenzen

### 1. Bubbles Salon (Domingo Design Studio)
- URL: https://dribbble.com/search/luxury-beauty-salon-website (Treffer „Bubbles Salon Website Redesign")
- Stil: pastel rose-peach, oversized italic serif wordmark, beauty close-up
- Übernehmen:
  - Hero: riesiger italic Serif-Wordmark („bloom's") der über das Hero-Bild ragt — Type-As-Image
  - Pastel-rose body-BG, dunkler Akzent-Text
  - Polaroid-artige Cards die das Hauptbild rechts oben überlappen
- Screenshot: inspo/grid.png

### 2. SIENNE (ZONDA Studio)
- URL: https://dribbble.com/search/editorial-beauty-website (Treffer „SIENNE")
- Stil: beige-peach editorial, full-bleed beauty face, big light-serif overlay
- Übernehmen:
  - Hero-Layout: full-bleed Bild + Brand-Wordmark in `Italiana`/`Cormorant` direkt überlagert (transparent / blend-mode)
  - Beige Body, Cream Cards, dezente Bronze-Accent
  - Side-Block mit Produkt-Tube + Ingredient-Story in Card neben Hero
- Screenshot: inspo/grid3.png

### 3. AGRAVE
- URL: https://dribbble.com/search/editorial-beauty-website (Treffer „GLOW THAT FEELS AS PURE")
- Stil: deep green + cream + warm sand, big serif headline, ritual board layout
- Übernehmen:
  - "Ritual Board" Bento-Grid für Leistungen (Service als „Ritual" framen)
  - Mixed-card-shapes (rund, rectangle, soft-rounded) im Service-Grid
- Screenshot: inspo/grid3.png

### 4. Vektora — Radiant Beauty
- URL: https://dribbble.com/search/editorial-beauty-website (Treffer „Show Off Your Radiant Beauty")
- Stil: pastell-peach + cream + soft-blue accents, beauty close-up rechts, light typography
- Übernehmen:
  - Asymmetrischer Hero: links große Headline+Text, rechts Beauty-Close-Up mit subtle border-frame
  - Über-uns Section mit „Show off your radiant beauty"-style Text-Block neben Bild-Stack
- Screenshot: inspo/grid4.png

### 5. Hatypo Studio — Skincare Editorial
- URL: https://dribbble.com/search/editorial-beauty-website (Treffer „The Ultimate in Beauty")
- Stil: cream/off-white background, model close-up, light serif headline, product cards
- Übernehmen:
  - Featured-Treatments als 4-Card-Grid, jede Card mit Produktbild + Untertitel
  - Light-Cream-Body mit fast schwarzen Text-Akzenten (NICHT pure-black, eher dark-espresso)
- Screenshot: inspo/grid4.png

### 6. Eleanor (Wix Studio Salon Template)
- URL: https://dribbble.com/search/luxury-beauty-salon-website (Treffer „Transform Your Look")
- Stil: warm taupe + cream + bronze accents, photo-grid „Our Philosophy"
- Übernehmen:
  - Detail-Grid „Our Philosophy" 3- oder 4-spaltig mit Studio-Aufnahmen + Kurztext-Card
  - Service-Grid mit Bronze-Underline auf Service-Title
- Screenshot: inspo/grid2.png

### 7. Adornix Salon
- URL: https://dribbble.com/search/luxury-beauty-salon-website (Treffer „CRAFTED FOR YOUR EVERY MOMENT")
- Stil: warm sand + cream + dark espresso text, hand-model + bento-grid
- Übernehmen:
  - „Crafted for your every moment"-Style Hero-Headline mit ALL-CAPS-Subline
  - Categories als 2x2-Mosaic mit unterschiedlichen Höhen (Pinterest-bento)
- Screenshot: inspo/grid.png

### 8. Polare „Luxury Care" Salon
- URL: https://dribbble.com/search/luxury-beauty-salon-website (Treffer „Luxury Care for Body & Mind")
- Stil: cream + sage-green + warm wood, 2-column hero
- Übernehmen:
  - 3-Wort Stagger-Hero („Wellness · Refresh · Relax" gestapelt) mit Bild rechts
  - Floating-Pill mit kleinem Avatar + Quick-Contact (rechts overlay)
- Screenshot: inspo/grid2.png

## Konkrete Anpassungen für Phase 6
- **Font-Pair**: `Cormorant Garamond` (Serif Display + Body-Headline) + `Inter` (Sans Body) — der Cormorant ist soft, hat schöne Italics, passt zum „bloom"-Naming. Optional `Italiana` für riesige Display-Mark.
- **Hero-Treatment**: SIENNE-Stil — full-bleed Beauty-Bild, riesiger italic-Serif-Wordmark `bloom's` overlay (white/cream mit subtle blend), kleine ALL-CAPS-Subline „Friseure · Akademie · Stylebook" oben + Adress-Tag unten links + CTA rechts
- **Section-Flourishes**:
  - „Ritual Board" Service-Grid (à la AGRAVE) — Leistungen als Rituale: „Cut Ritual / Color Ritual / Care Ritual / Bridal Ritual"
  - Stagger-Headlines („Cut · Color · Care" gestapelt) im Intro
  - Roman-Numeral-Labels NICHT verwenden (zu Juwelier-coded) — stattdessen Service-Nummern als „01 · Cut", „02 · Color" in dezentem Bronze
  - Atelier-Section mit Insta-Stack rechts (Portrait-Format) + Markentext links
  - Detail-Grid 6-Bilder im Pinterest-Bento (asymmetrische Höhen)
  - Standorte-Section: 2-3 Stadt-Cards mit kleinen Maps-Snapshots + Adresse + CTA „Termin"
- **Mikro-Interaktionen-Highlights**:
  - Hero-Wordmark: subtler Letter-Spacing-Reveal beim Load (jeder Buchstabe fadet rein, +0.04em → 0.08em)
  - Magnetic-Hover auf CTAs (leichte Magnet-Anziehung)
  - Cursor-Spotlight im Hero (sehr dezent, blend-mode soft-light)
  - Cards: Hover-Lift + leichter Bronze-Glow-Border
  - Marquee-Strip mit Brand-Begriffen (`bloom · cut · color · care · bloom · …`) in dezentem Cream-on-Cream
- **Farb-Mood-Hinweis**: Hero-Palette wird aus dem generierten Hero-Bild extrahiert (Phase 4). **Erwarteter Mood**: Cream-Body (`#F4EDE2`/`#EFE6D6`), warm-rose-Accent (`#C99B85`/`#B87E68`), espresso-text (`#2A1F1A`), soft-blush (`#E9CFC4`), sage-mute (`#9AA590`). Kein Schwarz, kein Pure-Gold.
