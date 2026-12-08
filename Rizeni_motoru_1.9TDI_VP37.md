# Řídicí jednotka motoru 1.9 TDI (VP37) – elektrocentrála

Shrnutí návrhových poznatků. Hodnoty odporů, frekvencí a parametry součástek jsou **orientační** – před návrhem DPS ověřit v datasheetech a měřením na konkrétním čerpadle / originální ECU.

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
   displej SDRAM  PHY   ISOUSB211 RS485   ISO1042 2×ADS  TIC   polo-  VR obvody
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
| **G149** | poloha regulátoru množství (v čerpadle) | polodiferenciální snímač se zkratovým kroužkem (HDK), 2 cívky | AC buzení (jednotky–desítky kHz), synchronní demodulace poměru cívek → ADC |
| **G80** | snímač zdvihu jehly (vstřikovač 3. válce) | indukční | DC předproud + komparátor / VR obvod → capture; slouží pro regulaci předvstřiku (N108) |
| **G28** | otáčky motoru | indukční (VR) | VR obvod s adaptivním prahem (MAX9926 / LM1815) → capture |
| 2. snímač otáček | nezávislý | indukční / Hall | **HW ochrana proti přetočení** + plausibilita G28 |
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

**Potřeba:** ~8 → **16–24 kanálů (TIC12400-Q1)**.

---

## 4. Akční členy a výstupy

| Akční člen | Popis | Odpor (orient.) | Řízení | Driver |
|---|---|---|---|---|
| **N146** | regulátor množství paliva (otočný magnet, vratná pružina = nulová dávka) | ~0,5–2,5 Ω | proudová smyčka, PWM 1–5 kHz, poloha z G149 | **H-můstek DRV8873S-Q1** + shunt + INA240 |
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
| – | buzení G149 | signálový výstup (bez driveru) | jednotky–desítky kHz | TIM8 / HRTIM |

**Výsledek:** 3 povinné + 2 volitelné silové PWM + 2 rezervní → **4× DRV8873S-Q1** (1× H-můstek + 6 polomůstků, resp. #4 i jako 2. H-můstek). Jednotný driver = jeden typ součástky, jedna knihovna SPI, záměnnost kanálů, 10 A peak na každém výstupu.

---

## 5. Souhrnná tabulka potřeby signálů

| Typ | Potřeba | Doporučená kapacita | Realizace |
|---|---|---|---|
| Analogové | 10–11 | **16** | 2× ADS8678 (SPI) |
| G149 (speciální) | 1 | 1 | AC buzení + demodulace + interní ADC |
| EGT | 1 | 1–2 | MAX31856 (SPI) |
| Frekvenční (VR / speciální) | 3 | **4** | MAX9926 + TIM capture |
| Binární | ~8 | **16–24** | TIC12400-Q1 (SPI) |
| PWM výstupy | 3 povinné + 2 volitelné | **7 (1 H + 6 polomůstků)** | **4× DRV8873S-Q1** (SPI): #1 N146, #2 N108 + N75, #3 N18 + ventilátor, #4 rezerva |
| ON/OFF výstupy | 7–9 | **8–10** | smart low-side FET / relé (vč. N239) |
| Proudy (INA240, IPROPI) | 5 | 7–9 | interní ADC STM32H747 (INA240 N146 + IPROPI1/2 čipů #2, #3, #4, volitelně #1) |
| CAN | J1939 + rezerva | 2× izolovaný CAN | FDCAN1/2 + ISO1042 |
| Ethernet | 2 porty (switch) | 10/100 Mbit | RMII + **KSZ8863RLL** |
| USB | 1 port (OTG) | HS/FS, izolovaný | ISOUSB211 + TPS2553 |
| RS485 | 1 port | izolovaný | USART + ISO1410 |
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
   nFAULT  → GPIO/EXTI, open-drain, společný pull-up (wired-OR) nebo samostatně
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
   shunt 10 mΩ (Kelvin) → INA240A1-Q1 → ADC (trigger uprostřed PWM)
   nSLEEP/DISABLE ← bezpečnostní řetězec (watchdog TPS3431-Q1)
```

- shunt + INA240 zůstává: IPROPI měří jen horní FET, při pomalém doběhu (recirkulace dolními FET) neukazuje celý průběh proudu; IPROPI slouží jako plausibilita,

- provoz: OUT2 = LOW, OUT1 = PWM (pomalý doběh),
- porucha: oba výstupy Hi-Z → rychlé odbuzení přes diody → pružina vrátí nulovou dávku,
- spínání obou konců cívky – zkrat jednoho vodiče na kostru / +12 V cívku nesepne,
- HW nadproud: komparátor (COMP1/2 STM32H747) → break vstup TIM1.

### 6.4 Doprovodné součástky

| Účel | Součástka |
|---|---|
| ochrana proti přepólování | LM74700-Q1 + N-MOSFET |
| load dump | SM8S24A / SMCJ24A |
| TVS na výstupech | SMBJ24A |
| blokování driverů | 10–47 µF + 100 nF u každého čipu |
| měření proudu | INA240A1-Q1, shunt 10 mΩ / 1 W |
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

Interní ADC STM32H747 (16 bit, ENOB ~12–13 bit, max 3,6 V): proudy INA240, IPROPI, demodulace G149, napětí baterie.

---

## 8. Binární vstupy (univerzální, pomalé)

### 8.1 Doporučeno: TIC12400-Q1

- 24 vstupů, SPI, `INT`,
- per kanál: spínání proti GND / proti VBAT, prahy, smáčecí proud 0–20 mA,
- odolnost vozidlových napětí, napájení z baterie, HW debounce,
- alternativa NXP MC33978 (22 vstupů).

```
Konektor ── 100 nF/50 V ── INx (TIC12400-Q1)
VBAT_PROT ── VS ; 3,3 V ── VDD ; SPI + INT → STM32
```

### 8.2 Diskrétní univerzální kanál (alternativa)

```
                         +5V
                          │
                        BAT54
                          │
                         4k7  (pull-up)
                          │
                        PMOS ← EN_PU
                          │
KONEKTOR ──┬── 1k ───────┬┴──────────── 22k ──┬──────────┬── 74LVC1G17 ── GPIO
           │             │                    │          │
       SMBJ36A          NMOS ← EN_PD          47k       BAT54S (clamp)
           │             │                    │          │
          GND           2k2 (pull-down)      GND        10 nF
                         │                               │
                        GND                             GND
```

- práh: log. 1 nad ~2,4–2,9 V, log. 0 pod ~1,3–1,8 V → 5 V logika, 12 V, 24 V, OC,
- EN_PU / EN_PD řízeny přes TCA9539-Q1 nebo 74HC595,

| Typ signálu | EN_PU | EN_PD |
|---|---|---|
| spínač proti GND / otevřený kolektor | ON | OFF |
| spínač proti +12 V | OFF | ON |
| aktivní push-pull | OFF | OFF |
| detekce přerušení | střídat | střídat |

- RC 0,2–1 ms + SW debounce 10–20 ms.

---

## 9. Komunikace

| Rozhraní | Periferie | Obvod | Pozn. |
|---|---|---|---|
| **CAN 1** – J1939 k nadřazenému řízení | FDCAN1 | **ISO1042** + izol. DC/DC | zakončení 2× 60 Ω + 4,7 nF, tlumivka, ESD2CAN24-Q1 |
| **CAN 2** – rezerva / servis | FDCAN2 | ISO1042 | volitelně neizolovaný TCAN1042-Q1 |
| **Ethernet** | ETH (RMII) | 3portový switch **KSZ8863RLL** (2× PHY + RMII k MCU) | viz 9.1 |
| **USB OTG** | OTG_HS (interní FS PHY) / OTG_FS | **ISOUSB211** (izolace), VBUS **TPS2553** | EQ piny dle 13.2, ESD TPD2E2U06 |
| **RS485** | USART + DE (HW řízení směru) | **ISO1410** (izolovaný) nebo THVD1450 | zakončení 120 Ω (spínatelné), fail-safe bias, TVS SM712 |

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
| přetočení (~115 %) | **HW**, nezávislý snímač → bezpečnostní řetězec |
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
- shunty Kelvinově, kabely PWM a snímačů (G28, G80, G149) odděleně a stíněné,
- RC / ferit na výstupech u konektoru (EMC).

---

## 12. STM32H747 – přiřazení periferií (návrh)

| Funkce | Periferie | Jádro | Pozn. |
|---|---|---|---|
| N146 PWM + break | **TIM1** CH1/CH1N + BKIN (COMP1 ze shuntu) | M4 | 1–5 kHz, ADC trigger z TRGO |
| buzení G149 + synchronní vzorkování | **TIM8** / HRTIM | M4 | ADC injected trigger |
| N108 | **TIM4** CH1 | M4 | ~45 Hz, vlastní timer (jiná perioda než N75/N18) |
| N75, N18 | **TIM3** CH1–CH2 | M4 | ~300 Hz, společná perioda; CH3–CH4 volné |
| ventilátor | TIM4 CH2 | M4 | frekvence shodná s N108 (~45 Hz) – případně přesunout na volný timer |
| rezerva (DRV8873S-Q1 #4) | **TIM12** CH1–CH2 | M4 | vlastní frekvence |
| další PWM | TIM3 CH3–CH4 / HRTIM | M4 | frekvenci volit shodnou s timerem |
| G28 otáčky | **TIM2** CH1 capture (32 bit) | M4 | |
| G80 zdvih jehly | **TIM5** CH1 capture (32 bit) | M4 | |
| 2. snímač otáček | TIM5 CH2 / TIM15 | M4 | |
| proudy (INA240, IPROPI), U_bat, G149 | **ADC1 / ADC2** | M4 | |
| 2× ADS8678 | **SPI1** + 2× CS, DMA | M4 | |
| TIC12400-Q1 | **SPI2** + INT (EXTI) | M4 | |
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
- [ ] ověřit buzení a výstup G149 (frekvence, amplituda, zapojení cívek),
- [ ] ověřit typ a počet zubů snímače otáček G28 pro konkrétní motor,
- [ ] ověřit parametry DRV8873S-Q1 (SPI rámec/mode, IPROPI1/2, open-load, režim nezávislých polomůstků), ADS8678, TIC12400-Q1 v aktuálních datasheetech,
- [ ] tepelný návrh DRV8873S-Q1 (PowerPAD, měď pod čipem) – hlavně #1 (N146), #3 (ventilátor) a #4 podle použití rezervy,
- [ ] rozhodnout o EGR (zaslepit / ponechat) a o MAF,
- [ ] dohodnout s nadřazeným řízením rozsah J1939 zpráv a chování při výpadku CAN,
- [ ] zvolit pouzdro STM32H747 dle počtu potřebných pinů (FMC 32bit + ETH + DSI + SPI + TIM) – ověřit v CubeMX,
- [ ] vybrat konkrétní RPi kompatibilní 7" displej, ověřit most (TC358762), počet lanů a pinout FFC,
- [ ] ověřit provoz DSI 1 lane v RGB565 (šířka pásma) a inicializaci TC358762 / ATtiny,
- [ ] KSZ8863RLL: strap piny (RMII, REF_CLK, management SPI/I2C/SMI), úprava ETH driveru na pevný link portu 3,
- [ ] velikost SDRAM,
- [ ] protokol RS485 (Modbus RTU?) a zda izolovat,
- [ ] definovat strukturu sdílených dat M7 ↔ M4 a timeouty.
