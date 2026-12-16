# Řídicí jednotka motoru 1.9 TDI (VP37) – elektrocentrála

Shrnutí návrhových poznatků. Hodnoty odporů, frekvencí a parametry součástek jsou **orientační** – před návrhem DPS ověřit v datasheetech a měřením na konkrétním čerpadle / originální ECU.

Rešerše podobných projektů a veřejných měření: [Podobne_projekty_a_zdroje.md](./Podobne_projekty_a_zdroje.md).

---

## 1. Zadání

| Parametr | Hodnota |
|---|---|
| Motor | VW 1.9 TDI, rotační vstřikovací čerpadlo Bosch **VP37** (AHU / 1Z / AFN / ALH) |
| Aplikace | **stacionární motor elektrocentrály** |
| Režim | izochronní regulace otáček (1500 ot/min / 4pól. generátor → 50 Hz), volitelně statizmus |
| Nadřazené řízení | **CAN – SAE J1939** |
| Procesor | **STM32H747** (Cortex-M7 480 MHz + Cortex-M4 240 MHz) |
| Komunikace | Ethernet, USB, RS485, 2× CAN |
| HMI | displej přes **MIPI DSI**, **SDRAM na FMC** (framebuffer) |
| Rozdělení jader | **M7** – displej, komunikace, režie; **M4** – řízení motoru, PWM, vstupy, analog |

Oproti vozidlové ECU odpadá: pedál, brzdy, spojka, tempomat, VSS, klimatizace, imobilizér, K-line.
Přibývá: ochrany motoru, nouzové zastavení, řízení otáček z CAN, nezávislá ochrana proti přetočení.

---

## 2. Architektura

```
   ┌──────────────────────────────── STM32H747 ────────────────────────────────┐
   │  M7 (480 MHz): displej (LTDC+DSI+DMA2D), Ethernet, USB, RS485, CAN, režie  │
   │  M4 (240 MHz): řízení motoru, PWM, vstupy, analog, ochrany                 │
   │  sdílená SRAM4 + HSEM                                                      │
   └─┬──────┬──────┬──────┬────────┬────────┬───────┬──────┬──────┬──────┬────┘
     │DSI   │FMC   │RMII  │USB HS  │USART   │FDCAN  │SPI   │SPI   │TIM   │TIM capt.
   displej SDRAM  PHY   ISOUSB211 ADM2587E ADM3055E 2×ADS TIC  polo-  VR obvody
                                                 8678  12400 můstky G28/G80
   ◄───────────────── M7 ─────────────────────────────►◄──────── M4 ────────►
```

Bezpečnostní řetězec (nouzové zastavení + externí watchdog + HW přetočení) rozpojuje **N109** a **enable N146** a uzavírá klapku sání **N239** nezávisle na softwaru.

---

## 3. Snímače a vstupní signály

### 3.1 Analogové vstupy

| # | Snímač | Popis | Signál | Pozn. |
|---|---|---|---|---|
| 1 | **G71** | plnicí tlak (MAP) | 0–5 V | regulace N75, omezení dávky (kouřový limit) |
| 2 | **G72** | teplota nasávaného vzduchu | NTC | korekce dávky |
| 3 | **G62** | teplota chladicí kapaliny | NTC | ochrana, předehřev, studený start |
| 4 | **G81** | teplota paliva (v čerpadle) | NTC | korekce dávky (hustota paliva) |
| 5 | **G70** | hmotnostní průtok vzduchu (MAF) | 0–5 V | jen při zachování EGR, jinak volitelné |
| 6 | tlak oleje | snímač 0–10 bar | 0,5–4,5 V | **nutný** pro ochranu |
| 7 | teplota oleje | | NTC | doporučeno |
| 8 | hladina paliva | | odporový / 0–5 V | |
| 9 | napětí baterie | | dělič | korekce PWM, diagnostika |
| 10 | atmosférický tlak | snímač na DPS | 0–5 V | v originále uvnitř ECU |
| 11 | externí požadavek otáček/výkonu | | 0–10 V / 4–20 mA | záloha při výpadku CAN |
| 12–16 | rezerva | | | |

**Potřeba:** ~11 kanálů → **16 kanálů = 2× ADS8678**.

### 3.2 Speciální vstupy (vlastní obvody)

| Snímač | Popis | Princip | Zpracování |
|---|---|---|---|
| **G149** | poloha regulátoru množství (v čerpadle) | polodiferenciální snímač se zkratovým kroužkem (HDK), 2 cívky | **frekvenční metoda** (princip LVDT) – poloha → frekvence → TIM capture |
| **G80** | snímač zdvihu jehly (vstřikovač 3. válce) | indukční (cívka s předproudem, 80–120 Ω) | vlastní obvod: proudový zdroj ~21 mA (OZ + NPN) + AC zesilovač + komparátor s adaptivním prahem → capture (viz 3.4); slouží pro regulaci předvstřiku (N108) |
| **G28** | otáčky motoru (jediný snímač otáček) | indukční (VR) | VR obvod s adaptivním prahem **MAX9924** (1 kanál) → capture + **HW ochrana proti přetočení** (kap. 3.5) |
| **EGT** | teplota výfukových plynů | termočlánek K | **MAX31856** (SPI) |

### 3.3 Binární vstupy

| # | Signál | Pozn. |
|---|---|---|
| 1 | **NOUZOVÉ ZASTAVENÍ** | HW rozpojuje N109 + enable N146, uzavírá N239; do MCU jen stav |
| 2 | dálkové povolení chodu / start | HW záloha k CAN |
| 3 | tlakový spínač oleje | redundance ke snímači |
| 4 | hladina chladicí kapaliny | |
| 5 | zanesení vzduchového filtru | |
| 6 | dobíjení alternátoru (D+) | |
| 7 | voda v palivu | |
| 8 | předehřev / termostat OK | volitelné |
| 9–16 | rezerva | |

**Potřeba:** ~8 pomalých → **16 kanálů (TIC12400-Q1)**, viz kap. 8.1.

**Rychlé binární vstupy:** navíc **6 kanálů** přes komparátory **TLV1814** přímo na GPIO / TIM capture (kap. 8.2) – univerzální vstupy pro OC / push-pull snímače 5–24 V a frekvenční signály (rezerva pro další snímače otáček, průtokoměr apod.), kde nestačí skenování a debounce TIC12400.

### 3.4 Snímač zdvihu jehly G80 – vyhodnocovací obvod

**Princip:** cívka s jádrem v držáku vstřikovače 3. válce. Cívkou teče stejnosměrný předproud, který vytváří magnetické pole. Pohyb jehly mění magnetický tok a indukuje napětí **úměrné rychlosti jehly** a **úměrné předproudu**. Otevření jehly dá kladný impulz, zavření záporný (polarita podle zapojení vodičů). **Počátek vstřiku (SOI)** = náběžná hrana prvního impulzu. Snímač je v **dvoupružinovém držáku** – otevření má dvě fáze (malý předzdvih, pak plný zdvih 0,2–0,4 mm), SOI je začátek **první (menší) vlny**.

| Parametr | Hodnota | Zdroj / pozn. |
|---|---|---|
| odpor cívky | **80–120 Ω** (za tepla až +20 Ω) | servisní dokumentace VW / Audi |
| předproud z ECU | **~30 mA** (Bosch); na konektoru ~3,2 V při zapnutém zapalování (≈ 30 mA · ~105 Ω) | Bosch – kapitola o vstřikovačích, Springer [978-3-322-99413-4_23](https://link.springer.com/content/pdf/10.1007/978-3-322-99413-4_23.pdf); P1247 (go-parts.com) – **ověřit měřením na originální ECU** |
| předproud v naší ECU | **~21 mA** (proudový zdroj z +5 V, víc nedovolí rezerva napětí) | amplituda ~70 % originálu |
| amplituda signálu | neznámá (řádově stovky mV při ~30 mA) | **změřit osciloskopem** |
| četnost impulzů | 1× za 2 otáčky (jen válec 3) → 12,5 Hz při 1500 ot/min | |
| časové rozlišení | 1° KH = 111 µs při 1500 ot/min | cíl přesnosti SOI ~0,5° ≈ 55 µs |

Motor s VP37 nemá snímač vačkového hřídele – G80 slouží v originální ECU i k **rozlišení fáze (válec 3)**. Ověřit, jestli to platí i pro náš motor a G28.

**Zapojení (list `needle.kicad_sch`, U15 = OPA4388):**

```
 +5V ─ FB13 ─ R110 33 Ω (THT 0414, 1 W) ─┬─────────────── J37.1 ─┐
                       C89 100 µF (≥16 V) + C160 100 nF          cívka G80 80–140 Ω
                           GNDA   (RC ~48 Hz: filtr +5V          (plovoucí, oba vodiče do ECU,
                                   + omezení proudu při zkratu)   stíněný kabel, stínění na GNDA jen v ECU)
                                                       J37.2 ─┘
                                                         │   volitelně: TVS SMAJ15A na GNDA (i u J37.1), R_damp J37.1–J37.2 (DNP)
                     C88 100 nF/50 V ◄─────────────────────┤
                      │                                    C
 Vref ─ R202 68k ─┬─ U15D + (12)       U15D out (14) ─ R199 1k ─ B   Q5 BCX56 (SOT-89)
     R203 10k ────┤  C161 1 µF         │                   E
        GNDA      GNDA               C159 1 nF             ├── R200 10 Ω 1 % ── GNDA
                                       │                   │
                              U15D − (13) ── R201 1k ──────┘
                      │
                      └─ R197 100k k Vref, R198 10k → U15A (+), zisk 1 + R111/R112 (výchozí ×2)
                         → U15C Sallen-Key DP (R190/R191 10k, C155 2,2 nF / C156 1 nF → ~10,7 kHz) → R194 100 Ω + C157 2,2 nF
                         → G80_ADC → PB0 (sdílený analogový pin): COMP1_INP1 (+), COMP1 (−) ← DAC1 CH1 (práh)
                                                                 a ADC12_INP9 (záznam v okně, DMA)
                                                                └──► TIM2 CH2 capture (stejný timer jako G28 na CH1) → čas SOI
```

**Proudový zdroj (U15D + Q5):**

- I = V_set / R200 = 0,21 V / 10 Ω ≈ **21 mA**. V_set je dělič R202/R203 z Vref (1,65 V) s filtrem C161 1 µF (~18 Hz). Šum V_set se na kolektor přenáší se ziskem R_cívky / R200 ≈ 8–14, proto musí být V_set dobře filtrované.
- Nízké V_set (0,2 V) šetří napětí – OPA4388 (zero-drift, offset jednotky µV) to umožní.
- **Rezerva napětí** na kolektoru (5 V − R110·I − R_cívky·I − V_set − 0,3 V): 2,1 V (80 Ω) … 0,8 V (140 Ω, horká cívka); při +5V −5 % min. 0,6 V. Omezuje jen impulz směrem dolů (k saturaci Q5). Vyhodnocuje se jen **otevření** jehly, a to má jít nahoru – tam omezení není (kolektor může jít nad +5V). Napájení z vyššího napětí (např. 9V LDO, 30 mA) by dalo jen ~+43 % amplitudy – není potřeba.
- Signál se odebírá z **kolektoru (J37.2)** – proudový zdroj cívku nezatěžuje, na vstup jde celé indukované napětí. Vodiče zapojit tak, aby **otevření jehly dalo na J37.2 kladný impulz**. Polaritu ověřit osciloskopem, případně prohodit vodiče (záložně lze v SW obrátit polaritu COMP1 a dát práh DAC pod Vref).
- **R110 + C89** filtrují +5V (zvlnění horního konce cívky jde na kolektor 1 : 1; 100 µF → ~48 Hz, 470 µF → ~10 Hz) a omezují proud při zkratu J37.1 na zem (152 mA, 0,76 W → R110 THT 0414 s výkonem **1 W**). C89 dimenzovat na ≥16 V (zkrat J37.1 na Vbat).
- **Q5 BCX56** (SOT-89): běžně ~50 mW, při zkratu J37.2 na Vbat ~0,3 W (proud drží zdroj) – SOT-23 (BC817) by nestačil. Na DPS dát pod kolektor měděnou plošku.
- **Smyčka:** R199 1k do báze + C159 1 nF z výstupu na (−) + R201 1k z emitoru = integrační kompenzace (~160 kHz). Při přerušení cívky se výstup OZ saturuje, proud bází je omezen R199 (~2 mA).
- **R_damp (DNP):** indukčnost cívky s kapacitou kabelu a TVS tvoří rezonanční obvod, který proudový zdroj netlumí. Pokud osciloskop ukáže zákmity, osadit ~2,2 kΩ (odebere ~1 mA, signál zeslabí o ~5 %).
- Zkrat J37.1 na Vbat by přes R110 tlačil proud do +5V. Volitelně Schottky (BAT54) v sérii za R110 – ubere 0,3 V rezervy.

**Zesilovač:**

- **AC vazba** (C88 + R197 → HP ~16 Hz) odstraní stejnosměrné napětí na kolektoru (mění se s teplotou cívky). R198 10k chrání vstup OZ (zkrat kabelu na Vbat).
- Zisk U15A výchozí ×2, upravit R111 podle naměřené amplitudy.
- Dolní propust U15C: C155 2n2 / C156 1n → **~10,7 kHz** (Q 0,74, menší zpoždění hrany než 5 kHz; patent US4791809 volí 13 kHz). Kondenzátory C0G.
- **Zpoždění filtru** (desítky µs) je konstantní v čase → kompenzovat v SW kalibrací (odečítat v čase, ne ve stupních).

**Vyhodnocení (SW, M4) – otevření jehly (COMP1 → TIM2 CH2) + ADC záznam v okně:**

1. **Úhlové okno** – capture TIM2 CH2 povolit jen v okně kolem očekávaného SOI válce 3 (z G28 a požadavku N108, např. −15° až +30° vůči HÚ). Rušení mimo okno se ignoruje (případně blanking COMP1 od timeru – ověřit zdroje v RM0399). Na začátku okna timer spustí ADC záznam (100–200 kSPS, DMA; ~2–4 ms).
2. **Adaptivní práh (DAC1)** – z ADC záznamu: základní úroveň a šum (σ) z úseku před impulzem, špička **první (menší) vlny** otevření (předzdvih dvoupružinového držáku). Práh pro další cyklus = základní úroveň + max(k·σ, ~30 % špičky první vlny), filtrovat přes několik cyklů, omezit min./max. Zapnout hysterezi COMP1.
3. **SOI = první capture v okně.** Další hrany v okně (druhá vlna plného zdvihu, zákmity) ignorovat – po prvním zachycení capture zakázat do dalšího okna.
4. **Zpřesnění z ADC** – od bodu průchodu prahem zpět k základní úrovni (nebo extrapolace náběžné hrany) → odstraní závislost zpoždění průchodu na amplitudě. Capture slouží jako rychlý a robustní údaj, ADC jako korekce.
5. **Úhel** – G28 (CH1) i G80 (CH2) mají společnou časovou základnu TIM2: úhel_SOI = úhel posledního zubu G28 + (t_G80 − t_zubu − zpoždění) · ω. Zpoždění filtru je konstantní v µs → odečítat v čase; kalibrovat např. porovnáním s originální ECU (VCDS měřicí blok skutečného počátku vstřiku).
6. **Plausibilita a diagnostika** – stejnosměrná diagnostika snímače se nedělá. Chybějící impulz v okně při běžícím motoru nebo SOI mimo rozsah → DTC a **přepnutí N108 do otevřené smyčky** (podle mapy, stejně jako originální ECU).

**Zavření jehly (EOI) – pro regulaci není potřeba.** Originální ECU používá G80 jen pro počátek vstřiku (regulace N108). Dávka se řídí polohou regulátoru množství (N146 + G149), ne dobou vstřiku. EOI lze volitelně vyhodnotit **jen z ADC záznamu** (záporný impulz – jeho začátek / špička) pro diagnostiku a ladění (doba vstřiku vs. dávka, vadná tryska). Impulz zavření jde na kolektoru dolů, takže ho může omezit saturace Q5 (rezerva 0,6–2,1 V) – začátek impulzu je ale vidět i při omezení. Druhá možnost je po zachycení SOI přepnout polaritu COMP1 a práh DAC pod Vref a zachytit EOI dalším capture – zbytečné, pokud stačí ADC.

**Sdílený pin PB0 (COMP1_INP1 + ADC12_INP9):** obě periferie mohou pin používat současně (každá má vlastní vnitřní analogový přepínač). CubeMX u H7 sdílení analogového pinu nepodporuje (hlásí kolizi, na rozdíl od G4) → pin v CubeMX přiřadit COMP1 a kanál ADC_CHANNEL_9 nastavit ručně v kódu (`HAL_ADC_ConfigChannel`, HAL nastaví i PCSEL). Vzorkovací kondenzátor ADC při každém vzorku krátce zatíží pin → zákmit tlumí C157 2,2 nF (≈ jednotky mV) a hystereze COMP1.

**Proč ne VR obvod (MAX9924):** VR obvod vyhodnocuje průchod nulou za špičkou. U G80 by to odpovídalo maximálnímu zdvihu jehly, ne počátku vstřiku. Jediný kanál MAX9924 navíc patří G28.

**Jediný komparátor:** STM32H747 má COMP1 a COMP2, ale COMP2 koliduje s piny FMC → použitelný je jen **COMP1, a ten patří G80**. Nadproud N146 se proto řeší bez komparátoru MCU (kap. 6.3).

### 3.5 HW ochrana proti přetočení – LM2917-N + komparátory + latch

Motor má jen **jeden snímač otáček – originální G28**. Signál z **MAX9924 (G28)** → převodník f/V **LM2917-N** → komparátory → **latch s nutným resetem**. Vypnutí nezávisí na SW ani na MCU.

**Proč LM2917-N (místo monostabilu 74LVC1G123):**

| Vlastnost | Monostabil + RC | **LM2917-N** |
|---|---|---|
| určení | obecný časovač | **f/V převodník pro otáčkoměry a spínače otáček** |
| převod | V = V_CC · f · t_p, t_p = K · R · C s nejistým K | **V_O = V_CC · f · R1 · C1 · K**, nábojová pumpa, linearita ±0,3 % typ. |
| napájecí reference | V_CC bloku | **vlastní Zenerova dioda (~7,5 V)** → stabilní napájení i reference prahů |
| vstup | logický, bez ochrany | **komparátor s vestavěnou hysterezí** kolem 0 V (DIP-8: vstup proti zemi, chráněný do ±28 V) |
| zvlnění | nabíjení jen na jedné hraně | **zdvojení frekvence** (nabíjí na obou hranách) → menší zvlnění při stejném filtru |
| výstup V_fv | přes RC filtr 2. řádu | vestavěný OZ jako buffer pro ADC |
| napájení / teplota | 1,65–5,5 V | **6–28 V, −40 až +85 °C** (katalogová verze, bez -Q1) |

Faktor K má i u LM2917-N toleranci 0,9–1,1 → **jednorázová kalibrace prahu** je nutná. Přínos je hlavně ve stabilitě (Zenerova dioda, ratiometrické prahy, C0G), odolném vstupu a menším počtu součástek.

**Blokové zapojení:**

```
 +12 V_STAB ── R_Z 680 Ω ──┬──────────────────────── V+ (pin 6) / Zener LM2917-N  →  V_Z ≈ 7,56 V (napájí převodník,
 (boost z 5 V, drží i      └─ 10 µF + 100 nF                                          komparátory i děliče prahů)
  při startu – viz níže)

 MAX9924 COUT ──┬──────────────────────────────────────────► TIM2 CH1 (MCU, regulace otáček)
 (pull-up, pokud│   74LVC1G32
  open-drain)   └──► OR ── C_in 100 nF ──┬── 10 kΩ ──► TACH+ (pin 1)     TACH−/GND (pin 8) ── GND
 TEST_F (MCU TIM ──┘                     R_in 10 kΩ → GND   (AC vazba: signál ±1,65 V kolem 0 V)
  výstup, pull-down)                    │
                                     nábojová pumpa
                                        ├── C1 (C0G, 2,2 nF)
                                        └── výstup pumpy ──┬── R1 (100 kΩ, 0,1 %) ── GND
                                                           ├── C2 (47 nF, filtr) ── GND
                                                           │
                                                           = V_fv (pin 3, vysoká impedance – nic dalšího nepřipojovat)
                                                           │
                                                   OZ LM2917 jako sledovač (pin 4 = pin 7)
                                                           │
                                                           = V_out ≈ V_fv ──┬──► dělič 10k/10k ──► ADC (MCU)
                                                                            ├──► komparátor A (TLV1822-Q1): V_out > V_TRIP ──► OVS̅
                                                                            └──► komparátor B (TLV1822-Q1): V_out < V_STOP ──► STOPPED ──► GPIO (MCU)

  V_TRIP, V_STOP = děliče z V_Z (ratiometricky → nezávislé na V_Z)
  TLV1822-Q1 napájen z V_Z, rail-to-rail vstupy (V_out přímo, bez děliče), výstupy open-drain, pull-up na 3,3 V logiky latche

  POR̅ (TPS3780: 3,3 V a V_Z) ──┐
  OVS̅ ──────────────┬────────────┴─ AND SN74LVC11A/1 ──► PRE̅ ┐
                    │                                        │ D-klopný obvod 74LVC1G74   Q  = TRIP ──► GPIO (MCU, stav)
  RESET_REQ ────────┼───────────┐                            │ (D = 0, CLK = 0, jen          Q̅ ─┐
  (MCU GPIO /       │           ├─ NAND SN74LVC10A/1 ──► CLR̅ ┘  asynchronní PRE̅/CLR̅)          │
   tlačítko, OR)    │  PRE̅ ─────┘                                                              │
                    │                                                                          │
  START_EN ─────────┼──────────────────────┐                                                   │
  (MCU GPIO,        │                      ▼                                                   │
   pull-down 10 kΩ) └──────────────► AND3 SN74LVC11A/2 ◄───────────────────────────────────────┤
                    │                      │                                                   │
                    │                      └──► OVS_OK ──► BTS71033 INx (N109 / N239)          │
                    │                           (pull-down 10 kΩ → bez napájení = vypnuto)     │
                    └──────────────► NAND3 SN74LVC10A/2 ◄──────────────────────────────────────┘
                     (+ START_EN)          │
                                           └──► OVS_DIS ──► DISABLE DRV8873S-Q1 #1 (N146)
                                                (interní pull-up v DRV → bez napájení logiky = Hi-Z)
```

**Princip nábojové pumpy:** při každé hraně vstupního signálu (náběžné i sestupné) se C1 přebije o V_Z / 2 konstantním proudem ~180 µA. Do R1 tak teče průměrný proud úměrný frekvenci a na R1 vzniká **V_fv = V_Z · f · R1 · C1 · K**. C2 paralelně k R1 vyhlazuje zvlnění (τ = R1 · C2).

**Zapojení LM2917-N, pouzdro DIP-8 (P) – pin po pinu:**

```
                                   ┌──── LM2917-N (DIP-8) ────┐
 OR ─ C_in 100 nF ─┬─ 10 kΩ ───────┤ 1  TACH+      TACH−/GND 8├── GND (signálová) – povinně připojit
                 R_in 10 kΩ        │                          │
                  GND              │                          │
   C1 2,2 nF C0G (na GND) ─────────┤ 2  CP1        IN−       7├──┐
 V_fv ──┬──────────────────────────┤ 3  CP2/IN+    V+        6├──┼── V_Z: R_Z 680 Ω z +12 V_STAB, 10 µF + 100 nF
        │                     ┌────┤ 4  EMIT       COL       5├──┼── na V+ (pin 6)
        │                     │    └──────────────────────────┘  │
        │                     └───────────────────────────────────┴── V_out (spoj pinů 4 a 7, sledovač)
        ├── R1 100 kΩ 0,1 % ── GND                                      ├── R_E 22 kΩ ── GND
        └── C2 47 nF ── GND                                             ├── → komparátory A, B (TLV1822-Q1) přímo
                                                                        └── 10 kΩ ──┬── 10 kΩ ── GND   (V_out / 2, max. ~3 V)
            (na V_fv nic dalšího – vysoká impedance R1)                            ├── 10 nF ── GND
                                                                                    └── 1 kΩ ── ADC (MCU)
```

| Pin | Název | Připojení | Pozn. |
|---|---|---|---|
| 1 | TACH+ | výstup OR přes **C_in 100 nF** (AC vazba), **R_in 10 kΩ** na GND, pak **10 kΩ** do pinu | vstup proti zemi, chráněný do ±28 V |
| 8 | TACH−/GND | **GND** | uvnitř spojen se zemí, musí být připojen i zvenku – je to zem celého obvodu |
| 2 | CP1 | **C1 = 2,2 nF C0G** na GND | časovací kondenzátor, min. 500 pF |
| 3 | CP2/IN+ | **R1 100 kΩ ∥ C2 47 nF** na GND → **V_fv** | výstup nábojové pumpy, uvnitř spojen s (+) vstupem OZ; **nic dalšího nepřipojovat** |
| 7 | IN− | EMIT (pin 4) | OZ zapojený jako sledovač |
| 4 | EMIT | spoj s pinem 7 = **V_out**: R_E 22 kΩ na GND, komparátory A, B přímo, dělič 10k/10k → ADC | nízkoimpedanční výstup V_out ≈ V_fv |
| 5 | COL | V+ (pin 6) | kolektor výstupního tranzistoru |
| 6 | V+ | R_Z 680 Ω z +12 V_STAB, **10 µF + 100 nF** k GND | vnitřní Zenerova dioda → V_Z ≈ 7,56 V |

**Proč AC vazba na vstupu:** u DIP-8 je TACH− uvnitř na zemi a vstupní komparátor překlápí kolem **0 V** s hysterezí řádově ±(10–40) mV. Logický signál 0 / 3,3 V by pod zem nikdy neklesl a dolní práh by nemusel spolehlivě překročit. Kondenzátor C_in s R_in udělá ze signálu průběh ±1,65 V kolem nuly (při střídě ~50 %).

- mezní kmitočet C_in · R_in ≈ 16 Hz – s rezervou pod nejnižší frekvencí zubů při protáčení (z = 60, 100 ot/min → 100 Hz),
- sériových 10 kΩ omezuje proud vstupem při záporné půlvlně,
- střída signálu z MAX9924 by měla být blízko 50 % (zub / mezera); při výrazně jiné střídě se úrovně posunou – ověřit osciloskopem, případně zmenšit C_in · R_in,
- bez vstupního signálu je TACH+ přes R_in na 0 V → nábojová pumpa stojí, V_fv = 0.

**Napájení V+:** vnitřní Zenerova dioda je trvale mezi V+ a GND → V+ se napájí **vždy přes rezistor R_Z**, nikdy přímo ze stabilizátoru. Max. proud do V+ je 25 mA, obvod sám potřebuje ~3 mA + zátěž (TLV1822-Q1 ~10 µA, děliče prahů, R_E) ≈ 4 mA.

- **Nenapájet přes R_Z přímo z VBAT:** při 16 V by proud byl daleko nad potřebou, při load dumpu (svorka TVS ~30–40 V) by překročil 25 mA, a při startu (VBAT až ~6 V) by Zenerova dioda přestala stabilizovat.
- **Doporučení:** malý **step-up z 5 V na +12 V** (napájecí větev ECU, která drží i při startu – ověřit), R_Z = (12 − 7,56) / 6,5 mA ≈ **680 Ω** (0,25 W) → stabilní V_Z nezávislé na VBAT.
- Alternativa: automobilový LDO z VBAT na ~10–12 V – při startu ale klesne s baterií.

**Komparátory – TLV1822-Q1 (dvojitý, rail-to-rail vstup, otevřený drain, SOIC-8 TLV1822QDRQ1), napájený z V_Z:**

Komparátory jsou připojené **přímo na V_out** (spoj pinů 4 a 7 LM2917), bez děliče. V_out může dojít až k ~6 V, tj. blízko napájení V_Z – proto komparátor se vstupním rozsahem **včetně obou napájecích větví** (rail-to-rail). LM2903 má rozsah jen do V_CC − 1,5 V a z V_Z by vyžadoval dělič.

| Parametr | TLV1822-Q1 | Pro náš obvod |
|---|---|---|
| napájení | 2,4–40 V | z V_Z = 7,56 V ✔ |
| vstupní rozsah | rail-to-rail | V_out 0–6 V přímo, bez děliče ✔ |
| výstup | otevřený drain, pull-up až do 40 V nezávisle na napájení | pull-up na 3,3 V přímo do logiky latche ✔ |
| offset / vstupní proud | 0,5 mV typ. / CMOS (pA) | V_out ani děliče prahů nezatěžuje ✔ |
| odběr | ~5 µA / kanál | zanedbatelný v R_Z ✔ |
| zpoždění | ~420 ns | ✔ (signál se mění v ms) |
| teplota / kvalifikace | −40 až +125 °C, AEC-Q100 grade 1 | ✔ |
| pouzdro | **SOIC-8 (D) – TLV1822QDRQ1** | ✔ |

- **Vnitřní POR:** do dosažení min. napájení drží výstup v definovaném stavu → bez falešných impulzů při zapínání a vypínání.
- **Prahy** z děliče z V_Z → převod LM2917 i prahy jsou ratiometrické k V_Z.
- Pinout SOIC-8 standardní pro dvojitý komparátor – **ověřit v datasheetu**.

**Zapojení (pinout SOIC-8: 1 OUT1, 2 IN1−, 3 IN1+, 4 GND, 5 IN2+, 6 IN2−, 7 OUT2, 8 VCC):**

```
                    V_Z (7,56 V)                                      +3,3 V
                     │                                                 │
                   R_a 200 kΩ                                       R_pu 10 kΩ
                     │                                                 │
                     ├──────────────── pin 3 IN1+ ──┐                  │
                     │                              │ A    pin 1 OUT1 ─┴──────────► OVS̅ (do AND SN74LVC11A)
                   R_b 100 kΩ + R_cal               │                  │
                     │                ┌─ pin 2 IN1− ┘                  │
                    GND               │                                │
                     ▲                └──── V_out (pin 4/7 LM2917)     │
                     └───────────── R_h 3,9 MΩ ────────────────────────┘   (hystereze A: z OUT1 na IN1+)

                    V_Z                                               +3,3 V
                     │                                                 │
                   R_c 470 kΩ                                       R_pu 10 kΩ
                     │                                                 │
                     ├──────────────── pin 5 IN2+ ──┐                  │
                     │                              │ B    pin 7 OUT2 ─┴──────────► STOPPED ──► GPIO (MCU)
                   R_d 10 kΩ                        │                  │
                     │                ┌─ pin 6 IN2− ┘                  │
                    GND               └──── V_out                      │
                     ▲                                                 │
                     └───────────── R_hB 2,2 MΩ ───────────────────────┘   (hystereze B: z OUT2 na IN2+)

   pin 8 VCC ← V_Z, 100 nF k GND u pinu;  pin 4 GND ← signálová zem
```

**Funkce:** výstup je v 0 (tranzistor sepnut), když IN− > IN+; jinak je uvolněn a pull-up ho drží v 1.

- **A (přetočení):** IN− = V_out, IN+ = V_TRIP. Normálně V_out < V_TRIP → OUT1 = 1. Při přetočení V_out > V_TRIP → **OUT1 = 0 = OVS̅**.
- **B (motor stojí):** IN− = V_out, IN+ = V_STOP. Motor stojí → V_out < V_STOP → **OUT2 = 1 = STOPPED**; točí se → OUT2 = 0.

**Hystereze (kladná zpětná vazba z výstupu na vstup +):**

Dělič prahu má Théveninův odpor R_th = R_a ∥ R_b. Odpor R_h z výstupu posouvá napětí na IN+ podle stavu výstupu:

- výstup = 1 (OK, přes R_pu na 3,3 V) → IN+ mírně **vyšší** = horní práh V_H,
- výstup = 0 (přetočení) → IN+ **nižší** = dolní práh V_L,
- **ΔV = V_H − V_L ≈ 3,3 V · R_th / (R_h + R_pu + R_th)**.

| | Hodnota | Výsledek |
|---|---|---|
| A | R_th ≈ 75 kΩ, R_h = 3,9 MΩ | ΔV ≈ 62 mV ≈ **2 % otáček** – vybaví při V_H, uvolní až pod V_L |
| B | R_th ≈ 10 kΩ, R_hB = 2,2 MΩ | ΔV ≈ 15 mV ≈ 9 ot/min |

Hystereze A zabrání kmitání výstupu, když se otáčky drží těsně u prahu (zvlnění V_out, šum). Latch za komparátorem by kmitání stejně zachytil, ale čistá hrana je spolehlivější. Na vstupy IN+ nedávat kondenzátor – zpomalil by kladnou zpětnou vazbu.

**Výpočet prahů (příklad z = 60, V_Z = 7,56 V):**

- **V_TRIP:** při 115 % je V_out ≈ 2,87 V · K; pro K = 0,9–1,1 je potřeba V_TRIP 2,58–3,16 V,
- R_a = 200 kΩ, **R_b = 100 kΩ + R_cal 0–47 kΩ** → V_TRIP ≈ 2,52–3,20 V; **R_cal vybrat při kalibraci** (TEST_F na f_TRIP → najít hodnotu, kdy OUT1 právě překlopí); pevný rezistor, ne trimr (vibrace),
- **V_STOP:** R_c = 470 kΩ, R_d = 10 kΩ → ≈ 0,16 V ≈ 95 ot/min,
- vstupy TLV1822-Q1 jsou CMOS (vstupní proud řádově pA) → V_out ani děliče prahů nezatěžují,
- **ADC** potřebuje dělič dál (rozsah ADC 3,3 V, V_out až ~6 V): V_out → 10 kΩ / 10 kΩ + 10 nF → 1 kΩ → ADC; MCU přepočítá × 2.

**Funkce latche:**

| Stav | Podmínka | Výsledek |
|---|---|---|
| přetočení | V_out > V_TRIP → OVS̅ = 0 | **přímo:** OVS_OK = 0 (BTS71033 INx), OVS_DIS = 1 (DISABLE N146); **zároveň** PRE̅ = 0 → TRIP = 1 (latch) |
| otáčky klesnou pod práh | OVS̅ = 1 | OVS_OK zůstává 0 – drží ho latch (Q̅ = 0) až do resetu |
| zapnutí napájení / pokles V_Z | POR̅ = 0 → PRE̅ = 0 | TRIP = 1 → **před startem nutný reset** |
| reset | RESET_REQ = 1 **a** PRE̅ = 1 (není přetočení ani POR) | CLR̅ = 0 → TRIP = 0 → výstupy povoleny, pokud START_EN = 1 |
| reset při přetočení / při POR | PRE̅ = 0 | reset se neprovede – **nastavení má přednost** (NAND je blokován samotným PRE̅ → PRE̅ a CLR̅ nikdy nejsou aktivní současně) |

- **Dvě cesty vypnutí:** OVS̅ vypíná výstupy **přímo** (bez zpoždění latche, funguje i při poruše klopného obvodu) a současně nastaví latch, který vypnutí **drží**.
- **Povolení startu z MCU (START_EN):** třetí vstup výstupních hradel. MCU jím může výstupy kdykoli vypnout, ale **nemůže je zapnout proti ochraně** (TRIP nebo OVS̅ = 0 má přednost). Pull-down 10 kΩ → při resetu MCU / nenakonfigurovaném GPIO je START_EN = 0 = vypnuto.

**Výstupy ochrany a kontrola úrovní (logika napájená 3,3 V, LVC: V_OH ≥ ~2,9 V při 100 µA, V_OL ≤ 0,1 V):**

| Signál | Kam | Polarita cíle | Úrovně cíle | Hodnocení |
|---|---|---|---|---|
| **OVS_OK** = Q̅ · OVS̅ · START_EN (AND3 SN74LVC11A/2) | BTS71033-6ESA, vstup **INx** kanálu N109 (případně N239) | „high“ = kanál smí sepnout | vstupy kompatibilní s 3,3 V a 5 V logikou (datasheet Infineon); prahy V_IN(L) / V_IN(H) **ověřit v kap. 5.5 datasheetu** (typicky ~0,8 / ~2,0 V) | ✔ úrovně souhlasí; pull-down 10 kΩ na GND (doporučení Infineon pro nepoužitý vstup a zároveň bezpečný stav) |
| **OVS_DIS** = NOT(Q̅ · OVS̅ · START_EN) (NAND3 SN74LVC10A/2) | DRV8873S-Q1 #1 (N146), vstup **DISABLE** | **„high“ = můstek Hi-Z** (opačná polarita než OVS_OK → proto NAND) | V_IL ≤ 0,8 V, V_IH ≥ 1,6 V, interní pull-up na DVDD (5 V) | ✔ úrovně souhlasí; při odpojené / nenapájené logice (výstupy LVC mají I_off – vysoká impedance) drží interní pull-up DISABLE = 1 → Hi-Z (bezpečný stav). Do vstupu teče z pull-upu jen desítky µA – výstup LVC je snese. |

- **Dvě oddělená pouzdra** – AND (SN74LVC11A: PRE̅, OVS_OK) a NAND (SN74LVC10A: CLR̅, OVS_DIS) místo jednoho AND + invertoru: OVS_OK a OVS_DIS jsou v různých IO, porucha jednoho pouzdra nevyřadí obě cesty vypnutí. Nepoužitá hradla: vstupy na GND. Obě řady LVC mají I_off – **nenahrazovat řadou HC** (bez I_off by nenapájený výstup stáhl DISABLE přes ochrannou diodu do 0 → N146 povolen).

  | IC (SOIC-14) | Hradlo (piny vstupy → výstup) | Vstupy | Výstup |
  |---|---|---|---|
  | **SN74LVC11ADR** (3× AND3) | 1 (1, 2, 13 → 12) | POR̅, OVS̅, +3,3 V | PRE̅ |
  | | 2 (3, 4, 5 → 6) | Q̅, OVS̅, START_EN | OVS_OK |
  | | 3 (9, 10, 11 → 8) | GND, GND, GND | nezapojeno |
  | **SN74LVC10ADR** (3× NAND3) | 1 (1, 2, 13 → 12) | RESET_REQ, PRE̅, +3,3 V | CLR̅ |
  | | 2 (3, 4, 5 → 6) | Q̅, OVS̅, START_EN | OVS_DIS |
  | | 3 (9, 10, 11 → 8) | GND, GND, GND | nezapojeno |

  Pin 7 = GND, pin 14 = VCC (+3,3 V, 100 nF) – pinout ověřit v datasheetu. Ostatní logika: OR **SN74LVC1G32DBVR**, klopný obvod **SN74LVC1G74DCUR**.
- **N146 (PWM):** DISABLE = 1 → výstupy DRV8873 Hi-Z → proud cívkou zanikne přes diody → vratná pružina nastaví nulovou dávku. Deglitch DISABLE je 2,5 µs, reakce prakticky okamžitá. Nepoužívat nSLEEP – probuzení trvá až 1,5 ms a SPI konfigurace by se musela obnovit.
- **BTS71033 – nutné nastavení SPI:** výchozí stav (HWCR.COL = 0) je **OR** vstupu INx a SPI bitu OUT.OUTn – SW by mohl kanál sepnout i při OVS_OK = 0. Proto po startu nastavit **HWCR.COL = 1** (**AND**: kanál sepne jen při OUT.OUTn = 1 **a** INx = „high“) a nastavení cyklicky zpětně kontrolovat. HWCR.COL platí pro všechny kanály s INx vstupem – ostatní kanály na IN0–IN3 pak potřebují také „high“ na svém vstupu.

  | OVS_OK (INx) | OUT.OUTn (SPI) | Kanál N109 |
  |---|---|---|
  | 0 | 0 | vypnuto |
  | 0 | 1 | **vypnuto** – HW ochrana má přednost |
  | 1 | 0 | vypnuto – SW nepovolil |
  | 1 | 1 | **sepnuto** |

  N109 tedy **zapíná SW** (bit OUT), HW ochrana jeho sepnutí jen **povoluje**. Pořadí při startu: HWCR.COL = 1 (zpětně přečíst) → test ochrany (TEST_F) → reset latche → START_EN = 1 → OUT.OUTn = 1.

- **Ostatní vstupy INx BTS71033** (kanály ovládané jen přes SPI): při HWCR.COL = 1 musí být v log. 1, jinak kanál nesepne. **Nepřipojovat napevno na log. 1** – po zapnutí / resetu registrů je HWCR.COL = 0 (OR) a kanál by sepnul ihned (např. startér, žhavení); totéž v režimu Limp Home (kanály řídí jen INx). Proto:
  - zbylé INx spojit na jeden GPIO MCU **BTS_IN_EN** s **pull-down 10 kΩ**; MCU ho nastaví do 1 až po zápisu a zpětném přečtení HWCR.COL = 1,
  - **LHI** přes 10 kΩ na GND (Limp Home nepoužit),
  - BTS71033 má 6 kanálů, ale jen 4 vstupy IN0–IN3 – přiřazení kanálů ke vstupům ověřit v datasheetu; kanály bez INx se řídí jen přes SPI a COL je neovlivní,
  - SW cyklicky kontroluje HWCR.COL; při zjištění COL = 0 (reset registrů) okamžitě BTS_IN_EN = 0, znovu nastavit COL = 1 a teprve pak BTS_IN_EN = 1.
- **Omezení BTS71033:** blokování přes INx závisí na správném nastavení SPI registru (SW může COL vrátit na 0). Při resetu registrů (POR, Limp Home) se COL vrací na 0, ale OUT bity také na 0 → kanál řídí jen INx → bezpečné. Pro plně nezávislé vypnutí N109 lze zvážit **sériový spínač** napájení N109 řízený OVS_OK mimo BTS71033 (např. low-side MOSFET).
- **STOPPED jde jen do MCU.** Podmínka „reset jen v klidu“ už **není hlídaná HW** – hlídá ji SW: MCU smí vyslat RESET_REQ jen při STOPPED = 1, V_out ≈ 0, otáčkách z TIM2 = 0 a bez impulzů G80. Reset za chodu by latch zrušil, ale při otáčkách pod prahem to nevadí (OVS̅ = 1) a nad prahem reset neprojde (PRE̅ = 0).
- Tlačítko resetu (pokud se použije) obchází kontrolu SW – umístit tak, aby bylo použitelné jen u stojícího motoru, nebo vést jen do MCU.

**Signál POR̅ – dohled napájení bloku ochrany:**

Po zapnutí napájení je stav klopného obvodu 74LVC1G74 **náhodný**. Bez POR̅ by latch mohl začít ve stavu OK a motor by šel nastartovat bez testu a resetu. POR̅ proto drží PRE̅ = 0, dokud nejsou obě napájení v pořádku, a ještě chvíli poté.

```
                    +3,3 V                                   +3,3 V
                       │                                        │
  +3,3 V ── R 160 kΩ ──┼── SENSE1                             R_pu 10 kΩ
            R 100 kΩ ──┘        TPS3780xx (5 % hystereze)       │
                                VDD ← +3,3 V, 100 nF   OUT1 ────┤
  V_Z ───── R 487 kΩ ──┬── SENSE2                      OUT2 ────┴──► POR̅ ──► AND (PRE̅)
            R 100 kΩ ──┘        GND
```

**Volba obvodu – TPS3780 místo TPS3779:** obě varianty jsou stejný dvoukanálový dohled (VDD 1,5–6,5 V, práh SENSE V_IT+ = 1,194 V ±1 %), liší se výstupem:

| | TPS3779 | **TPS3780** |
|---|---|---|
| výstup | push-pull | **open-drain** |
| spojení OUT1 + OUT2 do jednoho POR̅ | nutné hradlo AND | **přímo** (wired-AND, jeden pull-up) |

**Bez zpoždění a bez Schmittova obvodu:** TPS377x/378x nemá zpoždění resetu a není potřeba. Klopný obvod se nastaví do TRIP už během náběhu napájení – pracuje od 1,65 V, zatímco POR̅ drží 0 až do ~3,1 V (3,3 V) a ~7 V (V_Z). Po uvolnění POR̅ zůstává latch v TRIP až do RESET_REQ (pull-down → 0 po resetu MCU). Komparátor po zapnutí také nevadí – V_out = 0 → OVS̅ = 1. POR̅ má rychlou hranu (open-drain + 10 kΩ, bez kondenzátoru) → stačí běžný vstup LVC. Kondenzátor na POR̅ **nepřidávat** – pomalá hrana by na ne-Schmittově vstupu LVC mohla způsobit kmitání.

**Hystereze – 5 %** (volí se výběrem typu, platí pro oba kanály):

| Hystereze | 3,3 V kanál (náběh / pokles) | V_Z kanál (náběh / pokles) | Hodnocení |
|---|---|---|---|
| 0,5 % / 1 % | 3,10 / 3,08–3,07 V | 7,01 / 6,97–6,94 V | 15–70 mV – zvlnění ze step-upu a rušení může výstup rozkmitat → falešné TRIP |
| **5 %** | **3,10 / 2,95 V** | **7,01 / 6,66 V** | ~155 / ~350 mV – odolné proti rušení, pokles stále bezpečně nad mezí funkce logiky i LM2917 |
| 10 % | 3,10 / 2,79 V | 7,01 / 6,31 V | zbytečně hluboko – logika i převodník by pracovaly delší dobu mimo jmenovité napětí, než ochrana zareaguje |

- **Práh náběhu** (V_IT+) se volí děličem: V = 1,194 V · (1 + R_top / R_bot); práh poklesu je o hysterezi níž.
- **3,3 V:** 160 kΩ / 100 kΩ → 3,10 V náběh – pod tolerancí 3,3 V (−3 % = 3,2 V), ale nad min. napětím LVC logiky.
- **V_Z:** 487 kΩ / 100 kΩ → 7,01 V náběh, 6,66 V pokles. **Ověřit min. Zenerovo napětí LM2917-N v datasheetu** – náběhový práh musí být bezpečně pod ním, jinak POR̅ po zapnutí neuvolní.
- SENSE vstupy snesou max. 6,5 V – V_Z jde proto vždy přes dělič (na SENSE2 je ~1,2 V).
- Proud děliči ~12 µA, odběr obvodu ~2 µA – zanedbatelné.

- **3,3 V** (napájení logiky latche): drží PRE̅ = 0 při náběhu, dokud logika spolehlivě nefunguje.
- **V_Z** (napájení LM2917 a komparátorů): pokles V_Z (např. přerušený R_Z, výpadek +12 V_STAB) → TRIP. Bez napájení by V_out = 0 a ochrana by nevybavila.
- **Bez napájení 3,3 V** dohled ani logika nefungují – pull-up nemá napětí (POR̅ = 0) a výstup OVS_OK drží pull-down → řetězec rozpojen.
- Volitelně: POR̅ přivést i do GPIO MCU pro diagnostiku.

**Dimenzování (příklad, počet zubů z ověřit):**

- frekvence: f = z · n / 60; vypínací frekvence f_TRIP = z · 1,15 · 1500 / 60,
- **R1 · C1 = V_fv,TRIP / (V_Z · f_TRIP)**, kde V_fv,TRIP je napětí V_fv (= V_out) při vypínacích otáčkách – komparátor ho vidí přímo,
- příklad z = 60: f_TRIP = 1725 Hz, V_Z = 7,5 V, cíl V_fv,TRIP ≈ 3 V → R1 · C1 ≈ 230 µs → **R1 = 100 kΩ (0,1 %), C1 = 2,2 nF (C0G)** → V_fv ≈ 2,8 V při 115 %, ≈ 2,5 V při 1500 ot/min,
- kontrola nábojové pumpy: průměrný proud V_fv / R1 ≈ 28 µA ≪ 180 µA, doba přebití C1 ≈ C1 · V_Z / 2 / 180 µA ≈ 46 µs ≪ půlperioda 290 µs,
- **C2 = 47 nF** → τ ≈ 4,7 ms, ustálení ~15 ms, zvlnění malé díky zdvojení frekvence; při malém počtu zubů C2 zvětšit (pomalejší odezva),
- V_TRIP **kalibrovat** výběrem R_cal v děliči R_a / R_b (tolerance K 0,9–1,1) při oživení podle TEST_F,
- V_STOP odpovídá např. < 50–100 ot/min (pod startovacími otáčkami).

**Chování při startu:**

- **Zapnutí napájení:** POR̅ drží latch ve stavu TRIP, dokud se neustálí 3,3 V i V_Z a filtr. C2 začíná od 0 V → komparátor A přetočení nehlásí.
- **Protáčení startérem (~200–300 ot/min):** V_fv ≈ 0,3–0,5 V – hluboko pod V_TRIP, nad V_STOP. Výpadky impulzů z MAX9924 V_fv jen snižují → nehrozí falešné vybavení.
- **Pokles napětí baterie při startu:** LM2917-N je napájen přes R_Z ze stabilizovaných +12 V (step-up z 5 V) → V_Z se při poklesu VBAT nemění, pokud drží 5V větev ECU. Kdyby V_Z kleslo, supervizor V_Z nastaví TRIP – při napájení přímo z baterie by to vypínalo motor při každém startu. **Ověřit, že 5V větev drží i při studeném startu.**
- **Rozběh na 1500 ot/min:** filtr (τ ≈ 4,7 ms) sleduje rozběh se zpožděním ~5 ms (při rozběhu za 1–2 s chyba < 1 %). Ochrana vybaví nanejvýš o pár ms později.
- **Přeběh otáček po startu:** pokud regulátor přeběhne nad práh, ochrana vybaví – regulaci startu ladit s rezervou pod V_TRIP.
- **Rušení od startéru:** vstup LM2917 má hysterezi; kabel G28 přesto stínit a vést mimo silové vodiče startéru.

**Spolehlivost – slabá místa a opatření:**

| Riziko | Dopad | Opatření |
|---|---|---|
| tolerance K (0,9–1,1), drift R1 / C1 | posun prahu, rezerva mezi jmenovitými a vypínacími otáčkami je jen 15 % | R1 0,1 %, C1 C0G, **kalibrace V_TRIP** při oživení, MCU průběžně porovnává V_out s otáčkami z TIM2 → odchylka > ~3 % = DTC |
| zvlnění otáček (spalovací pulzy 4 válců = 50 Hz při 1500 ot/min) a mezera v kole (např. 60-2 → 25 Hz) | modulace V_fv | ověřit tvar kola G28, měřit zvlnění V_fv; případně zvětšit C2 nebo posunout práh |
| převodník / sledovač / komparátor **zaseknutý v 0** (V_out = 0) | ochrana nikdy nevybaví – **skrytá porucha** | **test přes TEST_F před každým startem** (prověří celý řetězec LM2917 → sledovač → komparátor → latch → řetězec), MCU za chodu kontroluje V_out vs. TIM2 |
| ztráta napájení V_Z (přerušený R_Z) | V_fv = 0 | supervizor V_Z → TRIP |
| zaseknutí v 1 (výstup A = 0) | vybavení | bezpečný směr |
| výpadek signálu G28 | V_fv = 0 → HW nevybaví | SW kontrola pomocí G80 (viz Omezení níže) |
| porucha latche / bezpečnostního řetězce | | Q̅ s pull-down → bez napájení / při vadném IO řetězec rozpojen; stav TRIP čte MCU |

Řešení je **spolehlivé, pokud se před každým startem provede test a MCU za chodu hlídá shodu V_fv s TIM2**. Přesnost vypínacích otáček po kalibraci počítat ~±2–3 %. Pokud by bylo potřeba ještě přesnější vypínání, alternativou je samostatný malý MCU s krystalem (čítač period G28) se stejnou latch logikou – za cenu vlastního SW.

**Diagnostika a test (MCU):**

- MCU čte **TRIP** a **STOPPED** (GPIO) a **V_out** (ADC). V_out porovnává s otáčkami z TIM2 → odhalí drift nebo poruchu f/V převodníku.
- **Test před startem:** motor stojí → MCU pustí na TEST_F frekvenci > f_TRIP → ověří, že TRIP = 1 a STOPPED = 0. Pak reset a start. Chyba MCU během chodu (falešná frekvence na TEST_F) může vést jen k vypnutí (bezpečný směr).
- MCU smí **žádat reset** jen v klidu (STOPPED = 1, TIM2 i G80 bez impulzů); HW navíc reset zablokuje při přetočení nebo POR.

**Omezení – jediný snímač otáček:** Při ztrátě signálu G28 (vadný snímač, kabel, MAX9924) je V_fv = 0 → HW ochrana nevypne a komparátor B hlásí „stojí“. Druhý snímač otáček není, proto se tato porucha pokrývá SW pomocí **G80** (kap. 3.4):

- G80 dává **1 impulz za 2 otáčky** (válec 3) → hrubé, ale na G28 nezávislé měření otáček (při 1500 ot/min 12,5 Hz),
- impulzy G80 bez impulzů G28 (nebo nesoulad otáček G28 vs. G80) → SW vypne bezpečnostní řetězec (N109, DISABLE DRV8873S-Q1, N239) a zapíše DTC,
- SW přetočení i z G80 (záloha, pomalejší odezva – 1 vzorek za 80 ms při 1500 ot/min),
- MCU **nežádá reset latche**, pokud přichází impulzy G80 (motor se točí, i když G28 hlásí klid),
- G80 impulz dává jen při vstřiku → při běhu bez dávky (motor roztáčený generátorem / zpětný chod při odlehčení) nemusí být k dispozici; jde o diagnostiku, ne o plnohodnotný druhý snímač,
- volitelně: **frekvence generátoru** (izolované měření napětí generátoru) jako další nezávislý zdroj otáček – 50 Hz ↔ 1500 ot/min.

---

## 4. Akční členy a výstupy

| Akční člen | Popis | Odpor (orient.) | Řízení | Driver |
|---|---|---|---|---|
| **N146** | regulátor množství paliva (otočný magnet, vratná pružina = nulová dávka) | ~0,5–2,5 Ω | proudová smyčka, PWM 1–5 kHz, poloha z G149 | **H-můstek DRV8873S-Q1**, proud z IPROPI |
| **N108** | ventil počátku vstřiku (předvstřik) | ~12–20 Ω | PWM **~45 Hz**, zpětná vazba G80 | polomůstek **DRV8873S-Q1** |
| **N75** | ventil plnicího tlaku | ~25–35 Ω | PWM **~300 Hz** (EDC15, VNT turbo AHU/ALH); wastegate turbo (1Z, MSA15) jen ~4–8 Hz; zpětná vazba G71 | polomůstek DRV8873S-Q1 |
| **N18** | ventil EGR | ~14–20 Ω | PWM (předpoklad ~300 Hz jako N75, ověřit); u elektrocentrály často EGR zaslepeno → rezerva | polomůstek DRV8873S-Q1 |
| **N109** | elektromagnetický uzávěr paliva | – | ON/OFF, **bezpečnostní řetězec** | high-side spínač / relé |
| **N239** | přepínací ventil klapky sacího potrubí (ALH/AHU) | – | ON/OFF; při zastavení uzavře sání → **druhá nezávislá cesta zastavení**, zařadit do bezpečnostního řetězce | high-side / low-side smart FET |
| startér | relé | – | ON/OFF | low-side smart FET |
| žhavení | relé J52 | – | ON/OFF | low-side smart FET |
| ventilátor chladiče | | – | PWM / relé | polomůstek DRV8873S-Q1 (do 10 A peak) / smart FET |
| podávací čerpadlo paliva | | – | ON/OFF | low-side smart FET |
| předehřev chladicí kapaliny | | – | ON/OFF | relé |
| výstup PORUCHA / PŘIPRAVEN | pro nadřazené řízení | – | ON/OFF | low-side smart FET |

Frekvence N108 (~45 Hz) a N75 (~300 Hz) jsou z veřejných zdrojů (T4-Wiki, ecuconnections, TDIClub) – ověřit osciloskopem na originální ECU.

### 4.1 Potřeba PWM výstupů

| # | Výstup | Povinnost | Frekvence | Driver |
|---|---|---|---|---|
| 1 | N146 | povinné | kHz (proudová smyčka) – změřit | DRV8873S-Q1 **#1**, H-můstek |
| 2 | N108 | povinné | ~45 Hz | DRV8873S-Q1 **#2**, OUT1 (polomůstek) |
| 3 | N75 | povinné | ~300 Hz (VNT) / ~4–8 Hz (wastegate) | DRV8873S-Q1 **#2**, OUT2 (polomůstek) |
| 4 | N18 | volitelné (EGR často zaslepeno) | ~300 Hz (ověřit) | DRV8873S-Q1 **#3**, OUT1 (polomůstek) |
| 5 | ventilátor chladiče | volitelné | dle ventilátoru | DRV8873S-Q1 **#3**, OUT2 (polomůstek) |
| 6–7 | rezerva (např. 2. ventilátor, N239 v PWM, další ventil / klapka) | rezerva | volitelná (vlastní timer) | DRV8873S-Q1 **#4**, OUT1 + OUT2 (2 polomůstky nebo 1 H-můstek) |
| – | G149 (frekvenční metoda) | signálový obvod (bez driveru) | dle obvodu – ověřit | TIM8 / HRTIM |

**Výsledek:** 3 povinné + 2 volitelné silové PWM + 2 rezervní → **4× DRV8873S-Q1** (1× H-můstek + 6 polomůstků, resp. #4 i jako 2. H-můstek). Jednotný driver = jeden typ součástky, jedna knihovna SPI, záměnnost kanálů, 10 A peak na každém výstupu.

---

## 5. Souhrnná tabulka potřeby signálů

| Typ | Potřeba | Doporučená kapacita | Realizace |
|---|---|---|---|
| Analogové | 10–11 | **16** | 2× ADS8678 (SPI) |
| G149 (speciální) | 1 | 1 | frekvenční metoda (princip LVDT) + TIM capture |
| EGT | 1 | 1–2 | MAX31856 (SPI) |
| Frekvenční (VR / speciální) | 2 | **2** | MAX9924 (G28, kap. 3.5) + vlastní obvod G80 (kap. 3.4) + TIM capture |
| Binární pomalé | ~8 | **16** | TIC12400-Q1 (SPI), kap. 8.1 |
| Binární rychlé | rezerva | **6** | 2× TLV1814 → GPIO / TIM capture, kap. 8.2 |
| PWM výstupy | 3 povinné + 2 volitelné | **7 (1 H + 6 polomůstků)** | **4× DRV8873S-Q1** (SPI): #1 N146, #2 N108 + N75, #3 N18 + ventilátor, #4 rezerva |
| ON/OFF výstupy | 7–9 | **8–10** | smart low-side FET / relé (vč. N239) |
| Proudy (IPROPI) | 5 | 7–8 | interní ADC STM32H747 (IPROPI1 čipu #1 pro N146 + IPROPI1/2 čipů #2, #3, #4) |
| CAN | J1939 + rezerva | 2× izolovaný CAN | FDCAN1/2 + 2× ADM3055E |
| Ethernet | 2 porty (switch) | 10/100 Mbit | RMII + **KSZ8863RLL** |
| USB | 1 port (OTG) | HS/FS, izolovaný | ISOUSB211 + TPS2553 |
| RS485 | 1 port, Modbus RTU | izolovaný | USART + DE + ADM2587E |
| Displej | 1 | 7" 800×480, RPi kompatibilní, MIPI DSI **1 lane** | DSIHOST + LTDC |
| SDRAM | 1 | 32bit, ≥16 MB | FMC |

---

## 6. PWM výstupy – jednotný driver DRV8873S-Q1

Všechny silové PWM výstupy řeší **4× DRV8873S-Q1** (varianta **S** = SPI; varianta H = konfigurace piny):

- 4,5–38 V, **10 A peak**, R_DS(on) HS+LS 150 mΩ (25 °C), HTSSOP-24 PowerPAD, AEC-Q100 grade 1,
- režimy PH/EN, PWM (IN1/IN2), **nezávislé polomůstky** (2 solenoidy / čip) – volí se přes SPI,
- integrované snímání proudu horních FET → **IPROPI**,
- ochrany UVLO, CPUV, OCP, zkrat na baterii / kostru, **detekce přerušené zátěže**, TSD; diagnostika přes nFAULT a SPI registry,
- spread spectrum (EMI).

| Čip | Režim | OUT1 | OUT2 | IN1 | IN2 |
|---|---|---|---|---|---|
| **#1** | PWM (IN1/IN2), H-můstek | N146 | N146 | TIM1 CH1 | GPIO / TIM1 CH1N |
| **#2** | nezávislé polomůstky | N108 | N75 | TIM4 CH1 (~45 Hz) | TIM3 CH1 (~300 Hz) |
| **#3** | nezávislé polomůstky | N18 | ventilátor | TIM3 CH2 (~300 Hz) | TIM4 CH2 |
| **#4** | nezávislé polomůstky / H-můstek (dle osazení) | rezerva | rezerva | TIM12 CH1 | TIM12 CH2 |

Čip #4 má vlastní timer (TIM12) → frekvence rezervních výstupů nezávislá na ostatních ventilech; obě poloviny sdílejí periodu TIM12.

### 6.1 Společné zapojení a SPI

```
VBAT_SW (za hlavním relé, pojistka)
   │
 DRV8873S-Q1 ×4
   VM      ← VBAT_SW, 10–47 µF + 100 nF u každého čipu
   IN1/IN2 ← TIMx_CHy (3,3 V logika)
   nSLEEP  ← GPIO + pull-down (po resetu vypnuto)
   DISABLE ← bezpečnostní řetězec (pull-up → výstupy Hi-Z bez MCU)
   nFAULT  → GPIO/EXTI, open-drain; čipy #2–#4 společný pull-up (wired-OR), čip #1 samostatně i na TIM1 BKIN
   IPROPI1/2 → R + RC → ADC
   SPI: SCLK, SDI, SDO, nSCS ← SPI4 + 4× CS (samostatné nSCS pro každý čip)
```

- SPI: 16bit rámce, mode 1 (CPOL = 0, CPHA = 1), ≤ 5 MHz – ověřit v datasheetu,
- po startu M4 zapíše konfiguraci (režim, slew rate, OCP, open-load) a **zpětně ji vyčte** – teprve pak nSLEEP = 1 a start timerů,
- cyklicky (např. 10–100 ms) čtení stavových registrů → diagnostika DM1 (zkrat, přerušení, přehřátí),
- detekce přerušené zátěže v klidu (off-state open-load) před startem motoru.

### 6.2 Malé ventily (N108, N75, N18, ventilátor, rezerva) – čipy #2, #3, #4

```
 DRV8873S-Q1 (režim nezávislých polomůstků, 2 ventily / čip)
   OUT1 ──── cívka ──── GND power
   OUT2 ──── cívka ──── GND power
```

- synchronní usměrnění (v pauze PWM vede dolní FET) → bez nulové diody,
- nábojová pumpa → duty 0–100 %,
- zkrat vodiče na kostru = nadproud → vypnutí → ventil OFF (bezpečný stav),
- kompenzace napětí baterie nebo proudová regulace přes IPROPI (měří jen proud horním FET → vzorkovat v zapnuté fázi PWM),
- ventily s různou frekvencí (N108 ~45 Hz vs. N75/N18 ~300 Hz) musí být na **různých timerech** – kanály jednoho timeru sdílejí periodu (viz kap. 12); obě poloviny čipu lze budit z různých timerů,
- velká rezerva proudu (10 A) → kanál použitelný i pro ventilátor, relé nebo jiný větší solenoid.

### 6.3 Regulátor množství N146 – H-můstek, čip #1

```
DRV8873S-Q1 #1
   OUT1 ──── N146 ──── OUT2
   IPROPI1 → R + RC → ADC (trigger uprostřed sepnuté fáze PWM)
   nFAULT  → TIM1 BKIN + EXTI
   nSLEEP/DISABLE ← bezpečnostní řetězec (watchdog TPS3431-Q1)
```

- proud N146 se měří **jen z IPROPI1** (bez shuntu a INA240),
- IPROPI měří jen horní FET – při pomalém doběhu teče proud v pauze PWM dolními FET a IPROPI ho neukazuje → ADC vzorkovat **uprostřed sepnuté fáze** (trigger z TIM1); při malém zvlnění proudu (L/R cívky ≫ perioda PWM) odpovídá vzorek střednímu proudu,
- při velmi malé střídě je sepnutá fáze kratší než doba ustálení IPROPI → proud neměřitelný; řešit minimální střídou / omezením rozsahu nebo odhadem z modelu cívky; při 100 % střídě vzorkovat periodicky z timeru,
- přesnost IPROPI (zesílení, offset, teplotní drift) ověřit v datasheetu, případně kalibrovat,

- provoz: OUT2 = LOW, OUT1 = PWM (pomalý doběh),
- porucha: oba výstupy Hi-Z → rychlé odbuzení přes diody → pružina vrátí nulovou dávku,
- spínání obou konců cívky – zkrat jednoho vodiče na kostru / +12 V cívku nesepne,
- HW nadproud: **interní OCP DRV8873S-Q1** (vypne výstupy sám) → **nFAULT čipu #1 na TIM1 BKIN** zastaví PWM bez SW; komparátor MCU se nepoužívá (COMP1 patří G80). Mez OCP a chování po poruše (latch / auto-retry) nastavit přes SPI. SW navíc hlídá proud z IPROPI1 (nadproud nad požadavkem, nesoulad s polohou G149).

### 6.4 Doprovodné součástky

| Účel | Součástka |
|---|---|
| ochrana proti přepólování | LM74700-Q1 + N-MOSFET |
| load dump | SM8S24A / SMCJ24A |
| TVS na výstupech | SMBJ24A |
| blokování driverů | 10–47 µF + 100 nF u každého čipu |
| měření proudu | IPROPI DRV8873S-Q1 → R + RC → ADC |
| watchdog | TPS3431-Q1 (okenní) |

---

## 7. Analogový převodník – ADS8678 (2×)

| Parametr | Hodnota |
|---|---|
| rozlišení | 14 bit (pinově kompatibilní 16bit **ADS8688A**) |
| kanály | 8 / čip |
| rychlost | 500 kSPS celkem |
| rozsahy | programovatelně ±10 / ±5 / ±2,5 V, 0–10 / 0–5 V, pro každý kanál zvlášť |
| vstupní impedance | ~1 MΩ, vstupy chráněné → bez OZ, přímo snímače 0–5 V |
| reference | interní 4,096 V |
| napájení | AVDD 5 V, DVDD 1,65–5 V (3,3 V = přímo k MCU) |

```
AINx ← snímač ─ RC (1 kΩ + 10 nF) ─ ESD/TVS u konektoru
SPI (≤17 MHz) + DMA, AUTO_RST sken kanálů, převod spouštěn z timeru synchronně s PWM
AGND/DGND oddělit od výkonové země polomůstků
```

Alternativy: AD7949 (14 bit, levný, potřebuje budiče), AD7689 (16 bit), ADS131M08 (simultánní ΣΔ).

Interní ADC STM32H747 (16 bit, ENOB ~12–13 bit, max 3,6 V): proudy IPROPI, napětí baterie.

---

## 8. Binární vstupy

| Skupina | Počet | Obvod | Do MCU | Použití |
|---|---|---|---|---|
| pomalé | **16** | TIC12400-Q1 (kap. 8.1) | SPI2 + INT | spínače, stavové signály (debounce ms) |
| rychlé | **6** | 2× TLV1814 (kap. 8.2) | GPIO / TIM capture | OC / push-pull snímače, frekvenční signály (bez debounce) |

### 8.1 Pomalé vstupy: TIC12400-Q1 (16 kanálů)

- obvod má 24 vstupů, vyvedeno **16**, SPI, `INT`,
- per kanál: spínání proti GND / proti VBAT, prahy, smáčecí proud 0–20 mA,
- odolnost vozidlových napětí, napájení z baterie, HW debounce,
- alternativa NXP MC33978 (22 vstupů).

```
Konektor ── 100 nF/50 V ── INx (TIC12400-Q1)
VBAT_PROT ── VS ; 3,3 V ── VDD ; SPI + INT → STM32
```

### 8.2 Rychlé vstupy: 2× TLV1814 (6 kanálů)

TIC12400 vstupy skenuje a filtruje (ms), pro hrany v řádu µs je proto 6 vstupů řešeno komparátory **TLV1814** (TI, 4 kanály, napájení 2,4–40 V, 5 µA / kanál, zpoždění ~420 ns, rail-to-rail vstupy, výstup push-pull). Napájení **V+ = +3,3 V** → výstup přímo na GPIO. Vstupy snesou až ~42 V nezávisle na V+ (ověřit v datasheetu i pro V+ = 0).

Zapojení jednoho kanálu (podle schématu `KiCAD/binaryIN.kicad_sch`, kanál 0: J16.1, D13, JP8, R213/R214, D14, R225, R236, C163, R241, U47A, R250):

```
              +5V ── D (blokuje zpětné napájení) ── 1k5 ── JP.A   (pull-up)
                                                            │
 J16.x ──┬──────────────────────────────────────────────── JP.C   (3pólový jumper)
         │                                                  │
     SMBJ33CA                                    GND ── 4k7 ── JP.B   (pull-down)
     (obousměrný)
         │
        GND

 J16.x ── 22k ──┬────────┬────────┬───────────── IN+ ┐
                │        │        │                   │
               47k      47p     150k ← OUT            ├─ TLV1814 (V+ = 3,3 V) ── OUT ── 100R ── BIN_INx → GPIO / TIM
                │        │                            │
               GND      GND       V_REF ──────── IN− ┘

 V_REF: +3,3 V ── 22k ──┬── 22k ── GND ; 100 nF k GND → 1,65 V přímo na IN− všech kanálů
```

**Prahy na svorce** (V_REF = 1,65 V, dělič 22k / 47k, kladná zpětná vazba 150k z výstupu 0 / 3,3 V):

| | Napětí na svorce |
|---|---|
| log. 1 (náběžná hrana) | **> ~2,66 V** |
| log. 0 (sestupná hrana) | **< ~2,18 V** |
| hystereze | ~0,48 V |

→ vhodné pro 5 V logiku, 12 V, 24 V a OC s pull-upem; 3,3 V logika jen s malou rezervou.

**Jumper JP (volba podle snímače):**

| Typ signálu | JP |
|---|---|
| otevřený kolektor / spínač proti GND | **A** – pull-up 1k5 přes diodu na +5 V (~3,3 mA) |
| spínač proti +12 V / +24 V | **B** – pull-down 4k7 |
| aktivní push-pull výstup | nezapojeno |

**Dynamika a ochrana:**

- τ ≈ 47 pF · ~13,6 kΩ ≈ **0,65 µs** + zpoždění komparátoru ~420 ns → mezní frekvence daleko nad potřebou (desítky kHz); prakticky omezuje kabel a pull-up (1k5 · ~300 pF ≈ 0,5 µs). Proti rušení chrání jen HW hystereze – **SW debounce nepoužívat**, hrany zachytávat TIM capture.
- SMBJ33CA omezuje na ~53 V → na IN+ ~36 V (pod max. 42 V). Při záporném napětí (obousměrný TVS, přepólování) teče do vstupní ESD diody proud omezený 22k (~1–2,4 mA) – ověřit dovolený vstupní proud TLV1814, případně doplnit Schottky (BAT54) z GND na IN+.
- 100R v sérii s výstupem omezuje proud při zkratu / ESD na straně GPIO.

**V_REF – pouze dělič, bez sledovače:** vstupy TLV1814 mají zanedbatelný proud, dělič 22k/22k + 100 nF stačí přímo. Komparátor zapojený jako sledovač (výstup na IN−) **kmitá** (nemá kompenzaci jako OZ) a na referenci by vytvářel obdélník ~1 MHz.

**Nevyužité kanály** (U48C, U48D): IN+ na GND, IN− na +3,3 V → výstup trvale L, nekmitá; výstup nezapojen (ve schématu zatím jen U48D, U48C je chybně sledovač V_REF – viz kap. 14).

**Svorkovnice:** J16 = signály 1–6, J17 = +12 V přes polyfuse F1 (napájení snímačů, 6×), J18 = GND (6×). Přiřazení ve schématu: J16.1 → BIN_IN0, J16.2 → BIN_IN1, J16.3 → BIN_IN2, **J16.4 → BIN_IN5, J16.5 → BIN_IN4, J16.6 → BIN_IN3** (ověřit, zda je přeházení záměrné).

---

## 9. Komunikace

| Rozhraní | Periferie | Obvod | Pozn. |
|---|---|---|---|
| **CAN 1** – J1939 k nadřazenému řízení | FDCAN1 | **ADM3055E** (izolovaný CAN FD + integrovaný DC/DC) | viz 9.4 |
| **CAN 2** – rezerva / servis | FDCAN2 | **ADM3055E** | viz 9.4 |
| **Ethernet** | ETH (RMII) | 3portový switch **KSZ8863RLL** (2× PHY + RMII k MCU) | viz 9.1 |
| **USB OTG** | OTG_HS (interní FS PHY) / OTG_FS | **ISOUSB211** (izolace), VBUS **TPS2553** | EQ piny dle 13.2, ESD TPD2E2U06 |
| **RS485** – Modbus RTU | USART + DE (HW řízení směru) | **ADM2587E** (izolovaný RS-485 + integrovaný DC/DC) | viz 9.5 |

### 9.1 Ethernet – KSZ8863RLL

Microchip KSZ8863 = 3portový 10/100 switch: porty 1 a 2 s integrovaným PHY (RJ45), port 3 = MAC rozhraní k MCU. Pro STM32 varianta **KSZ8863RLL** (RMII); MLL = MII.

```
STM32H747 ETH (RMII) ◄───► KSZ8863RLL port 3 (RMII, MAC-MAC)
   REF_CLK 50 MHz  ◄────── REFCLKO (KSZ generuje z krystalu 25 MHz)
   MDC/MDIO        ──────► SMI (stav PHY portů 1/2)
   SPI / I2C       ──────► konfigurace switche (dle strap pinů)
   GPIO            ──────► RST_N
                          port 1 ── magnetika ── RJ45 (+ ESD)
                          port 2 ── magnetika ── RJ45 (+ ESD)
```

- port 3 je **MAC–MAC bez PHY** → ETH MAC v STM32 nastavit pevně 100 Mbit / full duplex, nespouštět autonegotiaci přes MDIO na portu 3 (LwIP/HAL driver upravit),
- režim switche, zdroj REF_CLK a rozhraní managementu volit **strap piny** (ověřit v datasheetu),
- dva RJ45 umožňují řetězení (daisy-chain) více soustrojí bez externího switche,
- napájení 3,3 V + 1,8 V (interní LDO dle varianty), krystal 25 MHz, LED stavů portů,
- páry diferenčně 100 Ω, RMII stopy krátké, REF_CLK s sériovým odporem 22–33 Ω.

### 9.2 Displej (RPi kompatibilní 7", 800×480) a SDRAM

Cílem je displej kompatibilní s **Raspberry Pi 7" Touch Display (v1)** nebo ekvivalent (15pinový FFC DSI konektor). Originální displej obsahuje:

| Blok na displeji | Funkce | Ovládání |
|---|---|---|
| **TC358762** (Toshiba) | most DSI → DPI (RGB) | inicializace registrů přes DSI (generic write) |
| MCU **ATtiny88** | zapínání panelu, podsvícení | **I2C adresa 0x45** |
| **FT5406** | kapacitní dotyk (10 bodů) | **I2C adresa 0x38** |

Konektor (15 pinů, rozteč 1 mm, pinout RPi DSI – ověřit):

| Pin | Signál | Pin | Signál |
|---|---|---|---|
| 1 | GND | 9 | DSI_D0_P |
| 2 | DSI_D1_N | 10 | GND |
| 3 | DSI_D1_P | 11 | SCL |
| 4 | GND | 12 | SDA |
| 5 | DSI_CK_N | 13 | GND |
| 6 | DSI_CK_P | 14 | 3V3 |
| 7 | GND | 15 | 3V3 |
| 8 | DSI_D0_N | | |

**Napájení displeje 5 V (~0,5–1 A) je samostatné** (pinová lišta na desce displeje) – na DPS připravit konektor 5 V se spínačem (např. TPS2553) a filtrací.

**Omezení šířky pásma (riziko):**

- displej RPi v1 používá **1 lane**, pixel clock ~26 MHz,
- RGB888: 26 MHz × 24 bit ≈ **620 Mbit/s** → přesáhne max. ~500 Mbit/s na lane DSI STM32H747,
- řešení: **RGB565 (16 bit) ≈ 415 Mbit/s** (TC358762 nastavit na 16bit vstup), případně snížit obnovovací frekvenci / pixel clock,
- inicializační sekvenci TC358762 a ATtiny převzít z Linux driveru `panel-raspberrypi-touchscreen` (registry PPI/DSI/LCDC, zapnutí přes I2C 0x45).

**Pozor:** displeje třetích stran „kompatibilní s RPi“ (Waveshare a další) mohou mít jiný most, MCU i počet lanů – vybrat konkrétní typ a ověřit. Novější RPi Touch Display 2 má 720×1280 a jinou koncepci.

| Blok | Periferie | Doporučení |
|---|---|---|
| Displej | **DSIHOST** (1 lane, video mode) + **LTDC** + **DMA2D** | 800×480, RGB565 |
| Podsvícení + zapínání | I2C (ATtiny 0x45) | žádné PWM z MCU |
| Dotyk | I2C (FT5406 0x38), polling | stejná I2C sběrnice z FFC; INT na konektoru není |
| I2C displeje | I2Cx, 3,3 V | ESD ochrana, případně oddělovač (PCA9515) při delším kabelu |
| SDRAM | **FMC** SDRAM bank, 32bit | např. **IS42S32800J** (32 MB) / IS42S32400F (16 MB); framebuffery + grafika |
| Napájení DSI | VDD12DSI, VDDDSI | dle datasheetu, filtrace LC |

- framebuffer 800×480×RGB565 = **750 kB**, 2 buffery = 1,5 MB v SDRAM, MPU nastavit dle použití DMA2D (write-through / non-cacheable),
- 32bit SDRAM obsadí cca 55 pinů FMC – kontrolovat kolize s ETH, SPI a timery v **STM32CubeMX**,
- doporučené pouzdro **TFBGA240** (H747XI) nebo LQFP208 – ověřit počet volných pinů.

### 9.3 CAN J1939 – zprávy

| PGN / zpráva | Směr | Obsah |
|---|---|---|
| **TSC1** (0) | → ECU | požadované otáčky / moment |
| **EEC1** (61444) | ECU → | otáčky, skutečný moment |
| **EEC2** (61443) | ECU → | zatížení % |
| **ET1** (65262) | ECU → | teploty chladiva, paliva, oleje |
| **EFL/P1** (65263) | ECU → | tlak oleje, hladina chladiva |
| **IC1** (65270) | ECU → | plnicí tlak, teplota sání, EGT |
| **VEP1** (65271) | ECU → | napětí baterie |
| **DM1** (65226) | ECU → | aktivní poruchy (SPN/FMI) |
| PropA / PropB | ↔ | start/stop, režim, parametry |

J1939 stack běží na **M7**, požadavky (TSC1, start/stop) předává M4 přes sdílenou paměť.

Výpadek CAN **nebo M7**: M4 hlídá stáří požadavku (timeout) a dle HW vstupu „povolení chodu“ drží otáčky nebo provede řízené zastavení.

### 9.4 CAN 1 / CAN 2 – galvanicky oddělené (ADM3055E)

**ADM3055E** (Analog Devices): izolovaný CAN FD transceiver (ISO 11898-2:2016, do 12 Mbit/s) s **integrovaným izolovaným DC/DC (isoPower)** – nepotřebuje samostatný izolovaný zdroj. Izolace 5 kV_RMS, povrchová a vzdušná vzdálenost 8,3 mm (zesílená izolace), odolnost sběrnice ±40 V, souhlasné napětí ±25 V, EMC EN 55022 třída B (s rezervou 6 dB). Navíc **jeden izolovaný signálový kanál** (např. pro spínání zakončení) a režim standby. Pouzdro SOIC-20 široké. Levnější varianta **ADM3057E** (3 kV_RMS) je pinově shodná.

```
        STRANA MCU (GND)                    ║ izolace ║         STRANA SBĚRNICE (GND_CAN1)

 +5 V ──┬── VCC (napájení DC/DC, 5 V)        ║         ║  VISOOUT ──┬── VISOIN (5 V)
        └ 10 µF + 100 nF                     ║         ║            └ 10 µF + 100 nF
 +3,3 V ─── VIO (logika 1,8–5 V) + 100 nF    ║         ║
 FDCAN1_TX ──────────── TXD                  ║         ║  CANH ──┬── tlumivka ──┬── ESD2CAN24 ──┬── CANH ─┐
 FDCAN1_RX ◄─────────── RXD                  ║         ║  CANL ──┘  (51 µH, CM) ┘   (TVS)       ┴── CANL ─┤ konektor
 GND / GPIO ─────────── STBY (0 = provoz)    ║         ║                                                 │ (CAN_H, CAN_L,
 GPIO (pull-down) ──── AUXIN                 ║         ║  AUXOUT ── 2N7002 ── LED photoMOS ── zakončení │  CAN_GND,
 GND ────────────────── GND1                 ║         ║  GND2 ── GND_CAN1 ──────────────────────────────┤  stínění)
                                             ║         ║  zakončení (photoMOS z AUXOUT, viz níže):       │
                                             ║         ║   CANH ── 60 Ω ──┬── 60 Ω ── CANL               │
                                             ║         ║                 4,7 nF                          │
                                             ║         ║                  └── GND_CAN1                   │
                                             ║         ║  stínění ── 1 MΩ ∥ 4,7 nF / 2 kV ── kostra ECU ─┘
```

- **Napájení:** **VCC = 5 V** (DC/DC), **VIO = 3,3 V** (úrovně logiky MCU). Na izolované straně propojit **VISOOUT → VISOIN**. Blokovací kondenzátory a rozmístění podle datasheetu (isoPower vyžaduje krátké smyčky).
- **STBY:** na GND (trvale v provozu), nebo z GPIO pro úsporný režim.
- **Izolovaný signálový kanál AUXIN → AUXOUT – softwarové zapínání zakončení** (konfigurace přes displej). AUXOUT je logický výstup proti GND_ISO, po zapnutí v log. 0, ve standby drží stav. Zakončení **nespínat přímo MOSFETem** – CANH/CANL nejsou vztažené ke GND_ISO (souhlasné napětí ±25 V, porucha ±40 V), vnitřní dioda by vedla. Použít **photoMOS relé 2× spínací** (např. TLP4227G, AQW212 – obousměrné, ≥ 60 V):

  ```
   AUXIN ◄── GPIO MCU (pull-down 10 kΩ)    ║   VISO ── 820 Ω ── LED photoMOS ── D 2N7002 S ── GND_ISO
                                           ║                                     G ◄── 1 kΩ ── AUXOUT
   CANH ── 56 Ω ── [kontakt 1] ──┬── [kontakt 2] ── 56 Ω ── CANL
                                4,7 nF ── GND_ISO
  ```

  - LED (3–5 mA) spíná 2N7002 – výstupní proud AUXOUT není v datasheetu uveden,
  - 56 Ω + R_on kontaktu ≈ 60 Ω – dopočítat podle R_on zvoleného photoMOS,
  - výchozí stav = zakončení **vypnuto**; pokud má být zapnuto bez MCU, použít photoMOS „form B“ (rozpínací, např. TLP4206G),
  - odběr LED z VISO ověřit v rozpočtu isoPower.
- **Zakončení:** dělené 2× 60 Ω + 4,7 nF (lepší EMC), jen na konci sběrnice.
- **Ochrana:** společná tlumivka 51 µH (např. ACT45B-510-2P) + TVS **ESD2CAN24-Q1** u konektoru.
- **GND_CAN1** se s GND ECU nespojuje. Stínění kabelu na kostru přes 1 MΩ ∥ 4,7 nF (vybíjení statického náboje, HF svod).
- **Mezera pod izolační bariérou** na DPS: žádná měď pod obvodem mezi stranami (≥ 8,3 mm).
- **CAN 2** zapojit stejně (vlastní ADM3055E, vlastní GND_CAN2) – oddělení i mezi oběma sběrnicemi.
- **Názvy a čísla pinů ověřit v datasheetu ADM3055E** (STBY, SILENT, izolovaný kanál).
- Záložní varianta, pokud by ani ADM3055E nebyl dostupný: **ISO1042** (TI, izolovaný CAN FD bez napájení) + izolovaný DC/DC modul 5 V → 5 V 1 W (např. RECOM R1SX-0505, Murata NXE1S0505MC).

### 9.5 RS485 / Modbus RTU – galvanicky oddělené (ADM2587E)

**ADM2587E** (Analog Devices): izolovaný RS-485 transceiver s **integrovaným izolovaným DC/DC (isoPower)**, max. 500 kbit/s (omezené hrany → menší vyzařování, pro Modbus RTU do 115,2 kbit/s ideální). Napájení **3,3 V nebo 5 V z jednoho zdroje**, izolovaná strana pevně **3,3 V**, izolace 2,5 kV_RMS, **ESD ±15 kV** na sběrnici, fail-safe přijímač (rozpojená i zkratovaná sběrnice), až 256 uzlů. Pouzdro SOIC-20 široké. Má oddělený vysílač (Y, Z) a přijímač (A, B) – **half-duplex (2vodič) vznikne propojením A–Y a B–Z** na DPS. Rychlejší varianta ADM2582E (16 Mbit/s) je pinově shodná.

```
        STRANA MCU (GND)                    ║ izolace ║         STRANA SBĚRNICE (GND_485)

 +3,3 V ─┬── VCC                             ║         ║  VISOOUT ──┬── VISOIN (3,3 V)
         └ 10 µF + 100 nF (u VCC)            ║         ║            └ 10 µF + 100 nF
 USART_TX ───────────── TxD                  ║         ║  Y ──┐
 USART_RX ◄──────────── RxD (pull-up 10 kΩ)  ║         ║  A ──┴── 10 Ω ──┬──────────┬───────────┬── SM712 ─┬── A ─┐
 USART_DE ───────────── DE  ─┐               ║         ║                 │       120 Ω         │  (TVS)   │      │ konektor
                             └── RE̅ ── GND   ║         ║          R_bias 560 Ω  (propojka)    │          │      │ (A, B,
 GND ────────────────── GND1                 ║         ║          na VISO (prop.)  │          │          │      │  COMMON,
                                             ║         ║  Z ──┐                    │          │          │      │  stínění)
                                             ║         ║  B ──┴── 10 Ω ──┬─────────┴──────────┴──────────┴── B ─┤
                                             ║         ║          R_bias 560 Ω na GND_485 (propojka)          │
                                             ║         ║  GND2 ── GND_485 ─────────────────────────────────────┤ COMMON
                                             ║         ║  stínění ── 1 MΩ ∥ 4,7 nF / 2 kV ── kostra ECU ──────┘
```

- **Řízení směru:** STM32H747 USART má HW výstup **DE** (Driver Enable) – nastavuje se automaticky při vysílání, bez SW časování. **RE̅ na GND** → přijímač trvale zapnutý (MCU vidí i vlastní vysílání – kontrola kolizí); případně RE̅ spojit s DE.
- **Napájení:** jeden zdroj **+3,3 V** na VCC (úrovně TxD/RxD/DE odpovídají VCC → přímo k MCU). Izolovaná strana **3,3 V**, propojit **VISOOUT → VISOIN**. Výstupní diferenciální napětí při 3,3 V splňuje RS-485 (≥ 1,5 V na 54 Ω).
- **Rozpočet VISO:** zdroj dává celkem ~55 mA, externě jen **~15 mA** při plném zatížení sběrnice. **Bias 2× 560 Ω z 3,3 V** odebírá ~3 mA – v rezervě. Nic dalšího z VISOOUT nenapájet.
- **Blokování a layout podle datasheetu:** isoPower vyžaduje blokovací kondenzátory těsně u pinů VCC i VISOOUT/VISOIN; datasheet uvádí doporučení pro snížení vyzařování (prošívací kapacita přes bariéru v DPS / vnitřní vrstvy).
- **Modbus RTU podle specifikace (modbus.org):**
  - 2vodič + **COMMON** (společný vodič, vztažná zem) – vést na konektor jako GND_485,
  - **zakončení 120 Ω** jen na obou koncích sběrnice (propojka),
  - **polarizace sběrnice** (fail-safe bias) 450–650 Ω na A → VISO a B → GND_485, **jen v jednom místě** sběrnice (typicky master) – propojkou; transceiver má navíc vlastní fail-safe přijímače,
  - rychlost 9 600–115 200 Bd, formát 8E1 (výchozí) / 8N2.
- **Ochrana:** sériové odpory 10 Ω + TVS **SM712** (asymetrický, −7 / +12 V pro RS-485) u konektoru; transceiver sám ±15 kV ESD.
- **GND_485** se s GND ECU ani s GND_CAN nespojuje. Stínění na kostru přes 1 MΩ ∥ 4,7 nF.
- Mezera pod bariérou jako u CAN. **Názvy a čísla pinů ověřit v datasheetu.**

**Shrnutí izolovaných domén:**

| Doména | Napájení | Vztažná zem | Izolace |
|---|---|---|---|
| CAN 1 | ADM3055E (z +5 V) | GND_CAN1 | 5 kV_RMS |
| CAN 2 | ADM3055E (z +5 V) | GND_CAN2 | 5 kV_RMS |
| RS485 | ADM2587E (z +3,3 V) | GND_485 | 2,5 kV_RMS |
| USB | ISOUSB211 + vlastní izolovaný zdroj | GND_USB | dle 13.2 |

Odběr: ADM3055E i ADM2587E mají účinnost DC/DC jen ~45–50 % – počítat s ~100–150 mA z primárního napájení na každý port při plném provozu (ověřit v datasheetu).

---

## 10. Regulace a bezpečnost

- **Izochronní PID otáček** (G28 → požadovaná dávka → poloha G149 → proud N146), kaskáda: otáčky → poloha → proud.
- Dopředná vazba od zatížení (CAN) pro rychlé zatížení / odlehčení.
- Volitelný statizmus pro paralelní chod.
- Omezení dávky: plnicí tlak (kouřový limit), teplota, studený start.
- Předvstřik: N108 v uzavřené smyčce z G80 (fáze vůči G28).

Ochrany (vypnutí + DM1):

| Ochrana | Realizace |
|---|---|
| přetočení (~115 %) | **HW**: MAX9924 (G28) → f/V → komparátor → latch → bezpečnostní řetězec (kap. 3.5); SW záloha a kontrola výpadku G28 z G80 |
| nouzové zastavení | **HW**, rozpojuje N109 + enable N146, uzavírá klapku sání (N239) |
| watchdog | TPS3431-Q1 → bezpečnostní řetězec |
| nízký tlak oleje | SW (snímač + spínač) |
| vysoká teplota chladiva / oleje / EGT | SW |
| nesoulad G149 vs. požadavek vs. proud | SW → vypnutí enable + N109 |
| výchozí stav po resetu | všechny výstupy OFF (pull-down, timery až po kontrole) |

---

## 11. Napájení a zemnění

- hlavní relé ECU (svorka 15 + doběh), akční členy napájeny z něj,
- vstup: přepólování (LM74700-Q1), load dump TVS, bulk kondenzátor,
- výkonová zem (cívky) samostatně na blok motoru, signálová zem spojena v jednom bodě,
- IPROPI rezistory a RC filtry u ADC vztáhnout k signálové zemi, kabely PWM a snímačů (G28, G80, G149) odděleně a stíněné,
- RC / ferit na výstupech u konektoru (EMC).

---

## 12. STM32H747 – přiřazení periferií (návrh)

| Funkce | Periferie | Jádro | Pozn. |
|---|---|---|---|
| N146 PWM + break | **TIM1** CH1/CH1N + BKIN (nFAULT DRV8873S-Q1 #1) | M4 | 1–5 kHz, ADC trigger uprostřed sepnuté fáze |
| G149 – frekvenční metoda | **TIM8** / HRTIM | M4 | měření frekvence (capture), případně buzení |
| N108 | **TIM4** CH1 | M4 | ~45 Hz, vlastní timer (jiná perioda než N75/N18) |
| N75, N18 | **TIM3** CH1–CH2 | M4 | ~300 Hz, společná perioda; CH3–CH4 volné |
| ventilátor | TIM4 CH2 | M4 | frekvence shodná s N108 (~45 Hz) – případně přesunout na volný timer |
| rezerva (DRV8873S-Q1 #4) | **TIM12** CH1–CH2 | M4 | vlastní frekvence |
| další PWM | TIM3 CH3–CH4 / HRTIM | M4 | frekvenci volit shodnou s timerem |
| G28 otáčky | **TIM2** CH1 capture (32 bit) ← MAX9924 | M4 | |
| G80 zdvih jehly | **TIM2** CH2 capture (32 bit, společná časová základna s G28) ← **COMP1** (PB0 = COMP1_INP1), práh z **DAC1** CH1; stejný pin PB0 i **ADC12_INP9** (záznam v okně) | M4 | jediný použitelný komparátor (COMP2 koliduje s FMC); výstup COMP1 do TIM2 interně nebo přes pin – ověřit v RM; sdílení pinu COMP + ADC CubeMX neumí → ADC kanál nastavit ručně |
| HW ochrana proti přetočení (kap. 3.5) | GPIO vstupy (TRIP, STOPPED), GPIO výstupy (RESET_REQ, START_EN, BTS_IN_EN), **ADC** (napětí f/V) | M4 | MCU stav jen čte a žádá reset, vypnutí nezávisí na SW |
| proudy (IPROPI), U_bat, G80 (záznam v okně, PB0) | **ADC1 / ADC2** | M4 | |
| 2× ADS8678 | **SPI1** + 2× CS, DMA | M4 | |
| TIC12400-Q1 | **SPI2** + INT (EXTI) | M4 | |
| rychlé binární vstupy BIN_IN0–BIN_IN5 (kap. 8.2) | 6× **TIM input capture** (případně EXTI) | M4 | piny zatím nepřiděleny (globální labely BIN_IN0–5 nejsou v KiCadu připojené k MCU); v `motor_rj.ioc` jsou jako capture nastavené TIM16 CH1 (PB8) a TIM17 CH1 (PB9), TIM5 a TIM15 zatím jako output compare – rozhodnout přidělení |
| MAX31856 | **SPI3** | M4 | |
| 4× DRV8873S-Q1 | **SPI4** + 4× CS, nFAULT (EXTI) | M4 | konfigurace + diagnostika, ≤ 5 MHz |
| watchdog M4 | **IWDG2** + externí TPS3431-Q1 | M4 | bezpečnostní řetězec |
| CAN J1939 | **FDCAN1** | M7 | izolovaný |
| CAN rezerva | **FDCAN2** | M7 | |
| Ethernet | **ETH** RMII → KSZ8863RLL, SPI/I2C konfigurace switche | M7 | 100 Mbit FD pevně |
| I2C displeje (ATtiny, FT5406) | **I2Cx** | M7 | |
| USB | **OTG_HS** / OTG_FS | M7 | |
| RS485 | **USART** + DE | M7 | |
| displej | **DSIHOST + LTDC + DMA2D** | M7 | |
| SDRAM | **FMC** | M7 | |
| watchdog M7 | **IWDG1** | M7 | |

Rozdělení jader:

| Jádro | Úlohy | Paměť |
|---|---|---|
| **M7** (480 MHz) | displej (GUI), Ethernet, USB, RS485, CAN J1939, diagnostika DM1, logování, konfigurace, inicializace hodin | Flash bank 1, AXI SRAM, DTCM, SDRAM |
| **M4** (240 MHz) | proudová smyčka N146, poloha G149, regulátor otáček, předvstřik, PWM ventilů, analogy, binární vstupy, ochrany | Flash bank 2, SRAM1–3 (D2) |
| sdílení | procesní data, požadavky, poruchy | **SRAM4 (D3)** + **HSEM**, non-cacheable (MPU na M7) |

Zásady:

- **M4 musí řídit motor nezávisle na M7** – pád GUI / síťového stacku nesmí ovlivnit regulaci; M4 má vlastní IWDG2,
- M7 při startu nastaví hodiny a napájení, M4 čeká na HSEM a pak inicializuje své periferie; periferie přidělit jádrům přes RCC (C1/C2 enable),
- přerušení periferií M4 povolit jen v NVIC M4, nesdílet periferie mezi jádry,
- výměna dat: M4 zapisuje procesní data cyklicky (double-buffer + HSEM), M7 zapisuje požadavky s časovou značkou, M4 kontroluje timeout,
- M4 bez D-cache – kritické smyčky a data v SRAM1–3, ISR krátké; výpočetní výkon M4 s FPU (single precision) pro regulaci stačí.

---

## 13. Další poznatky z návrhu

### 13.1 Spínání VBUS pro USB OTG (~500 mA)

- nepoužívat analogový switch, ale **USB power switch**: TPS2553 (nastavitelný limit, `FAULT`), TPS2051, SY6280AAC,
- current limit ~700–1000 mA, na konektoru 1–10 µF + 100–120 µF,
- při možném zpětném napájení z hosta → spínač s reverse blocking (TPS2595 / TPS2521).

### 13.2 ISOUSB211 – piny EQ

- `EQ11/EQ10` = strana 1 (UD±), `EQ21/EQ20` = strana 2 (DD±),
- každý pin GND / V3P3Vx / nezapojeno → 9 úrovní RX equalizace + TX pre-emfáze,
- význam jen pro **USB HS 480 Mbit/s**, kompenzace ztrát tras (~0,15 dB/inch FR4),
- krátké trasy → všechny EQ na GND,
- vzorkuje se **jen při startu** – neřídit z GPIO; pro ladění 0Ω rezistory,
- zdroj: ISOUSB211 datasheet kap. 7.3.9, app. note SLLA579.

---

## 14. Otevřené body k ověření

- [ ] změřit odpory N146, N108, N75, N18, N109 na konkrétním čerpadle a ventilech,
- [ ] osciloskopem změřit frekvence a průběhy PWM originální ECU – hlavně N146 (nenalezeno ve veřejných zdrojích), ověřit N108 ~45 Hz, N75/N18 ~300 Hz,
- [ ] ověřit typ turba (VNT / wastegate) → frekvence N75,
- [ ] ověřit přítomnost a zapojení N239 (klapka sání) na konkrétním motoru,
- [ ] navrhnout obvod frekvenční metody G149 a ověřit rozsah frekvence v celém rozsahu polohy, teplotní závislost a odolnost proti rušení od vstřiků (zapojení cívek a průběhy originální ECU viz [Podobne_projekty_a_zdroje.md](./Podobne_projekty_a_zdroje.md), kap. 2.4),
- [ ] ověřit přesnost IPROPI (N146) a minimální měřitelnou střídu,
- [ ] G80 na originální ECU: změřit napětí na snímači (→ předproud, očekáváno ~30 mA), osciloskopem tvar a amplitudu impulzu (předzdvih + plný zdvih) při volnoběhu i 1500 ot/min, polaritu a stínění; podle toho zvolit R200 (proud), zisk zesilovače (R111) a případně osadit R_damp,
- [ ] ověřit, zda originální ECU používá G80 k rozlišení fáze (válec 3) a jak se odvozuje fáze bez G80,
- [ ] ověřit v datasheetu PB0 = COMP1_INP1 + ADC12_INP9 (sdílení) a vnitřní propojení COMP1 → TIM2 CH2 / DAC1_CH1 → COMP1_INM v RM0399,
- [ ] zvolit režim MAX9924 (adaptivní / externí práh) podle amplitudy G28 při startu,
- [ ] HW přetočení (kap. 3.5): podle počtu zubů G28 dopočítat R1 · C1 a C2 LM2917-N a dělič prahu, ověřit dobu odezvy f/V při odlehčení generátoru, průběh napětí 5V větve při studeném startu (napájení step-up +12 V → R_Z → V_Z), typ výstupu MAX9924 (pull-up),
- [ ] ověřit v datasheetu DRV8873S-Q1 mez OCP, dobu reakce a chování nFAULT (latch / retry) pro N146,
- [ ] ověřit typ a počet zubů snímače otáček G28 pro konkrétní motor,
- [ ] ověřit parametry DRV8873S-Q1 (SPI rámec/mode, IPROPI1/2, open-load, režim nezávislých polomůstků), ADS8678, TIC12400-Q1 v aktuálních datasheetech,
- [ ] **KiCad – rychlé vstupy (kap. 8.2):** odstranit sledovač V_REF z U48C (výstup U48.13 → IN− všech kanálů, kmitá), připojit dělič R237/R238 + C169 přímo na IN−; U48C zapojit jako nevyužitý stejně jako U48D (IN+ na GND, IN− na +3,3 V),
- [ ] TLV1814: ověřit dovolený vstupní proud při záporném napětí na vstupu (obousměrný SMBJ33CA) → případně Schottky z GND na IN+; ověřit vstupy do 42 V i při V+ = 0; existence varianty -Q1 a teplotní rozsah,
- [ ] přidělit BIN_IN0–BIN_IN5 kanály TIM capture (CubeMX `motor_rj.ioc` + KiCad list CPU) a ověřit pořadí J16 → BIN_IN (J16.4–6 → BIN_IN5–3),
- [ ] tepelný návrh DRV8873S-Q1 (PowerPAD, měď pod čipem) – hlavně #1 (N146), #3 (ventilátor) a #4 podle použití rezervy,
- [ ] rozhodnout o EGR (zaslepit / ponechat) a o MAF,
- [ ] dohodnout s nadřazeným řízením rozsah J1939 zpráv a chování při výpadku CAN,
- [ ] zvolit pouzdro STM32H747 dle počtu potřebných pinů (FMC 32bit + ETH + DSI + SPI + TIM) – ověřit v CubeMX,
- [ ] vybrat konkrétní RPi kompatibilní 7" displej, ověřit most (TC358762), počet lanů a pinout FFC,
- [ ] ověřit provoz DSI 1 lane v RGB565 (šířka pásma) a inicializaci TC358762 / ATtiny,
- [ ] KSZ8863RLL: strap piny (RMII, REF_CLK, management SPI/I2C/SMI), úprava ETH driveru na pevný link portu 3,
- [ ] velikost SDRAM,
- [ ] RS485 Modbus RTU: propojit A–Y a B–Z ADM2587E (half-duplex), rychlost a formát dohodnout s nadřazeným systémem; ověřit odběr ADM3055E / ADM2587E z 5 V / 3,3 V,
- [ ] definovat strukturu sdílených dat M7 ↔ M4 a timeouty.
