# Podobné projekty a veřejné zdroje – řízení čerpadla VP37

Rešerše (12/2026) veřejně dostupných projektů a informací, které se týkají vlastního řízení rotačního čerpadla Bosch **VP37** a řízení dieselových elektrocentrál. Souvisí s návrhem v [Rizeni_motoru_1.9TDI_VP37.md](./Rizeni_motoru_1.9TDI_VP37.md).

Údaje z fór jsou **amatérská měření** – brát jako orientační a ověřit na vlastním čerpadle / originální ECU.

---

## 1. Přehled

| # | Projekt / zdroj | Typ | Shoda s naším projektem | Přínos |
|---|---|---|---|---|
| 1 | **DMN-EDC** (syncro16) | open-source ECU, Arduino Mega | vysoká – VP37, uzavřená smyčka polohy QA | algoritmus regulace polohy regulátoru množství, struktura map |
| 2 | **DMN-EDC32** (syncro16) | port DMN-EDC na STM32F334 | vysoká – STM32 | struktura firmware na STM32 (rozpracované) |
| 3 | TDIClub: *Roll-your-own controller for Bosch VE pumps* | fórum, experimenty | vysoká – VP37 (AHU/ALH) bez ECU | PWM N146, chování snímače polohy, hystereze |
| 4 | TDIClub: *G149 Modulating Piston Displacement Sensor* | fórum, měření osciloskopem | vysoká | **skutečné průběhy G149 z originální ECU** |
| 5 | TDIClub: *TDI based generator* | fórum | střední – elektrocentrála s ALH | srovnání: komerční governor vs. originální ECU |
| 6 | **TDI-SIMULATOR** (bmateuszideas) | simulátor 1.9 TDI + VP37 v Pythonu | střední | testování regulace bez motoru (SIL/HIL) |
| 7 | **OVT-Suite** (bbear3d) | nástroj pro čtení/úpravu VW ECU | nízká–střední | vyčtení originálních map EDC15 |
| 8 | Studie *Electronic Governor for a Diesel Generator…* | odborný článek | střední – governor elektrocentrály | izochronní / synchronní / ostrovní režim |
| 9 | rusEFI | open-source ECU (STM32) | nízká | obecná architektura ECU; podpora VP37 nenalezena |

Projekt se stejným rozsahem (VP37 + elektrocentrála + J1939 + ochrany + HMI) nebyl nalezen.

---

## 2. Projekty podrobně

### 2.1 DMN-EDC (Arduino)

- Repozitář: <https://github.com/syncro16/dmn-edc>
- Web autora: <http://dmn.kuulalaakeri.org/dmn-edc/> (v době rešerše nedostupný)
- Článek: <https://www.cnx-software.com/2014/03/05/arduino-based-open-source-ecu-for-diesel-engines/>

**Popis:** ECU pro diesely s čerpadlem Bosch VE / VP37 (i řadová čerpadla), provozovaná v nákladním autě od roku 2012. Arduino Mega (AVR 16 MHz), konfigurace přes sériovou linku (textové rozhraní). Schéma HW nebylo zveřejněno.

**Funkce (dle článku):**
- editor map, paměť DTC,
- palivová mapa (otáčky × TPS),
- mapa plnicího tlaku (MAP × otáčky),
- omezovač točivého momentu / kouřový limit (MAP × otáčky),
- řízení VNT / wastegate (IQ × otáčky),
- mapa předvstřiku (IQ × otáčky),
- studený start a volnoběh (otáčky × teplota),
- plánováno: PID volnoběhu, EGT, korekce podle teploty vzduchu/paliva, podpora HDK aktuátoru.

**Regulace polohy regulátoru množství (`EDCmain/QuantityAdjuster.cpp`):**
- PID **přímo na střídu PWM** (bez vnitřní proudové smyčky), PWM z Timer3.
- **Rampa žádané hodnoty** – setpoint se k cíli blíží o konfigurovatelný krok za cyklus.
- **Asymetrické zesílení** – záporná odchylka (ubírání paliva) se násobí parametrem `QAPIDBias` → jiná dynamika pro přidávání a ubírání (vratná pružina).
- **Integrátor omezen** na rozsah min/max PWM (anti-windup), výstup omezen na `QAMinPWM`–`QAMaxPWM`.
- Zpětná vazba polohy čtená analogově (externí úprava signálu snímače) a **normalizovaná kalibrací min/max** na 0–1023.
- Při běhu motoru (volnoběh / zátěž) se poloha **čte synchronně s otáčkovým signálem** a průměruje, kvůli rušení od vstřiků. Poslední commit: *„Enhanced filtering on QA feedback signal based on engine load“*.
- Setpoint 0 → PWM 0 (vratná pružina = nulová dávka).

### 2.2 DMN-EDC32 (STM32)

- Repozitář: <https://github.com/syncro16/dmn-edc32>
- Port DMN-EDC na **STM32F334** (Nucleo / Discovery), GCC-ARM + OpenOCD, HAL ze STM32CubeMX.
- Obsahuje složky `docs`, `webapp` (webové rozhraní pro ladění), `utils`.
- Stav dle README: *„porting from AVR in progress“* – nedokončeno.
- Uživatelská nastavení v posledních 3 stránkách flash.

### 2.3 TDIClub – vlastní řízení čerpadla VE (2021)

- <https://forums.tdiclub.com/index.php?threads/roll-your-own-controller-for-bosch-ve-pumps.512678/>
- Autor (Rolt) staví řízení VP37 z motoru ALH pro motor přestavěný do jiného auta, nejdřív analogově, pak s Arduinem Nano.

**Zjištění:**
- **N146 (regulátor množství):** cívka má velký odběr, potřebuje výkonové tranzistory s chladičem.
- **PWM N146:** plynulý chod při **≥ 300 Hz** (testováno do 4,8 kHz). Pod **150 Hz** viditelné vibrace hřídele.
- **Výrazná hystereze** – poloha při přidávání ≠ poloha při ubírání, zvlášť po dosažení plné dávky.
- **Nemonotónní závislost poloha × střída** nad ~60 % dávky (pro 95 % dávky je potřeba menší střída než pro 70 %) → **uzavřená smyčka je nutná**.
- Jednoduchý PID (Arduino) dosáhl polohy s chybou **±4 % do 1 s a ±2 % do 3 s** (bez ladění).
- **Snímač polohy (G149):** chová se jako diferenciální transformátor s proměnnou reluktancí. Budí se celá cívka, měří se odbočka. Jedna polovina je výrazně citlivější → stačí měřit jen jednu stranu. Nejvyšší citlivost při buzení **4–5 kHz** (100 % dávky = 2× napětí oproti 0 %).
- **Ratiometrické měření** – výstup snímače / amplituda buzení (obojí RMS do ADC) výrazně potlačilo vliv kolísání napětí.
- Buzení: krystalový oscilátor → sinus → zesilovač → cívka snímače.

**Doporučení z diskuse (Fix_Until_Broke):**
- Nefiltrovat PWM kondenzátory na „DC“ – **mírný dither** (PWM o nižší frekvenci, aby se aktuátor nepatrně chvěl) **snižuje hysterezi**. Kondenzátory ji zhorší.
- Aktuátor je v podstatě **proudově řízený** – odpor cívky se mění s teplotou, napětí kolísá → originální ECU s velkou pravděpodobností má **vnitřní proudovou smyčku**.
- Alternativa: **dopředná tabulka s kompenzací hystereze** + PID pro doladění.
- Pokles dávky s rostoucími otáčkami v originálních mapách je dán omezením předvstřiku (emise NOx), kouřovým limitem a chováním „mechanického“ regulátoru – u elektrocentrály s pevnými otáčkami méně podstatné.

### 2.4 TDIClub – měření snímače G149 na originální ECU (2015)

- <https://forums.tdiclub.com/index.php?threads/g149-modulating-piston-displacement-sensor.446345/>
- Měření osciloskopem na voze s ECU (Digital Corpus) a multimetrem (Fix_Until_Broke).

| Pin | Funkce | Průběh (originální ECU) |
|---|---|---|
| 1 | buzení | sinus **10 kHz**, ~2,25 V š-š, stejnosměrný posun ~2,64 V, nezávislý na dávce |
| 2 | výstup (slabší strana) | 30–120 mV š-š, posun ~2,64 V, zarušený, fáze posunuta o ~90°, amplituda roste s klesající dávkou |
| 3 | výstup (silnější strana) | 1,29–3,6 V š-š, posun ~2,53 V, čistý, **invertovaný** vůči pinu 1, amplituda klesá s rostoucí dávkou |
| 4 | zem | |

Multimetrem (AC) při volnoběhu: piny 1–3 ≈ 0,42 V (0,52 V se zapnutými spotřebiči), piny 1–2 ≈ 0,2 V, piny 2–3 ≈ 0,17 V. Na všech pinech ~2,5 V DC.

> Originální ECU budí G149 kmitočtem **10 kHz** a vyhodnocuje amplitudu výstupu, ne 4–5 kHz (viz 2.3). Náš návrh používá místo amplitudové demodulace **frekvenční metodu** (princip LVDT). Tato měření proto slouží jen jako referenční údaje o snímači: vliv polohy na jednotlivé poloviny cívky a rušení na pinu 2.

### 2.5 TDIClub – elektrocentrála s motorem TDI (2021)

- <https://forums.tdiclub.com/index.php?threads/tdi-based-generator.513668/>
- Stavba elektrocentrály s ALH a generátorem 21 kW, řešení spojky (SAE příruba vs. kardan).
- Pracovník firmy vyrábějící řízení elektrocentrál: komerční řešení je **samostatný governor + vlastní akční člen na čerpadle + magnetický snímač otáček (6 vodičů)**. Alternativa: ponechat originální ECU ALH a otáčky nastavovat napětím na vstupu pedálu (odporový dělič).
- Potvrzuje, že u elektrocentrály lze odstranit emisní prvky a řídicí část je relativně jednoduchá.

### 2.6 TDI-SIMULATOR

- <https://github.com/bmateuszideas/TDI-SIMULATOR> (MIT, dokumentace polsky)
- 0D „digitální dvojče“ motoru 1.9 TDI s čerpadlem VP37 (profil vačkové desky DE110), mapa předvstřiku (SOI), mapa N146, mapa plnicího tlaku, vliv teploty paliva, hydraulické zpoždění vedení.
- Příklady přímo pro **1500 ot/min** a napětí N146 → použitelné pro **simulaci izochronní regulace** a generování testovacích dat (SIL), případně jako model pro HIL.
- Obsahuje i CSV s mapou počátku vstřiku pro 1.9 TDI.

### 2.7 OVT-Suite

- <https://github.com/bbear3d/ovtsuite>
- Čtení, editace, porovnání, logování a flashování starších jednotek koncernu VW (EDC15 aj.). V novějších verzích nastavení pro VP37 (experimentální).
- Využití: **vyčtení originálních map** (předvstřik, kouřový limit, startovací dávka, převodní charakteristiky snímačů) jako výchozí kalibrace.

### 2.8 Studie – elektronický governor elektrocentrály

- *Design of an Electronic Governor for a Diesel Generator with Synchronous, Isochronous and Islanded Modes* (ResearchGate, R. Lucas a kol.)
- Arduino Mega + servomotor s hřebenem na regulační tyči čerpadla.
- Otáčky **bez snímače otáček** – z frekvence výstupního napětí generátoru.
- Režimy izochronní, synchronní (paralelně se sítí) a ostrovní.
- Inspirace pro náš **statizmus / paralelní chod** a záložní měření otáček z frekvence generátoru (plausibilita G28).

### 2.9 rusEFI

- <https://github.com/rusefi/rusefi> – GPL ECU pro STM32 (firmware, HW v KiCADu, ladicí SW, simulátor, unit testy).
- Zaměřeno na zážehové motory, podpora VP37 nenalezena.
- Použitelné jako vzor architektury firmware, ladicího nástroje a testování.

---

## 3. Dopady na náš návrh

| Oblast | Náš návrh ([hlavní dokument](./Rizeni_motoru_1.9TDI_VP37.md)) | Poznatek z rešerše | Doporučení |
|---|---|---|---|
| Vyhodnocení G149 | **frekvenční metoda** (princip LVDT) | originální ECU: amplitudová metoda, buzení **10 kHz**, ~2,25 V š-š, posun ~2,6 V; pin 3 silný a čistý, pin 2 slabý a zarušený (posun fáze ~90°) | změřené průběhy použít jako referenci; vyhodnotit obě poloviny cívky a ověřit, která je pro frekvenční metodu vhodnější |
| Filtrace G149 | – | rušení od vstřiků; DMN-EDC vzorkuje synchronně s otáčkami a průměruje podle zátěže | filtr / vzorkování svázané s úhlem klikového hřídele |
| PWM N146 | 1–5 kHz, proudová smyčka, proud z **IPROPI DRV8873S-Q1** (bez INA240) | plynulé ≥ 300 Hz, vibrace < 150 Hz; dither snižuje hysterezi | proudová smyčka z IPROPI (vzorkovat uprostřed sepnuté fáze PWM) + volitelný dither; frekvenci ověřit na originální ECU |
| Regulace polohy N146 | proudová smyčka + poloha z G149 | hystereze, nemonotónní charakteristika nad ~60 %, vratná pružina | kaskáda: poloha → proud; asymetrické zesílení, rampa setpointu, anti-windup, dopředná tabulka |
| Měření otáček | jen originální G28 (MAX9924) + HW ochrana proti přetočení z G28 | governor elektrocentrály může měřit frekvenci generátoru | frekvence generátoru jako nezávislý zdroj otáček (kromě G80) |
| Kalibrace | – | OVT-Suite, mapy EDC15 | vyčíst originální mapy jako výchozí bod |
| Testování | – | TDI-SIMULATOR | SIL simulace izochronní regulace před zkouškami na motoru |

---

## 4. Zdroje

1. syncro16 – DMN-EDC: <https://github.com/syncro16/dmn-edc>
2. syncro16 – DMN-EDC32: <https://github.com/syncro16/dmn-edc32>
3. CNX Software – *Arduino based Open Source ECU for Diesel Engines* (2014): <https://www.cnx-software.com/2014/03/05/arduino-based-open-source-ecu-for-diesel-engines/>
4. TDIClub – *Roll-your-own controller for Bosch VE pumps?* (2021): <https://forums.tdiclub.com/index.php?threads/roll-your-own-controller-for-bosch-ve-pumps.512678/>
5. TDIClub – *G149 Modulating Piston Displacement Sensor* (2015): <https://forums.tdiclub.com/index.php?threads/g149-modulating-piston-displacement-sensor.446345/>
6. TDIClub – *TDI based generator* (2021): <https://forums.tdiclub.com/index.php?threads/tdi-based-generator.513668/>
7. bmateuszideas – TDI-SIMULATOR: <https://github.com/bmateuszideas/TDI-SIMULATOR>
8. bbear3d – OVT-Suite: <https://github.com/bbear3d/ovtsuite>
9. R. Lucas a kol. – *Design of an Electronic Governor for a Diesel Generator with Synchronous, Isochronous and Islanded Modes* (ResearchGate)
10. rusEFI: <https://github.com/rusefi/rusefi>
