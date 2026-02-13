---
title: Informační panel stavu nářadí pro Bodymaker
slug: bodymaker-panel-naradi
date: '2026-02-11'
excerpt: >-
  Návrh panelu pro sledování stavu nářadí (tažník, tažnice, 3x protahovací
  kroužek, volitelně strhovač) s napojením na skenování kódů a data ze systému
  QUAD.
featuredImage:
  url: /images/hero2.svg
  altText: Návrh informačního panelu stavu nářadí
  styles:
    self:
      borderRadius: large
  type: ImageBlock
isFeatured: true
colors: bg-light-fg-dark
styles:
  self:
    padding:
      - pt-5
      - pl-5
      - pb-5
      - pr-5
    textAlign: left
    flexDirection: col
type: PostLayout
---

## Cíl řešení

Navržený panel má operátorům i údržbě ukázat **aktuální životnost nářadí** na stroji Bodymaker a včas upozornit na výměnu. Vstupem je sken kódu nářadí před založením do stroje; data se odesílají do systému **QUAD** a panel je z QUAD průběžně načítá.

## Sledované nástroje

Sestava pro jeden stroj:

- 1× **Tažník**
- 1× **Tažnice**
- 3× **Protahovací kroužek**
- volitelně 1× **Strhovač**

Každý nástroj má vlastní kartu se stavem a historií.

## Co bude panel zobrazovat

### 1) Přehled stroje (hlavní obrazovka)

- Název stroje / linky
- Aktivní sada nářadí (kódy právě osazených kusů)
- Procento zbývající životnosti celé sady
- Souhrnný stav: OK / Pozor / Kritický

### 2) Detail nástroje

Pro každý nástroj:

- Typ nástroje (tažník, tažnice, protahovací kroužek, strhovač)
- Jedinečný kód (ze skeneru)
- Datum a čas posledního založení
- Počet cyklů / kusů od poslední výměny
- Limit životnosti a zbývající rezerva (v % i absolutně)
- Historie použití (kde byl nasazen, kdy byl demontován)

### 3) Upozornění a prediktivní údržba

- **Žlutý stav**: například při poklesu pod 20 % životnosti
- **Červený stav**: při dosažení limitu nebo překročení trendu opotřebení
- Predikce „zbývající čas do výměny“ podle rychlosti výroby
- Notifikace pro údržbu (dashboard + e-mail/Teams dle potřeby)

## Návrh datového toku

1. Operátor naskenuje kód nářadí před vložením do Bodymakeru.
2. Kód se zapíše do QUAD (včetně času, stroje a pozice nástroje).
3. Náš panel pravidelně čte data z QUAD (API / export).
4. Backend dopočítá životnost, trendy a riziko překročení limitu.
5. Frontend zobrazí aktuální stav a výstrahy.

## Doporučené minimální datové pole z QUAD

- `tool_code` (ID nástroje)
- `tool_type` (tažník / tažnice / kroužek / strhovač)
- `machine_id` (Bodymaker)
- `position` (pozice v sestavě)
- `scan_timestamp`
- `produced_count` (kusy/cykly)
- `lifetime_limit`
- `maintenance_event` (výměna, přebroušení, servis)

## KPI pro vyhodnocení přínosu

- Snížení neplánovaných odstávek
- Méně havarijních výměn nářadí
- Vyšší podíl plánovaných servisních zásahů
- Přesnější plán nákupu náhradních nástrojů

## Návrh implementace po fázích

1. **Pilot (1 stroj Bodymaker)**
   - Ruční skenování + základní dashboard + 3stupňové alerty
2. **Rozšíření**
   - Predikční model výměny podle reálného opotřebení
3. **Standardizace**
   - Nasazení na všechny stroje a návaznost na plán údržby

Takto navržený panel vytvoří společný pohled výroby a údržby na stav nářadí a umožní přejít z reaktivní údržby na prediktivní přístup.
