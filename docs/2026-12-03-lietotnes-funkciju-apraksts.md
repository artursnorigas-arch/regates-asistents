# Regates asistents — funkciju, datu un aprēķinu apraksts

Versija `2026-12-03.5` (stāvoklis 2026-12-03). Laiva: Gabriel LAT-3, ORC Club 2026, sert. 040/26.

## 1. Kas tas ir un kā darbojas

**Regates asistents** ir lietotne telefonam vai planšetei. Tā palīdz startā, distancē, trimā un analīzē pēc brauciena. Visa lietotne ir viens fails `index.html` bez ārējām bibliotēkām, un tā strādā bez interneta. Dati glabājas tikai ierīcē.

**Kā lietotni var atvērt:**

| Veids | Adrese | Atjaunināšana |
|---|---|---|
| Pārlūks / sākuma ekrāna ikona | https://artursnorigas-arch.github.io/regates-asistents/ | Pati: zilā josla "Jauna versija" → Atjaunināt |
| Uz laivas caur ESP32 vārteju | `http://10.10.10.1` (ESP32 Wi-Fi tīkls) | Ar jaunu ESP32 ierakstu (lietotne ir iebūvēta platē) |
| iOS / Android lietotne (Capacitor) | — | iOS pārbūvējot caur Mac; Android ar jaunu APK no GitHub Release |

**Sistēmas uzbūve uz laivas:**
```
B&G sensori (NMEA 2000) ──► ESP32 vārteja (N2K → Signal K, Wi-Fi 10.10.10.1) ──► telefons (lietotne)
                                                               ▲
                                    telefona GPS un kustības sensori (ja telefons nostiprināts)
```

**Funkciju grupas.** Visas ir ieslēgtas; nevajadzīgās var izslēgt sadaļā Iestatījumi → Funkcijas. Free/Pro dalījuma nav.
- **Pamats** (vienmēr ieslēgts): starts, līnija, kurss, ātrums, vēja maiņa, laiks distancē, ieraksts un eksports.
- **ORC polāras:** mērķa ātrums, mērķa leņķis, sniegums.
- **Distance:** zīmes, vārti, finišs, laylines, automātiska zīmju apņemšana, laiks līdz finišam.
- **Jahtas instrumenti (Signal K):** vējš, BSP, kompass, dziļums.
- **AIS:** konkurentu sekošana.

---

## 2. Lietotnes funkcijas

### 2.1 Galvenās cilnes
| Cilne | Saturs |
|---|---|
| **Ekrāns** | Instrumentu panelis ar 7 skatiem (2.2) |
| **Distance** | Posma aprēķins, distances karte, zīmju redaktors, distances veidnes |
| **AIS** | Līdz 3 izvēlētiem konkurentiem: starpība laikā un ceļā, tendence; redzamo AIS mērķu saraksts |
| **Braucieni** | Ieraksts, saglabātie braucieni ar karti, brauciena atskaite, eksports, trima žurnāls |
| **Iestatījumi** | Funkcijas, starta procedūra, polāras, vējš un straume, Signal K, telefona sensori, ierigošanas tabula, ekrāns, simulācija |

### 2.2 Instrumentu skati (Ekrāns)
Skatus pārslēdz ar pogām vai vilkšanu pa kreisi/pa labi, šādā secībā: Starts → Stūre → Vējš → Ātrums → Trims → Zīme → Savs.

**Starts — līdz starta brīdim grafisks skats Vakaros Atlas 2 stilā**
- **7 LED josla** rāda rezervi (TTB):
  - zils posms = 5 s rezerves;
  - dzeltens = mazāk par 5 s;
  - oranžs = kavējies;
  - sarkans mirgo = pāri līnijai pirms starta (OCS).
  - Ja līnija nav uzņemta, pēdējā minūtē josla rāda taimeri (10 s posms).
- **Info josla:** procedūras stāvoklis, pulkstenis, GPS zīme (sarkana, ja GPS nav).
- **Taimeris:** liels; pēdējās sekundēs sarkans. Ja esi pāri līnijai pirms starta, fons kļūst sarkans un parādās uzraksts "PĀRI LĪNIJAI!".
- **Līnijas panelis (LCD stilā):**
  - līnija ar PIN (pa kreisi) un RC karodziņu (pa labi), kursa puse augšā;
  - punktētas attāluma līnijas (10–1000 m, mērogs mainās automātiski);
  - sava laiva pildīta, AIS konkurenti kontūrās;
  - izdevīgais gals "▲ 14 m";
  - pēdējās 3 min arī prognoze "Pie starta 12 m aiz / 8 m PĀRI" ar apli prognozētajā vietā.
- **Apakšā:** BSP (vai SOG), HDG, DTL (m no priekšgala) un TTB (vai TTL; "TTB ≈", ja aprēķināts no polāras).
- **Pogas:** PIN, SĀKT/SINHR., RC.
- **Pēc starta** (5 s pēc šāviena) skats pārslēdzas uz COG, SOG un vēja maiņas joslu.
- Grafisko skatu var izslēgt; tad ir skaitļu skats: taimeris, līdz līnijai, josla "Favorizētais gals" vai "Starta temps".

**Stūre — B&G SailSteer stilā**
- **Kompasa aplis:** kurss rāmī, COG trīsstūris.
- **Sektori pie priekšgala:** sarkanais un zaļais sektors ±mērķa TWA.
- **Vējš:** patiesais vējš (zils), šķietamais vējš ("A").
- **Zīme un laylines:** zīme ar peilējumu, laylines abām halzēm.
- **Straume:** violeta bulta laivas korpusā, ar kn un avotu (mērīta/ievadīta).
- **Galvene:**
  - attālums līdz zīmei;
  - laiks līdz layline abām halzēm (Lb/Kr);
  - TWD ar maiņu 5° soļos un TWS.
- **Stūrēšanas norāde:** "◀ 5°" vai "✓ KURSĀ".
- **Stūros:** dziļums (ar sekla ūdens trauksmi) un AWA·AWS.
- **Apakšā:** BSP/SOG, TWA ar mērķi un režīmu (augšvējš/aizvējš/šķērsvējš), polāras ātrums un sniegums %.

**Vējš**
- **Grafiks:** TWD 10/20/30/60 min (laiks uz leju, augšā "tagad").
  - Zaļš laukums: vējš pa labi no tendences, labā halze pacelta.
  - Sarkans laukums: vējš pa kreisi, kreisā halze pacelta.
  - Dzeltena raustīta līnija: tendence, ap to svārstību josla.
  - Labajā malā TWS līkne.
- **Galvenē ieteikums:** "Labā halze pacelta +6°", "maiņa atpakaļ pēc ~1,5 min", "Vējš griežas pa labi → izdevīga labā puse".
- **Apakšā:** TWD un vidējais, tendence (±svārstība ar periodu, pastāvīgā maiņa °/10 min vai "stabils"), TWS ar tendenci.

**Ātrums**
- Sniegums pret ORC %, BSP, josla "TWA pret mērķi" (augstāk/zemāk).
- Ja ORC izslēgts: SOG, laiks distancē, vēja maiņa.

**Trims**
- **Sniegums pret polāru %** liels.
- **BSP ar tendences bultu** (↑ paātrinās, ↓ palēninās).
- **Mērķis:** polāras ātrums, TWA un mērķa TWA.
- **Sasvēruma loks** 0–35° ar mērķa joslu ±2° no ierigošanas tabulas un tekstu "mērķī / +3° par daudz / −2° par maz".
- **Stabilitātes josla:** cik vienmērīgs sasvērums bija 30 s.
- **Apakšā:** pašreizējās vēja joslas iestatījumi un poga "✎ Pierakstīt trimu".

**Zīme** (tikai, ja distance iestatīta)
- Ja jāiet ar halzēm: laiks līdz layline un ceļš līdz zīmei.
- Ja var braukt taisni: laiks līdz zīmei un ceļš līdz finišam.
- Josla "Sniegums".

**Savs**
- Divi lieli rādītāji un viena josla pēc izvēles.
- Rādītāji: sasvērums, garensvēre, kompass, taimeris, līdz līnijai, pie starta, rezerve, dziļums, SOG, COG, VMC, līdz layline, laiks līdz zīmei/finišam, ceļš līdz zīmei/finišam, taisni līdz zīmei, peilējums, sniegums, BSP, ORC ātrums, VMG sniegums, TWA, laiks distancē, mērķa BSP, vēja tendence, pacelta halze, vēja maiņa.
- Joslas: starta temps, līdz līnijai, vēja maiņa, sniegums, TWA pret mērķi.

### 2.3 Kopējie elementi
- **Statusa josla:** GPS avots, BSP, TWS, TWA (Lb zaļš / Kr sarkans), TWD ar maiņu ±5/±10/±15° pret 5 min vidējo.
- **Darbību logs** (pieskāriens panelim):
  - ↺ Jauns starts;
  - ■ STOP un saglabāt (abi ar apstiprinājumu);
  - zīmju uzņemšana šeit: 📍 mērķa zīme, ＋ jauna zīme, 🏁 finiša līnijas gali 1 un 2;
  - pilnekrāns, dienas/nakts režīms.
  - Logs aizveras pēc 10 s.
- **Pilnekrāna sacensību režīms**, dienas režīms (melns uz balta), ekrāns nenodziest (Wake Lock).
- **Skaņas un vibrācija:**
  - starta signāli;
  - pīkstieni 60 s, 30 s un 10…1 s pirms starta;
  - halzes un zīmes apņemšanas signāli;
  - finišs;
  - sekla ūdens trauksme.
- **Brīdinājumi:** GPS nav, sekls ūdens.
- **Simulācija:** GPS, vējš ar svārstībām, laiva, starta līnija, 4 AIS konkurenti; testēšanai mājās.

### 2.4 Starta procedūra
- **Procedūra:** 5-4-1-0 (RRS 26) vai 3-2-1-0; vairākas klases pēc kārtas; sagatavošanās karogs P/I/Z/U/melnais (ar noteikumu atgādinājumu).
- **Taimera vadība:**
  - SĀKT — signāls tagad;
  - SINHR. — uz leju līdz nākamajai pilnajai minūtei;
  - SINHR. poga, turēta 1,5 s procedūras laikā, aptur procedūru (tāpat kā "↺ Jauns starts").
- **Starta līnija:** PIN un RC uzņem ar pogām vai ievada ar koordinātām. Priekšgala nobīde ir iestatāma.
- **Šāviena brīdī:** ieraksts sākas automātiski, distances posms tiek atiestatīts, ierakstā saglabā notikumu "šāviens" (DTL un SOG).

### 2.5 Distance
- **Zīmes:** zīme (apņemt pa kreiso/labo bortu), vārti, finiša līnija.
- **Kā iestatīt pozīciju:** peilējums un attālums no RC, savas vai citas zīmes; koordinātas; "Šeit (GPS)"; arī braucot no darbību loga.
- **Veidnes:** vējš–aizvējš (1 · vārti 4), trapece, trijstūris, brīva; augšvēja posma garums, apļi, finišs.
- **Apņemšana:** zīme tiek atzīta par apņemtu automātiski, kad laiva iebrauc zonā (noklusējums 40 m) un tad attālinās vai peilējums pagriežas > 100°. Finišs tiek fiksēts, šķērsojot finiša līniju; ieraksts beidzas pēc 15 s.
- **Rāda:** posma tipu, ieteikumu tekstā, layline laikus, VMC, laiku un ceļu līdz zīmei un finišam, distances karti.

### 2.6 AIS konkurenti
- AIS mērķi nāk no Signal K (B&G AIS caur ESP32).
- Līdz 3 izvēlētiem konkurentiem rāda:
  - starpību laikā un ceļā līdz finišam;
  - par cik zīmēm konkurents apsteidz vai atpaliek;
  - tendenci s/min pēdējās 3 min;
  - viņa un tavu SOG, COG un halzi.
- Konkurenti redzami arī starta panelī.

### 2.7 Braucieni un analīze
- **Ieraksts** ik 1 s; sākas:
  - ar starta signālu;
  - ar pogu;
  - automātiski, kad ātrums ilgāk par 30 s pārsniedz 2 kn. Tad tas beidzas pēc 5 min stāvēšanas zem 0,8 kn.
- **Notikumi ierakstā:** starts, šāviens, halze, zīme, zīme uzņemta, finišs, trims, telefona nostiprināšana, stop.
- **Brauciena karte:** trase, krāsota pēc ātruma, ar halžu punktiem.
- **Kopsavilkums:** ilgums, nobrauktais ceļš (NM), vidējais un maksimālais SOG, halzes, punktu skaits.
- **Brauciena atskaite:**
  - starts: attālums no līnijas un ātrums pie šāviena;
  - pirmās minūtes vidējais SOG;
  - brauciena laiks, posmu laiki;
  - labā/kreisā halze %, halžu skaits;
  - sniegums (kopā, augšvējā, aizvējā);
  - vidējais un maksimālais BSP;
  - TWS diapazons, TWD un tā svārstības.
- **Mērķi pa vēja joslām:** ORC mērķu tabula katram TWS (kreisēšanas un pa vējam TWA, BSP, VMG); salīdzinājums ar braucieniem katrā joslā — faktiskais TWA pret mērķi (par asu / par dziļu / par platu), VMG % pret polāru un savs labākā VMG leņķis (parabola, ja braukts vismaz 8° plašumā).
- **Mērķa sasvērums no datiem:** augšvējā katrai ierigošanas tabulas vēja joslai — braukts sasvērums (mediāna, p10–p90), sasvērums ar labāko VMG pret polāru un VMG % pa 2° sasvēruma joslām; „Pieņemt” ieraksta labāko kā mērķi ierigošanas tabulā.
- **Buru izvēle no datiem:** katrai TWS × TWA šūnai sniegums pret polāru (mediāna) katrai atzīmētajai burai; ja viena ir vismaz par 2 % labāka un tabulā ir cita, šūna atzīmēta ar „!”, un ieteikumus var pieņemt ar pogu.
- **Zaudējumu bilance:** cik sekunžu zaudēts pret polāras ideālo laiku un kur:
  - komandas zudumi: starts, halzes un pagriezieni, zīmju apņemšana, ātrums pret polāru, leņķis (par asu / par dziļu), nepareizā halze (kritumos);
  - ārējie: vējš (spiediens, maiņas), dreifs un straume;
  - pa posmiem ar galveno zuduma iemeslu;
  - katrs manevrs: pagrieziena leņķis, zudums sekundēs un metros, SOG pirms un minimālais; vidējais → poga, kas to iestata kā halzes zudumu.
- **Eksports:** CSV, JSON, GPX (lietotnē arī kopīgošana).
- **Trima žurnāls:**
  - pieraksti ar iestatījumiem, piezīmi un 60 s vidējiem rādījumiem;
  - sakārtoti pa vēja joslām, ★ labākais sniegums joslā;
  - "→ Tabulā" pārnes iestatījumus uz ierigošanas tabulu.

### 2.8 Iestatījumi
- **Buras un buru izvēles tabula:** buras pēc ORC sertifikāta (foks J 46,79 m², simetrisks spinakers S 126,16 m²), var pievienot citas; tabula TWS × TWA ar ieteicamo buru (pieskāriens maina). Skatā Trims poga ⛵ atzīmē, kura bura augšā (saglabājas ierakstā), un rinda rāda ieteicamo buru; ja tā atšķiras ilgāk par 15 s — „Ieteicams …” un dzeltena poga. Lauks „Bura (ieteicamā)” pieejams skatam Savs.
- **Polāras:** ORC (Gabriel, ievadāmas); mērķa TWA/VMG augšvējā un aizvējā; halzes zudums sekundēs (noklusējums 15 s).
- **Vējš:**
  - TWD avots: instrumenti, halžu kursi vai manuāli;
  - TWS (ja nav instrumentu);
  - TWS koeficients (masta galā → ORC augstums);
  - dreifs.
- **Straume:** mērīta automātiski vai ievadīta (virziens, kn).
- **Signal K:** adrese, savienojums. No `10.10.10.1` savienojas automātiski. Arī sekla ūdens robeža (noklusējums 3 m).
- **Telefona sensori:** "telefons nostiprināts", orientācija, "Nulle" (laiva taisni), kompass = GPS kurss, priekšgala attālums.
- **Ierigošanas tabula:** 6 TWS joslas: mērķa sasvērums, vantis, bakštāgs, travelers, karietes, cits.
- **Ekrāns:** dienas režīms, grafisks starta skats, Savs skata rādītāji, vēja grafika periods.

---

## 3. Dati no sensoriem

### 3.1 Pašlaik iegūtie
| Lielums | Avots | Ceļš / tehnika | Lieto |
|---|---|---|---|
| Pozīcija (lat, lon) | Telefona GPS; rezervē B&G GPS | Geolocation; Signal K `navigation.position` | Visur |
| SOG, COG | No pozīcijām (GPS ātrums vai 5 s pārvietojums) | — | Starts, straume, ieraksts |
| BSP (ātrums caur ūdeni) | B&G lags | `navigation.speedThroughWater` | Patiesais vējš, sniegums, straume |
| AWA, AWS (šķietamais vējš) | B&G masta sensors | `environment.wind.angleApparent`, `speedApparent` | Patiesais vējš, Stūre |
| Kurss (HDG) | B&G kompass | `navigation.headingTrue` vai `headingMagnetic` + `magneticVariation` | TWD, Stūre, straume |
| Dziļums | B&G eholote | `environment.depth.belowTransducer` | Stūre, trauksme |
| AIS mērķi (MMSI, nosaukums, pozīcija, SOG, COG) | B&G AIS | Signal K `vessels.*` | AIS, starta panelis |
| Sasvērums, garensvēre | Telefona kustības sensori (jābūt nostiprinātam) | DeviceMotion/Orientation + "Nulle" | Trims, ieraksts |
| Kompass (telefons) | Telefona magnetometrs | DeviceOrientation + kalibrācija pret GPS | Rezerve, ieraksts |
| Laiks | GPS / ierīce | — | Taimeris, ieraksts |

Piezīmes:
- Vējš ir no B&G, bet patieso vēju lietotne rēķina pati. Signal K patiesā vēja vērtības (`speedTrue`, `angleTrueWater`) tiek abonētas, bet aprēķinā nav izmantotas.
- Caur `http://10.10.10.1` iPhone neatļauj telefona GPS, tāpēc pozīcija nāk no B&G GPS.

### 3.2 Plānotie vai iespējamie
| Lielums | Avots | Nozīme |
|---|---|---|
| Sasvērums un garensvēre no B&G kompasa | N2K PGN 127257 (Attitude), ja kompass to sūta (piem., Precision-9) | Trims bez telefona nostiprināšanas |
| Sasvērums, garensvēre, viļņu kustība | BNO085 IMU pie ESP32 | Ja B&G nesūta 127257 |
| Stūres leņķis | Autopilots, PGN 127245 | Laivas balanss (mērķis 3–5° augšvējā) |
| Patiesais vējš no B&G | PGN 130306 (true) | Salīdzinājums ar lietotnes aprēķinu |

---

## 4. Aprēķinātie lielumi

Leņķi ir grādos. "+" vēja maiņai nozīmē pa labi (pulksteņrādītāja virzienā, veer).

### 4.1 Vējš
| Lielums | Aprēķins |
|---|---|
| **TWS, TWA** (patiesais vējš pret ūdeni) | Šķietamā vēja vektors (AWA, AWS) mīnus laivas kustība caur ūdeni (BSP pa kursu). TWS reizina ar TWS koeficientu. |
| **TWD** | HDG + TWA. Bez instrumentiem: abu halžu kursu viduspunkts vai manuāli ievadīts. |
| **Ātrais / lēnais TWD** | Vienības vektoru eksponenciāla vidējošana ~15 s un ~5 min |
| **TWD maiņa** (statusa josla) | ātrais − lēnais, noapaļots uz 5° |
| **Vēja žurnāls** | TWD un TWS ik 5 s, 60 min, saglabājas arī pēc pārlādes |
| **Pastāvīgā maiņa** | Lineārā regresija TWD(t) izvēlētajā logā → °/10 min |
| **Svārstību amplitūda** | (p90 − p10) / 2 no atlikumiem ap tendenci |
| **Svārstību periods** | 2 × vidējais laiks starp tendences šķērsojumiem (histerēze 35 % no amplitūdas) |
| **Vēja klase** | stabils (amplitūda < 3° un maiņa < 4°); pastāvīgs (kopējā maiņa ≥ max(5°, 2×amplitūda)); citādi svārstīgs |
| **Fāze un pacelta halze** | Pēdējo 30 s atlikums > +h → labā halze pacelta; < −h → kreisā |
| **Laiks līdz maiņai atpakaļ** | periods/2 − laiks kopš pēdējā šķērsojuma |
| **TWS tendence** | Regresija → kn/10 min |
| **Vēja maiņa pret halzi (lift/header)** | |TWA atskaites kursam| − |TWA tagadējam kursam|; atskaites kurss katrai halzei tiek iemācīts automātiski |

### 4.2 Straume
- **Mērīta straume** = ātrums pret zemi (SOG, COG) − ātrums caur ūdeni (BSP pa HDG; augšvējā pieskaitīts dreifs uz aizvēja pusi).
- Vidējo ņem ~1 min un pagriezienos to neatjauno. To sāk lietot pēc 30 s datu; citādi izmanto ievadīto vērtību.

### 4.3 Sniegums un mērķi
| Lielums | Aprēķins |
|---|---|
| **Polāras BSP** | ORC polāra pie (TWS, |TWA|), interpolēta |
| **Sniegums %** | BSP / polāras BSP × 100, vidējots ~8 s. Bez instrumentiem: (GPS ātrums − straume) un TWA no TWD, atzīmēts "GPS ≈". |
| **Mērķa TWA un mērķa BSP** | Augšvējā no polāras labākā VMG leņķa; aizvējā no labākā VMG pa vējam |
| **VMG sniegums %** | BSP·|cos TWA| / mērķa VMG × 100 |
| **TWA novirze no mērķa** | |TWA| − mērķa TWA (augstāk/zemāk) |
| **Režīms** | augšvējš / šķērsvējš / aizvējš pēc TWA pret mērķa leņķiem (±12°) |

### 4.4 Starts
Līnijas koordinātas ar sākumpunktu PIN:
- **u** = vienības vektors no PIN uz RC; **n** = perpendikuls uz kursa pusi;
- **B** = laivas pozīcija + priekšgala nobīde;
- **v** = ātruma vektors; **v_n** = v · n.

| Lielums | Aprēķins |
|---|---|
| **DTL** | d = B · n (negatīvs — aiz līnijas) |
| **TTL** | ja v_n > 0,2 m/s: −d / v_n. Citādi ≈ −d / polāras augšvēja VMG + halzes zudums. |
| **TTB (rezerve)** | atlikušais laiks − TTL |
| **Pie starta (prognoze)** | d_šāv = d + v_n · T (pēdējās 180 s) |
| **OCS** | d > 0 pirms starta |
| **Izdevīgais gals** | adv = C · (vienības vektors pret vēju), kur C = vektors PIN→RC. Pozitīvs nozīmē, ka RC gals ir tuvāk vējam; adv metros parāda, cik tas gals ir "augstāk". |
| **Līnijas slīpums** | Leņķis starp līnijas perpendikulu un TWD |

### 4.5 Distance
| Lielums | Aprēķins |
|---|---|
| **Posma tips** | Leņķis starp zīmes peilējumu un TWD: šaurāk par mērķa TWA + dreifs + 5° → augšvējš; platāk par aizvēja mērķi − 5° → aizvējš; citādi sānvējš |
| **Ātrumi abās halzēs** | Polāras mērķa BSP pie mērķa TWA (vai iemācītie halžu kursi un SOG) + straumes vektors |
| **Laiks līdz layline t1 un pēc halzes t2** | Mērķa vektors D = t1·V1 + t2·V2 (V1 — tagadējā halze, V2 — otra), atrisināts ar determinantu |
| **Laiks līdz zīmei** | t1 + t2 + halzes zudums (ja abi > 1 s) |
| **Ceļš līdz zīmei** | t1·|V1| + t2·|V2| |
| **VMC** | ātrums · vienības vektors uz zīmi |
| **Sānvējā** | Kurss caur ūdeni, kas ar straumi ved taisni uz zīmi; laiks = attālums / ātrums pret zemi |
| **Vārtu izvēle** | Rēķina laiku līdz abām vārtu zīmēm un izvēlas ātrāko |
| **Finiša līnija** | Mērķē uz tuvāko līnijas punktu (10–90 % garuma) |
| **Laiks un ceļš līdz finišam** | Tagadējā posma laiks + visu atlikušo posmu laiki pa zīmju centriem |

### 4.6 Konkurenti (AIS)
- **Starpība laikā** = viņa atlikušais laiks līdz finišam − tavs. Abus rēķina ar tavas laivas polāru un to pašu distanci; tas nav ORC handikapa korekcija.
- **Starpība ceļā** — tāpat, metros.
- **Tendence** = starpības izmaiņa pēdējās 3 min → s/min.

### 4.7 Trims
| Lielums | Aprēķins |
|---|---|
| **BSP tendence** | Vidējais pēdējās 5 s − vidējais pirms 12–20 s; bulta, ja ≥ 0,08 kn |
| **Mērķa sasvērums** | Ierigošanas tabulas josla pēc TWS |
| **Sasvēruma novirze** | |sasvērums| − mērķis (zaļš ≤ 2°, dzeltens ≤ 5°, oranžs > 5°) |
| **Stabilitāte** | σ(|sasvērums|) 30 s → 10 posmi (σ ≤ 1° = 10, katrs +0,55° = −1) |
| **Trima pieraksta vidējie** | TWS, TWA, BSP, sniegums, sasvērums ±σ pēdējās 60 s |

### 4.8 Brauciena atskaite
- **Atdalīšana:** posmus atdala notikumi šāviens / zīme / finišs.
- **Halze:** pēc TWA zīmes (+ labā).
- **Augšvējš / aizvējš:** |TWA| < 70° / > 110°.
- **TWS diapazons:** p10–p90.
- **TWD svārstības:** p10–p90 ap vidējo.

### 4.9 Zaudējumu bilance
- **Posma ass:** kreisējumā vidējais TWD, pa vējam TWD + 180°, sānvējā posma virziens. Bez zīmju notikumiem — pēc katras sekundes TWA (augšvējš vai aizvējš).
- **Mērķis Vt:** polāras VMG (sānvējā ātrums pie posma TWA) pie posma vidējā TWS.
- **Katra sekunde:** iztrūkums Vt − p (p — SOG projekcija uz asi) sadalās bez atlikuma:
  - vējš = Vt − Vo (Vo — labākais polāras VMC jebkurā halzē pie esošā TWS un TWD);
  - nepareizā halze = Vo − Vk (Vk — labākais šajā halzē);
  - leņķis = Vk − polāras ātrums pie braukta TWA (uz asi);
  - ātrums = polāras ātrums − BSP (uz asi);
  - dreifs = BSP − SOG (uz asi).
- **Sekundes:** Σ iztrūkums · dt / Vt.
- **Manevri un zīmes:** logs −10…+30 s ap pagrieziena vidu (zīmei −20…+30 s); manevram pieskaita tikai daļu virs vidējā 20 s pirms un pēc.
- **Starts:** attālums aiz līnijas šāvienā / Vt.
- **Izmērītais manevra zudums (tikai GPS):** progress pa kursu bisektrisi pret vidējo progresu 20 s pirms un pēc; metri un sekundes.

---

## 5. Taktiskie salīdzinājumi: veikt manevru vai ne

Lietotne nesaka "dari", bet salīdzina variantus pēc laika līdz zīmei, ko rēķina no polārām, straumes un halzes zuduma. Lēmumu pieņem burātājs.

### 5.1 Halze vai turpināt šajā halzē (augšvējā / aizvējā)
Aprēķins katru sekundi sadala ceļu līdz zīmei divās daļās: **t1** šajā halzē un **t2** pēc halzes.

| Situācija | Ko lietotne parāda | Ieteikums |
|---|---|---|
| t1 > 0, t2 > 0 | "Turpini šajā halzē. Halze pie layline." un laiks līdz layline | Nav jāmaina: halze vajadzīga tikai pie layline. Agrāka halze nedod laika ieguvumu, ja vējš ir nemainīgs. |
| t2 < 0 (uz layline vai pāri) | "Esi uz layline — zīmi sasniegsi šajā halzē." | Halzi neveikt. Ja t2 < −15 s: "Layline pārbraukts — zīmi sasniegsi, nobraucot." Laiks zaudēts, tālāk brauc ar nobīdi. |
| t1 < 0 (aiz pretējās layline) | "Aiz pretējās layline — halze tūlīt." (sarkans) | Halze tūlīt: katra sekunde šajā halzē ir zaudēta |
| Sānvējš | "Burā taisni uz zīmi, kurss caur ūdeni …" | Manevrs nav vajadzīgs; kurss jau koriģēts pret straumi |

Halzes cena ir iestatījumos ("halzes zudums", noklusējums 15 s). To pieskaita laikam, ja ceļš prasa halzi; tāpēc īsas halzes "gandrīz pie zīmes" laiks rādās lielāks.

### 5.2 Vēja maiņas — halzēt uz kritumu
| Signāls | Avots | Lēmums |
|---|---|---|
| **Kritums** (header, josla "Vēja maiņa" negatīva) | Lift/header pret iemācīto halzes atskaites kursu | Svārstīgā vējā: halzē, kad kritums ir lielāks par pusi no svārstībām — otra halze būs pacelta |
| **Pacēlums** (lift) | — | Turpini: šī halze ved tuvāk zīmei |
| **"Labā/Kreisā halze pacelta ±X°"** (skats Vējš) | Fāze pret vēja tendenci | Brauc pacelto halzi; ja esi otrā, apsver halzi |
| **"Maiņa atpakaļ pēc ~N min"** | Svārstību periods | Ja maiņa atpakaļ gaidāma drīz (< halzes zudums + laiks līdz layline), halze var neatmaksāties: pagaidi |
| **"Vējš griežas pa labi/kreisi → izdevīga … puse"** | Pastāvīga maiņa | Ej uz to pusi, uz kuru vējš griežas (pa labi → labā puse), arī ja tagad tā halze ir sliktāka |
| **TWD maiņa ±10° vai vairāk** (statusa josla, izcelta) | Ātrais pret 5 min vidējo | Liela maiņa: pārskati, kurš ir layline un kurš ir izdevīgais distances sāns |

### 5.3 Starts
| Jautājums | Rādītājs | Lēmums |
|---|---|---|
| Kurš gals? | "▲ N m" pie PIN vai RC | Startē izdevīgajā galā, ja ieguvums (m) ir lielāks par drūzmas risku |
| Kad sākt braukt uz līniju? | TTB un LED | Zils = vēl ir rezerve (dedzini laiku); dzeltens = sāc braukt; oranžs = jau kavējies |
| Vai būsi pāri? | "Pie starta … m PĀRI" (sarkans) | Palēnini vai brauc paralēli līnijai, līdz prognoze ir aiz līnijas |
| Vai būsi par tālu? | "Pie starta … m aiz" | Paātrini vai brauc taisnāk uz līniju |
| OCS | Sarkans taimeris un mirgojoši LED | Atgriezies aiz līnijas (I/Z/U/melnais karogs nosaka, kā) |

### 5.4 Vārti un finišs
- **Vārti:** lietotne salīdzina laiku līdz abām vārtu zīmēm (ar halzēm un straumi) un mērķē uz ātrāko ("4p" / "4s").
- **Finišs:** mērķē uz tuvāko līnijas punktu; layline tiek rēķināts uz to.

### 5.5 Konkurenti
- Ja **starpība laikā** ir pozitīva un **tendence ▲**, tu esi priekšā un iegūsti: sedz konkurentu, neriskē.
- Ja tendence ir **▼**, konkurents iegūst: meklē citu vēju vai pusi (apsver halzi, ja tas ir otrā pusē).

### 5.6 Trims (nav manevrs, bet lēmums)
- **Sasvērums "par daudz"** → atlaid trimu vai pievelc bakštāgu, sēdi uz borta.
- **Sasvērums "par maz"** → vairāk jaudas.
- Pēc katras izmaiņas skaties **BSP bultu**: ↑ = izmaiņa palīdz.
- Ja ★ pieraksts konkrētā vēja joslā atkārtoti dod labāko sniegumu, pārnes to uz tabulu.

### Ierobežojumi
- **Ko lietotne nemodelē:** vēja maiņu nākotnē (izņemot svārstību perioda novērtējumu), brāzmas, citu laivu aizēnojumu un satiksmi, noteikumu situācijas.
- **AIS starpība** nav ORC handikapa korekcija.
- **Mērķa sasvērums** ir noklusējuma minējums, kas jāprecizē ar saviem datiem.
