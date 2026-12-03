# Regates asistents — funkciju, datu un aprēķinu apraksts

Versija `2026-12-03.17` (stāvoklis 2026-12-03). Laiva: Gabriel LAT-3, ORC Club 2026, sert. 040/26.

Saturs:
1. Kas tas ir un kā darbojas
2. Lietotnes funkcijas
3. Dati no sensoriem
4. Aprēķinātie lielumi
5. Taktiskie salīdzinājumi: veikt manevru vai ne
6. Ierobežojumi un kas nav pārbaudīts

---

## 1. Kas tas ir un kā darbojas

**Regates asistents** ir lietotne telefonam vai planšetei. Tā palīdz startā, distancē, trimā un analīzē pēc brauciena. Visa lietotne ir viens fails `index.html` bez ārējām bibliotēkām, un tā strādā bez interneta. Dati (iestatījumi, braucieni, vēja žurnāls) glabājas tikai ierīcē.

**Kā lietotni var atvērt:**

| Veids | Adrese | Atjaunināšana |
|---|---|---|
| Pārlūks / sākuma ekrāna ikona | https://artursnorigas-arch.github.io/regates-asistents/ | Pati: zilā josla "Jauna versija" → Atjaunināt |
| Uz laivas caur ESP32 vārteju | `http://10.10.10.1` (ESP32 Wi-Fi tīkls) | Ar jaunu ESP32 ierakstu (lietotne ir iebūvēta platē) |
| iOS / Android lietotne (Capacitor) | — | iOS pārbūvējot caur Mac; Android ar jaunu APK |

**Sistēmas uzbūve uz laivas:**
```
B&G sensori (NMEA 2000): kompass, GPS, lags, vējš, dziļums, AIS, autopilots
        │
        ▼
ESP32 vārteja (N2K → Signal K, Wi-Fi 10.10.10.1) ──► telefons (lietotne)
                                                         ▲
                              telefona GPS un kustības sensori (ja telefons nostiprināts)
```

**Funkciju grupas.** Visas ir ieslēgtas; nevajadzīgās var izslēgt sadaļā Iestatījumi → Funkcijas. Free/Pro dalījuma nav.

| Grupa | Ko ieslēdz |
|---|---|
| **Pamats** (vienmēr) | Starts, līnija, kurss, ātrums, vēja maiņa, laiks distancē, ieraksts un eksports |
| **ORC polāras** | Mērķa ātrums un leņķis, sniegums, ORC labotais laiks |
| **Distance** | Zīmes, vārti, finišs, laylines, automātiska zīmju apņemšana, laiks līdz finišam |
| **Jahtas instrumenti (Signal K)** | Vējš, BSP, kompass, dziļums, sasvērums no B&G |
| **AIS** | Konkurentu sekošana un starpība (arī ORC labotajā laikā) |

**Darba cikls:**
1. **Pirms sezonas / ziemā:** polāra no sertifikāta, kalibrācija, ierigošanas tabula, buru tabula, jaunākais ORC sertifikātu fails.
2. **Pirms sacensībām:** kartīte "Sacensības" — braucieni ar vērtēšanas metodi un distanci (no sacensību instrukcijas), sava un konkurentu sertifikāti (iesaldēti). Ja kaut kā trūkst, startā parādās atgādinājums.
3. **Sacensībās:** starts → distance (laylines, vēja maiņas, sniegums, trims, buras, AIS konkurenti ar ORC rezervi) → finišs. Viss tiek ierakstīts ik sekundi.
4. **Pēc brauciena:** atskaite, zaudējumu bilance, implied wind, layline precizitāte, ORC rezultāts un salīdzinājums ar oficiālo protokolu, savas polāras, kalibrācijas pārbaude, mērķi, sasvērums, buru izvēle. Ieteikumus (halzes zudums, dreifs, mērķa sasvērums, buru tabula, ORC metode) var pieņemt ar pogu, un tie atgriežas 1.–2. solī.

---

## 2. Lietotnes funkcijas

### 2.1 Galvenās cilnes
| Cilne | Saturs |
|---|---|
| **Ekrāns** | Instrumentu panelis ar 7 skatiem (2.2) |
| **Distance** | Posma aprēķins, distances karte, zīmju redaktors, distances veidnes, starta līnija |
| **AIS** | Līdz 3 izvēlētiem konkurentiem: starpība laikā un ceļā, ORC labotā starpība, tendence; sertifikātu piesaiste; redzamo AIS mērķu saraksts |
| **Braucieni** | Sacensības (braucieni, metodes, iesaldēti sertifikāti), ORC labotā laika kalkulators un protokola salīdzinājums, ieraksts, saglabātie braucieni ar karti, atskaiti, zaudējumu bilanci, implied wind un layline precizitāti, eksports, trima žurnāls, analīzes (savas polāras, kalibrācija, mērķi, sasvērums, buras) |
| **Iestatījumi** | Funkcijas, starta procedūra, vējš, ORC polāras, starta līnijas koordinātas, telefona nostiprināšana, ierigošanas tabula, buras, ekrāns, signālu žurnāls, Signal K, instrumentu kalibrācija, simulācija |

### 2.2 Instrumentu skati (Ekrāns)
Skatus pārslēdz ar pogām vai vilkšanu pa kreisi/pa labi: Starts → Stūre → Vējš → Ātrums → Trims → Zīme → Savs.

**Starts — līdz starta brīdim grafisks skats (Vakaros Atlas stilā)**
- **7 LED josla** rāda rezervi (TTB): zils posms = 5 s rezerves; dzeltens < 5 s; oranžs = kavējies; sarkans mirgo = pāri līnijai pirms starta (OCS). Bez uzņemtas līnijas pēdējā minūtē josla rāda taimeri (10 s posms).
- **Info josla:** procedūras stāvoklis, pulkstenis, GPS zīme (sarkana, ja GPS nav).
- **Taimeris:** liels, pēdējās sekundēs sarkans; OCS gadījumā sarkans fons un "PĀRI LĪNIJAI!".
- **Līnijas panelis:** PIN (pa kreisi) un RC (pa labi), kursa puse augšā; attāluma līnijas 10–1000 m ar automātisku mērogu; sava laiva pildīta, AIS konkurenti kontūrās; izdevīgais gals "▲ 14 m"; pēdējās 3 min prognoze "Pie starta 12 m aiz / 8 m PĀRI" ar apli prognozētajā vietā.
- **Apakšā:** BSP (vai SOG), HDG, DTL (m no priekšgala), TTB vai TTL ("≈", ja no polāras).
- **Pogas:** PIN, SĀKT/SINHR., RC.
- **Pēc starta** (5 s pēc šāviena) skats pārslēdzas uz COG, SOG un vēja maiņas joslu.
- Grafisko skatu var izslēgt; tad ir skaitļu skats ar taimeri, attālumu līdz līnijai un joslu "Favorizētais gals" vai "Starta temps".

**Stūre — B&G SailSteer stilā**
- Kompasa aplis ar kursu rāmī un COG trīsstūri; sarkanais un zaļais sektors ±mērķa TWA.
- Patiesais vējš (zils) un šķietamais ("A"); zīme ar peilējumu; laylines abām halzēm.
- Straume: violeta bulta laivas korpusā ar kn un avotu (mērīta/ievadīta).
- **Stūrēšanas norāde** zem priekšgala: "◀ 5°" / "5° ▶" / "✓ KURSĀ" — uz kursu līdz zīmei (ja var braukt taisni) vai uz mērķa TWA augšvējā un aizvējā.
- **Galvene:** zīme, attālums un kurss; laiks līdz layline abām halzēm (Lb/Kr); TWD ar maiņu 5° soļos un TWS.
- **Stūros:** dziļums (ar "SEKLS!") un AWA·AWS.
- **Apakšā:** BSP/SOG, TWA ar mērķi un novirzi ("mērķis 152° (+3)") vai "šķērsvējš", polāras ātrums un sniegums %.

**Vējš**
- **Grafiks:** TWD 10/20/30/60 min (laiks uz leju, augšā "tagad"); zaļš laukums — vējš pa labi no tendences (labā halze pacelta), sarkans — pa kreisi (kreisā pacelta); dzeltena tendences līnija ar svārstību joslu; labajā malā TWS līkne.
- **Galvenē ieteikums:** "Labā halze pacelta +6°", "maiņa atpakaļ pēc ~1,5 min", "Vējš griežas pa labi → izdevīga labā puse".
- **Apakšā:** TWD un vidējais, tendence (svārstība ar periodu, pastāvīgā maiņa °/10 min vai "stabils"), TWS ar tendenci.

**Ātrums**
- Sniegums pret ORC %, BSP, josla "TWA pret mērķi" (AUGSTĀK / ZEMĀK vai DZIĻĀK, 1° uz segmentu).
- Ja ORC izslēgts: SOG, laiks distancē, vēja maiņa.

**Trims**
- Sniegums pret polāru % liels; BSP ar tendences bultu (↑ paātrinās, ↓ palēninās).
- Mērķis: polāras ātrums, TWA un mērķa TWA.
- Sasvēruma loks 0–35° ar mērķa joslu ±2° no ierigošanas tabulas un tekstu "mērķī / +3° par daudz / −2° par maz".
- Stabilitātes josla: cik vienmērīgs sasvērums bija 30 s.
- **Apakšā:** ieteicamā bura ("Bura Foks" vai, ja augšā ilgāk par 15 s ir cita, "Ieteicams Foks" un dzeltena poga), pašreizējās vēja joslas iestatījumi, poga **⛵** (atzīmē, kura bura augšā) un "✎ Pierakstīt trimu".

**Zīme** (tikai, ja distance iestatīta)
- Ja jāiet ar halzēm: laiks līdz layline un ceļš līdz zīmei; ja var braukt taisni: laiks līdz zīmei un ceļš līdz finišam. Josla "Sniegums".

**Savs**
- Divi lieli rādītāji un viena josla pēc izvēles.
- Rādītāji: sasvērums, garensvēre, kompass, taimeris, līdz līnijai, pie starta, rezerve, dziļums, SOG, COG, VMC, līdz layline, laiks līdz zīmei/finišam, ceļš līdz zīmei/finišam, taisni līdz zīmei, peilējums, sniegums, BSP, ORC ātrums, VMG sniegums, TWA, laiks distancē, mērķa BSP, vēja tendence, pacelta halze, vēja maiņa, bura (ieteicamā).
- Joslas: starta temps, līdz līnijai, vēja maiņa, sniegums, TWA pret mērķi.

### 2.3 Kopējie elementi
- **Statusa josla:** GPS avots, BSP, TWS, TWA (Lb zaļš / Kr sarkans), TWD ar maiņu ±5/±10/±15° pret 5 min vidējo.
- **Darbību logs** (pieskāriens panelim, aizveras pēc 10 s): ↺ Jauns starts; ■ STOP un saglabāt (abi ar apstiprinājumu); zīmju uzņemšana šeit — 📍 mērķa zīme, ＋ jauna zīme, 🏁 finiša līnijas gali; pilnekrāns; dienas/nakts režīms.
- **Pilnekrāna sacensību režīms**, dienas režīms (melns uz balta), ekrāns nenodziest (Wake Lock).
- **Skaņas un vibrācija:** starta signāli; pīkstieni 60 s, 30 s un 10…1 s pirms starta; halze; zīmes apņemšana; finišs; sekla ūdens trauksme.
- **Brīdinājumi:** GPS nav, sekls ūdens; brūna josla startā, ja sacensībām trūkst metodes vai sertifikātu; zilā josla "Jauna versija" (tikai, kad ieraksts nenotiek).
- **Simulācija:** GPS, vējš ar svārstībām, laiva, starta līnija, 4 AIS konkurenti — testēšanai mājās.

### 2.4 Starta procedūra
- **Procedūra:** 5-4-1-0 (RRS 26) vai 3-2-1-0; vairākas klases pēc kārtas; sagatavošanās karogs P/I/Z/U/melnais (ar noteikumu atgādinājumu).
- **Taimeris:** SĀKT — signāls tagad; SINHR. — uz leju līdz pilnajai minūtei; SINHR. turēta 1,5 s procedūras laikā aptur procedūru.
- **Starta līnija:** PIN un RC uzņem ar pogām vai ievada ar koordinātām; priekšgala nobīde iestatāma.
- **Šāviena brīdī:** ieraksts sākas automātiski, distances posms un AIS konkurentu posmi tiek atiestatīti, ierakstā notikums "šāviens" (attālums līdz līnijai un SOG); ORC finiša laiks tiek atiestatīts.

### 2.5 Distance
- **Zīmes:** zīme (apņemt pa kreiso/labo bortu), vārti, finiša līnija.
- **Pozīcija:** peilējums un attālums no RC, savas vai citas zīmes; koordinātas; "Šeit (GPS)"; braucot — no darbību loga.
- **Veidnes:** vējš–aizvējš (1 · vārti 4), trapece, trijstūris, brīva; augšvēja posma garums, apļi, finišs.
- **Apņemšana:** automātiski, kad laiva iebrauc zonā (noklusējums 40 m) un tad attālinās vai peilējums pagriežas > 100°. Finišs — šķērsojot finiša līniju; ieraksts beidzas pēc 15 s.
- **Rāda:** posma tipu, ieteikumu tekstā, layline laikus, VMC, laiku un ceļu līdz zīmei un finišam, distances karti.

### 2.6 AIS konkurenti
- AIS mērķi nāk no Signal K (B&G AIS caur ESP32). Līdz 3 izvēlētiem konkurentiem.
- **Kartīte:** starpība laikā un ceļā līdz finišam; par cik zīmēm apsteidz vai atpaliek; tendence s/min (3 min); SOG, COG un halze abiem.
- **"Labotais laiks (ORC)":** paredzētā starpība pēc ORC labotā laika (+ = tu priekšā). Konkurenta sertifikāts piesaistās automātiski pēc nosaukuma vai izvēlas sarakstā.
- **"Rezerve" / "Jāatgūst":** cik braukšanas sekundes vēl drīksti zaudēt (vai cik jāatgūst), lai pēc ORC būtu priekšā; s/NM uz atlikušo distanci un pulksteņa laiks, līdz kuram jāfinišē. Pēc sava finiša — līdz kuram laikam konkurentam jāfinišē, lai uzvarētu (vai "vairs nevar uzvarēt").
- Konkurenti redzami arī starta panelī.

### 2.7 ORC labotais laiks (Braucieni)
- **Sacensības (pirms regates):** nosaukums un datumi; braucieni ar datumu, vērtēšanas metodi (no sacensību instrukcijas) un distanci; pašreizējais brauciens. Mana jahta un konkurenti (no saraksta vai ielīmējot Manage2Sail pieteikumu sarakstu / buru Nr.) ar **iesaldētu sertifikāta kopiju** — vēlāki ORC atjauninājumi to nemaina; jahtai bez sertifikāta ToT var ievadīt ar roku. Pārbaudes saraksts: ✓/✗ metode katram braucienam, mana jahta, konkurenti; ⚠ sertifikāts izdots pēc sacensību sākuma, vecāks par gadu, sarakstā ir cits. "Atjaunot visus no saraksta" — pēc jaunākā ORC faila ielādes. Kad sacensības izvēlētas, ORC kalkulators, AIS labotais laiks un protokola salīdzinājums lieto pašreizējā brauciena metodi, distanci un iesaldētos sertifikātus.
- **Atgādinājums pie starta:** sākot starta secību, ja sacensības nav izvēlētas vai tām kaut kā trūkst — josla ekrāna augšā ar trūkstošo un pogu "Atvērt" (startu neaptur).
- **Metodes:** ToT (All Purpose, Windward/Leeward, Offshore); Triple Number piekrastē un atklātā jūrā (vājš/vidējs/stiprs); ToD (All Purpose, W/L, Offshore); PCS (konstruēta distance, W/L, All Purpose, Offshore).
- **Sertifikāti:** iebūvēti 47 LAT sertifikāti no ORC datubāzes; papildina vai atjauno ar ORC JSON failu (arī citu valstu jahtas).
- **Kalkulators:** metode, distance (vai no zīmēm), sava jahta, TWD konstruētai distancei; konkurentu rindas ar braukšanas laiku → vietas, labotie laiki, starpības, PCS scoring wind.
- **Salīdzināt ar protokolu:** ielīmē rezultātu tabulu (jebkurš teksts ar buru Nr. vai nosaukumu un laikiem) → lietotne atrod braukšanas un labotā laika kolonnas un rīkotāju metodi (✓ sakrīt / ≈ / ✗), ToD gadījumā arī distanci (vai nolasa "… NM" no protokola); jahtas bez sertifikāta iekļautas vietās; ⚠ — protokolā cits ToT nekā lietotnes sertifikātā (sertifikāts mainīts); katrai jahtai lietotnes novirze no protokola un cik braukšanas laika mums vajadzēja atgūt vai bija rezerve (arī s/NM); poga "Lietot šo metodi".

### 2.8 Braucieni un analīze
- **Ieraksts** ik 1 s: ar starta signālu, ar pogu vai automātiski (> 2 kn ilgāk par 30 s; beidzas pēc 5 min zem 0,8 kn).
- **Notikumi ierakstā:** starts, šāviens, halze, zīme, zīme uzņemta, finišs, trims, bura, telefona nostiprināšana, stop.
- **Brauciena karte:** trase, krāsota pēc ātruma, ar halžu punktiem.
- **Kopsavilkums:** ilgums, nobrauktais ceļš (NM), vidējais un maksimālais SOG, halzes, punktu skaits.
- **Brauciena atskaite:** starts (attālums un ātrums šāvienā); pirmās minūtes vidējais SOG; brauciena un posmu laiki; labā/kreisā halze %; halžu skaits; sniegums (kopā, augšvējā, aizvējā); vidējais un maksimālais BSP; TWS diapazons; TWD un svārstības.
- **Zaudējumu bilance:** cik sekunžu zaudēts pret polāras ideālo laiku un kur:
  - komandas zudumi: starts, halzes un pagriezieni, zīmju apņemšana, ātrums pret polāru, leņķis (par asu / par dziļu), nepareizā halze (kritumos);
  - ārējie (pelēki): vējš (spiediens, maiņas), dreifs un straume, bez instrumentu datiem;
  - pa posmiem ar galveno zuduma iemeslu;
  - katrs manevrs pēc GPS: pagrieziena leņķis, zudums s un m, SOG pirms un minimālais; vidējais → poga "Lietot N s kā halzes zudumu".
- **Implied wind:** pie kāda vēja ORC polārs dotu braukto ātrumu — mērītais un implied TWS un starpība augšvējā, sānvējā, aizvējā un kopā; grafiks pa minūtēm; norāde, vai iztrūkums ir visos kursos (vēja mērītājs vai polārs) vai vienā (sniegums vai kalibrācija).
- **Layline precizitāte:** katrai augšvēja zīmei — attālums no pēdējās garās halzes, cik metru pārsniegts (+) vai pietrūka (−), papildu halzes un cik no tā dotu lietotnes layline kļūda; kreisējumā pa halzēm — lietotnes prognozētā kursa kļūda, stūrēšana pret ORC mērķa TWA un dreifs (COG pret HDG); poga "Lietot dreifu N°".
- **Eksports:** CSV, JSON, GPX (lietotnē arī kopīgošana).
- **Trima žurnāls:** pieraksti ar iestatījumiem, piezīmi un 60 s vidējiem; pa vēja joslām, ★ labākais sniegums; "→ Tabulā" pārnes uz ierigošanas tabulu.
- **Analīzes no visiem braucieniem** (vajag B&G datus):

| Karte | Ko rāda | Ko var pieņemt |
|---|---|---|
| **Kur zem ORC — savas polāras** | Tabula TWA × TWS: sniegums % (p90) katrā šūnā, kreisēšanas un pa vējam VMG %, 3 lielākie iztrūkumi | — |
| **Kalibrācijas pārbaude** | Halžu pāri: AWA asimetrija, TWD lēciens halzē, TWS starpība starp halzēm; SOG/BSP mediāna | Ieteiktās vērtības ievada Iestatījumos |
| **Mērķi pa vēja joslām** | ORC mērķu tabula (↑/↓ TWA, BSP, VMG); faktiskais TWA pret mērķi (par asu/dziļu/platu), VMG %, savs labākais VMG leņķis | — |
| **Mērķa sasvērums no datiem** | Katrai ierigošanas joslai: braukts sasvērums, labākā VMG sasvērums, VMG pa 2° joslām | "Pieņemt" → ierigošanas tabula |
| **Buru izvēle no datiem** | Katrā TWS × TWA šūnā sniegums katrai burai; "!" kur dati nesakrīt ar tabulu | "Pieņemt datu ieteikumus" → buru tabula |

### 2.9 Iestatījumi
- **Funkcijas:** grupu ieslēgšana/izslēgšana.
- **Starta procedūra:** veids, klases, karogs, skaņas.
- **Vējš:** TWD avots (instrumenti, halžu kursi, manuāli); TWS (ja nav instrumentu); TWS koeficients; dreifs; straume (mērīta vai ievadīta).
- **ORC sertifikāts — polāras:** ORC polāra (Gabriel 040/26 iebūvēta, ievadāma cita); mērķa TWA/VMG; halzes zudums s (noklusējums 15, var iestatīt no izmērītā).
- **Starta līnija — koordinātas**, priekšgala attālums.
- **Telefona nostiprināšana:** "telefons nostiprināts", orientācija, "Nulle" (laiva taisni), kompass = GPS kurss.
- **Ierigošanas tabula:** 6 TWS joslas — mērķa sasvērums, vantis, bakštāgs, travelers, karietes, cits.
- **Buras un buru izvēles tabula:** buras pēc sertifikāta (foks J 46,79 m², simetrisks spinakers S 126,16 m²; var pievienot citas); tabula TWS × TWA ar ieteicamo buru (pieskāriens maina); noklusējums — pieņēmums.
- **Ekrāns:** dienas režīms, grafisks starta skats, Savs skata rādītāji, vēja grafika periods.
- **Signal K:** adrese, savienojums (no `10.10.10.1` automātiski), sekla ūdens robeža (noklusējums 3 m).
- **Instrumentu kalibrācija:** BSP koeficients, AWS koeficients, AWA nobīde, upwash (augšvēja korekcija), sasvēruma korekcija, masta augstums; tiešraides rādījums "neapstrādāts → kalibrēts".
- **Simulācija un dati:** simulācijas režīms (bez GPS), parauga distance, visu datu dzēšana.

---

## 3. Dati no sensoriem

### 3.1 Pašlaik iegūtie
| Lielums | Avots | Ceļš / tehnika | Lieto |
|---|---|---|---|
| Pozīcija (lat, lon) | Telefona GPS; caur 10.10.10.1 — B&G GPS | Geolocation; Signal K `navigation.position` | Visur |
| SOG, COG | No pozīcijām (GPS ātrums vai 5 s pārvietojums) | — | Starts, straume, ieraksts, manevru zudums |
| BSP (ātrums caur ūdeni) | B&G lags | `navigation.speedThroughWater` | Patiesais vējš, sniegums, straume |
| AWA, AWS (šķietamais vējš) | B&G masta sensors | `environment.wind.angleApparent`, `speedApparent` | Patiesais vējš, Stūre |
| Kurss (HDG) | B&G kompass | `navigation.headingTrue` vai `headingMagnetic` + `magneticVariation` | TWD, Stūre, straume |
| Sasvērums (roll), garensvēre | B&G kompass, ja sūta PGN 127257; citādi telefons | Signal K `navigation.attitude`; DeviceMotion + "Nulle" | Trims, sasvēruma korekcija, ieraksts, mērķa sasvērums |
| Dziļums | B&G eholote | `environment.depth.belowTransducer` | Stūre, trauksme |
| AIS mērķi (MMSI, nosaukums, pozīcija, SOG, COG) | B&G AIS | Signal K `vessels.*` | AIS, starta panelis, ORC starpība |
| Kompass (telefons) | Telefona magnetometrs | DeviceOrientation + kalibrācija pret GPS | Rezerve, ieraksts |
| Laiks | GPS / ierīce | — | Taimeris, ieraksts |
| Bura augšā | Komanda (poga ⛵) | — | Buru ieteikums, ieraksts, buru analīze |

Piezīmes:
- Vējš ir no B&G, bet patieso vēju lietotne rēķina pati no kalibrētiem neapstrādātajiem datiem. Signal K `speedTrue`, `angleTrueWater` tiek abonēti, bet aprēķinā nav izmantoti.
- Caur `http://10.10.10.1` iPhone neatļauj telefona GPS, tāpēc pozīcija nāk no B&G GPS.

**Brauciena ieraksts** (IndexedDB, eksports JSON): sākums, beigas, distances zīmju secība, sacensības un brauciens ar metodi, layline iestatījumi (avots, dreifs, ievadītā straume), punkti un notikumi. Notikumam "zīme" glabājas apņemtās zīmes koordinātas (vārtiem — tuvākais gals).

**Ieraksta punkts (ik 1 s, CSV kolonnas):** laiks UTC, lat, lon, SOG, COG, novirze no halzes, lift, TWD, halze, sasvērums, garensvēre, kompass, telefons nostiprināts, BSP, AWS, AWA, TWS, TWA, kurss, sniegums %, polāras BSP, avots, BSP/AWS/AWA neapstrādāti, bura.

### 3.2 Plānotie vai iespējamie
| Lielums | Avots | Nozīme |
|---|---|---|
| Sasvērums, garensvēre, viļņu kustība | BNO085 IMU pie ESP32 | Ja B&G kompass nesūta PGN 127257 |
| Stūres leņķis | Autopilots, PGN 127245 | Laivas balanss (augšvējā mērķis 3–5°) |
| Patiesais vējš no B&G | PGN 130306 (true) | Salīdzinājums ar lietotnes aprēķinu |
| Mērītā straume ierakstā | Lietotnes aprēķins (jau ir tiešraidē) | Layline precizitātes prognozē tagad straumes nav |
| Ieraksts pašā platē | ESP32-S3-N8R8 (8 MB PSRAM, pienāks 2027-01) | Brauciens saglabājas arī bez telefona; AIS un vēja vēsture pieslēdzoties |

---

## 4. Aprēķinātie lielumi

Leņķi grādos. "+" vēja maiņai nozīmē pa labi (pulksteņrādītāja virzienā). TWA "+" = labā halze (vējš no labā borta).

### 4.1 Kalibrācija (pirms vēja aprēķina)
| Korekcija | Aprēķins |
|---|---|
| **BSP** | BSP × BSP koeficients |
| **AWS** | AWS × AWS koeficients |
| **AWA nobīde** | AWA + nobīde |
| **Sasvēruma korekcija** | Šķietamā vēja šķērskomponente / cos(sasvērums) |
| **Upwash** | No |AWA| atņem upwash pilnā apmērā līdz 30°, mazinot līdz 0 pie 90° |
| **Masta augstums** | TWS × (10 / h)^(1/7), ja h > 10,5 m (ORC polāras ir pie 10 m) |

### 4.2 Vējš
| Lielums | Aprēķins |
|---|---|
| **TWS, TWA** | Kalibrētais šķietamā vēja vektors mīnus laivas kustība caur ūdeni (BSP pa kursu); TWS × TWS koeficients |
| **TWD** | HDG + TWA. Bez instrumentiem: abu halžu kursu viduspunkts vai manuāli |
| **Ātrais / lēnais TWD** | Vienības vektoru eksponenciāla vidējošana ~15 s un ~5 min |
| **TWD maiņa** (statusa josla) | ātrais − lēnais, noapaļots uz 5° |
| **Vēja žurnāls** | TWD un TWS ik 5 s, 60 min (saglabājas pēc pārlādes) |
| **Pastāvīgā maiņa** | Lineārā regresija TWD(t) → °/10 min |
| **Svārstību amplitūda** | (p90 − p10) / 2 no atlikumiem ap tendenci |
| **Svārstību periods** | 2 × vidējais laiks starp tendences šķērsojumiem (histerēze 35 % no amplitūdas) |
| **Vēja klase** | stabils (amplitūda < 3°, maiņa < 4°); pastāvīgs (maiņa ≥ max(5°, 2 × amplitūda)); citādi svārstīgs |
| **Pacelta halze** | Pēdējo 30 s atlikums > +h → labā pacelta; < −h → kreisā |
| **Laiks līdz maiņai atpakaļ** | periods/2 − laiks kopš pēdējā šķērsojuma |
| **TWS tendence** | Regresija → kn/10 min |
| **Lift/header pret halzi** | |TWA atskaites kursam| − |TWA tagad|; atskaites kurss katrai halzei iemācīts automātiski |

### 4.3 Straume
- **Mērīta straume** = ātrums pret zemi (SOG, COG) − ātrums caur ūdeni (BSP pa HDG; augšvējā pieskaitīts dreifs uz aizvēja pusi).
- Vidējo ņem ~1 min, pagriezienos neatjauno; lieto pēc 30 s datu, citādi ievadīto vērtību.

### 4.4 Sniegums un mērķi
| Lielums | Aprēķins |
|---|---|
| **Polāras BSP** | ORC polāra pie (TWS, |TWA|), interpolēta; šaurāk par mērķa leņķi = kreisēšanas BSP, platāk par pagrieziena leņķi = pa vējam BSP |
| **Sniegums %** | BSP / polāras BSP × 100, vidējots ~8 s. Bez instrumentiem: (GPS ātrums − straume) un TWA no TWD ("GPS ≈") |
| **Mērķa TWA un BSP** | Augšvējā labākā VMG leņķis; aizvējā labākā VMG pa vējam leņķis (pagrieziena leņķis) |
| **VMG sniegums %** | BSP·|cos TWA| / mērķa VMG × 100 |
| **TWA novirze** | |TWA| − mērķa TWA |
| **Režīms** | augšvējš / šķērsvējš / aizvējš pēc TWA pret mērķa leņķiem (±12°) |
| **Ieteicamā bura** | Buru tabulas šūna: TWA rinda (kreisē / tuvākā polāras rinda / pa vējam) × tuvākā TWS kolonna |

### 4.5 Starts
Līnijas koordinātas ar sākumpunktu PIN: **u** — vienības vektors PIN→RC; **n** — perpendikuls uz kursa pusi; **B** — laivas pozīcija + priekšgala nobīde; **v** — ātrums; **v_n** = v · n.

| Lielums | Aprēķins |
|---|---|
| **DTL** | d = B · n (negatīvs — aiz līnijas) |
| **TTL** | ja v_n > 0,2 m/s: −d / v_n; citādi ≈ −d / polāras augšvēja VMG + halzes zudums |
| **TTB (rezerve)** | atlikušais laiks − TTL |
| **Pie starta (prognoze)** | d + v_n · T (pēdējās 180 s) |
| **OCS** | d > 0 pirms starta |
| **Izdevīgais gals** | C · (vienības vektors pret vēju), C = PIN→RC; + nozīmē RC augstāk, metros |
| **Līnijas slīpums** | Leņķis starp līnijas perpendikulu un TWD |

### 4.6 Distance
| Lielums | Aprēķins |
|---|---|
| **Posma tips** | Zīmes peilējums pret TWD: šaurāk par mērķa TWA + dreifs + 5° → augšvējš; platāk par pagrieziena leņķi − 5° → aizvējš; citādi sānvējš |
| **Ātrumi abās halzēs** | Polāras mērķa BSP pie mērķa TWA (augšvējā vai aizvējā) vai iemācītie kursi un SOG, + straumes vektors |
| **t1 līdz layline un t2 pēc halzes** | D = t1·V1 + t2·V2 (V1 — šī halze, V2 — otra), atrisināts ar determinantu |
| **Laiks līdz zīmei** | t1 + t2 + halzes zudums (ja abi > 1 s) |
| **Ceļš līdz zīmei** | t1·|V1| + t2·|V2| |
| **VMC** | ātrums · vienības vektors uz zīmi |
| **Sānvējā** | Kurss caur ūdeni, kas ar straumi ved taisni uz zīmi; laiks = attālums / ātrums pret zemi |
| **Vārti** | Laiks līdz abām zīmēm, izvēlas ātrāko |
| **Finiša līnija** | Tuvākais līnijas punkts (10–90 % garuma) |
| **Laiks un ceļš līdz finišam** | Tagadējais posms + atlikušie posmi pa zīmju centriem |

### 4.7 Konkurenti (AIS)
- **Starpība laikā** = konkurenta atlikušais laiks līdz finišam − tavs; abus rēķina ar tavas laivas polāru un to pašu distanci.
- **Starpība ceļā** — tāpat, metros. **Tendence** — starpības izmaiņa 3 min → s/min.
- **Rezerve (prasītais laiks):** labotā starpība dC pārrēķināta braukšanas sekundēs: rezerve = dC / slīpums, kur slīpums = labotās starpības izmaiņa, ja tavam laikam pieskaita 20 s (ToT — tavs ToT koeficients, ToD — 1, PCS — skaitliski). s/NM = rezerve / atlikušās jūdzes. Finiša termiņš = tagad + paredzētais atlikušais laiks + rezerve.
- **ORC labotā starpība:** paredzamais braukšanas laiks abiem (līdz šim + atlikušais); konkurenta atlikušo pārrēķina ar abu sertifikātu koeficientu attiecību pie esošā TWS (ToT, ToD vai PCS līknes); tad abiem labotais laiks ar izvēlēto metodi; + = tu priekšā.

### 4.8 ORC labotais laiks
| Metode | Aprēķins |
|---|---|
| **ToT** | labotais = ToT × braukšanas laiks (ToT: All Purpose / W/L / Offshore) |
| **Triple Number** | ToT koeficients vājam, vidējam vai stipram vējam (piekrastē vai atklātā jūrā) |
| **ToD** | labotais = laiks − (ToD − ātrākās jahtas ToD) × distance |
| **PCS** | Katrai jahtai scoring wind — vēja ātrums, pie kura tās līkne dod laiks/distance (robežās 4–24 kn); uzvar lielākais W; katrai ToD(W), tad kā ToD (ORC 402.9) |
| **Protokola salīdzinājums** | Ieraksts sākas rindā ar buru Nr. (sertifikātu buru Nr. no 1–3 blakus vārdiem vai paraugs AAA 123) vai jahtas nosaukumu, un tam pieder laiki (h:mm:ss/mm:ss) līdz nākamajam — der arī Manage2Sail kopija, kur viena jahta aizņem vairākas rindas; pirmais skaitlis 0–2,xxxx ierakstā — protokola ToT. Katram kolonnu pārim (braukšanas, labotais) × metodei: ToT — |E·k − C|; ToD — mazākie kvadrāti (E − C) = ToD·D + c → D; PCS — lietotnes aprēķins ar distanci (ievadīta vai no ToD), pēc mediānas nobīdes. Labākā — mazākā mediāna |novirze| (≥ 3 jahtas, ≥ 70 % rindu; 0,5 s robežās vairāk jahtu, tad mazākā laika kolonna). Man jāatgūst = ΔC / dC/dE (lietotnes, −20 s) |
| **Konstruētā distance** | Posmi no starta līnijas viduspunkta caur zīmēm; katra posma TWA pret TWD; s/NM pēc TWA no sertifikāta līknēm (Beat·cos a kreisējot, Run·|cos a| pa vējam, starp tiem interpolēts) |

### 4.9 Trims un sasvērums
| Lielums | Aprēķins |
|---|---|
| **BSP tendence** | Vidējais pēdējās 5 s − vidējais pirms 12–20 s; bulta, ja ≥ 0,08 kn |
| **Mērķa sasvērums** | Ierigošanas tabulas josla pēc TWS |
| **Sasvēruma novirze** | |sasvērums| − mērķis (zaļš ≤ 2°, dzeltens ≤ 5°, oranžs > 5°) |
| **Stabilitāte** | σ(|sasvērums|) 30 s → 10 posmi |
| **Trima pieraksta vidējie** | TWS, TWA, BSP, sniegums, sasvērums ±σ pēdējās 60 s |

### 4.10 Analīze pēc braucieniem
Visām analīzēm lieto **vienmērīgus punktus**: B&G dati, kalibrācija pārrēķināta no neapstrādātajiem, BSP > 1 kn, kurss ±8° 10 s pirms un pēc.

| Analīze | Aprēķins |
|---|---|
| **Brauciena atskaite** | Posmi pēc notikumiem šāviens/zīme/finišs; augšvējš |TWA| < 70°, aizvējš > 110°; TWS un TWD svārstības p10–p90 |
| **Savas polāras** | TWS josla ±1 kn (no 20 kn ±2), TWA rinda ±6°; šūnā p90 no BSP/polāra %, kreisē/pa vējam VMG %; ≥ 30 punkti |
| **Kalibrācijas pārbaude** | Pretējo halžu posmi ≥ 45 s, starp tiem ≤ 5 min: AWA asimetrija/2 → AWA nobīde; TWD lēciens/2 × (dTWA/dAWA)⁻¹ → upwash; TWS starpība → sasvēruma korekcija; SOG/BSP mediāna → BSP koeficients |
| **Mērķi pa joslām** | TWA mediāna pret mērķi (< 2° = mērķī); VMG % mediāna; savs optimums — parabolas VMG%(TWA) virsotne, ja ieliekta un p10–p90 robežās, plašums ≥ 8° |
| **Mērķa sasvērums** | Augšvējš, katrai ierigošanas joslai VMG % pret polāru pie punkta TWS; parabolas VMG%(sasvērums) virsotne (plašums ≥ 4°) vai labākā 2° josla |
| **Buru izvēle** | Katrā buru tabulas šūnā katrai burai mediāna (sniegums vai VMG %), ≥ 20 punkti; ieteikums, ja starpība ≥ 2 % |
| **Implied wind** | Katram punktam TWS, pie kura polāra ātrums pie braukta |TWA| = BSP (meklē ar 0,1 kn soli polāras TWS robežās); mediānas pa kursiem (↑ |TWA| ≤ mērķis + 12°, ↓ ≥ pagrieziena leņķis − 25°, → pārējie, ≥ 20 punkti) un minūtes grafiks. Vienāda starpība visos kursos → vēja mērītājs vai optimistisks polārs; atšķirīga → sniegums vai TWA kalibrācija |
| **Layline precizitāte** | (a) Vienmērīgi augšvēja punkti, SOG > 2: kļūda = |COG − TWD| − (ORC TWA + dreifa iestatījums); stūrēšana = |HDG − TWD| − ORC TWA; dreifs = |COG − TWD| − |HDG − TWD|; mediānas pa halzēm (≥ 30); ieteiktais dreifs = abu halžu vidējais (šķērsstraume izlīdzinās). (b) Katram notikumam "zīme": layline halze = pēdējā, pēc kuras halss ≥ 90 s (vēlākās = papildu halzes); halsa COG — vektoru vidējais pirmajās 2/3 no +15 s, ne tuvāk par 60 m zīmei; nobīde = zīmes attālums no šīs līnijas (+ aizvējā = pārsniegts, − pietrūka); lietotnes kļūda = nobīde(faktiskais COG) − nobīde(TWD ± (ORC TWA + dreifs)). Zīmes vieta no notikuma (no `.14`), vecākiem — trases pagrieziena punkts ±90 s |

### 4.11 Zaudējumu bilance
- **Posma ass:** kreisējumā vidējais TWD, pa vējam TWD + 180°, sānvējā posma virziens; bez zīmju notikumiem — pēc katras sekundes TWA.
- **Mērķis Vt:** polāras VMG (sānvējā ātrums pie posma TWA) pie posma vidējā TWS.
- **Katra sekunde:** iztrūkums Vt − p (p — SOG projekcija uz asi) sadalās bez atlikuma:
  - vējš = Vt − Vo (Vo — labākais polāras VMC jebkurā halzē pie esošā TWS un TWD);
  - nepareizā halze = Vo − Vk (Vk — labākais šajā halzē);
  - leņķis = Vk − polāras ātrums pie braukta TWA (uz asi);
  - ātrums = polāras ātrums − BSP (uz asi);
  - dreifs = BSP − SOG (uz asi).
- **Sekundes:** Σ iztrūkums · dt / Vt. Ideālais laiks = faktiskais − Σ.
- **Manevri un zīmes:** logs −10…+30 s ap pagrieziena vidu (zīmei −20…+30 s, halze pie zīmes ieskaitīta zīmē); manevram pieskaita tikai daļu virs vidējā 20 s pirms un pēc.
- **Starts:** attālums aiz līnijas šāvienā / Vt.
- **Izmērītais manevra zudums (tikai GPS):** progress pa kursu bisektrisi pret vidējo progresu 20 s pirms un pēc; metri un sekundes; halze vai pagrieziens pēc TWA pirms manevra.

---

## 5. Taktiskie salīdzinājumi: veikt manevru vai ne

Lietotne nesaka "dari", bet salīdzina variantus pēc laika (līdz zīmei, līdz finišam vai labotajā laikā), ko rēķina no polārām, straumes, vēja un halzes zuduma. Lēmumu pieņem burātājs. Halzes zudums ir viens skaitlis visiem aprēķiniem; to vajag izmērīt (5.7), nevis pieņemt.

### 5.1 Halze vai turpināt (augšvējā) / pagrieziens vai turpināt (aizvējā)
Aprēķins katru sekundi sadala ceļu līdz zīmei divās daļās: **t1** šajā halzē un **t2** pēc manevra. Aizvējā tas pats, tikai ar pagrieziena leņķi un pa vējam VMG.

| Situācija | Ko lietotne parāda | Lēmums |
|---|---|---|
| t1 > 0, t2 > 0 | "Turpini šajā halzē. Halze pie layline." un laiks līdz layline | Manevru veic pie layline. Agrāks manevrs nemainīgā vējā laiku nedod, tikai lieku halzes zudumu, ja vēlāk vajag vēl vienu |
| t2 < 0 (uz layline vai pāri) | "Esi uz layline — zīmi sasniegsi šajā halzē." | Manevru neveikt. Ja t2 < −15 s: "Layline pārbraukts" — laiks jau zaudēts |
| t1 < 0 (aiz pretējās layline) | "Aiz pretējās layline — halze tūlīt." (sarkans) | Manevrs tūlīt: katra sekunde šajā halzē ir zaudēta |
| Sānvējš | "Burā taisni uz zīmi, kurss caur ūdeni …" | Manevrs nav vajadzīgs; kurss koriģēts pret straumi |

Laika salīdzinājums: **ar manevru** = t1 + t2 + halzes zudums; **bez** = t1 (ja zīme sasniedzama). Tāpēc īss posms otrā halzē "gandrīz pie zīmes" maksā vairāk par savu ceļu.

### 5.2 Vēja maiņas — halzēt uz kritumu
| Signāls | Avots | Lēmums |
|---|---|---|
| **Kritums** (josla "Vēja maiņa" negatīva) | Lift/header pret iemācīto halzes kursu | Svārstīgā vējā halzē, kad kritums > puse no svārstībām un ieguvums (kritums × laiks līdz nākamajai maiņai) > halzes zudums |
| **Pacēlums** | — | Turpini: šī halze ved tuvāk zīmei |
| **"Labā/Kreisā halze pacelta ±X°"** (Vējš) | Fāze pret tendenci | Brauc pacelto halzi; ja esi otrā, apsver halzi |
| **"Maiņa atpakaļ pēc ~N min"** | Svārstību periods | Ja maiņa atpakaļ gaidāma ātrāk, nekā atmaksātos halzes zudums, pagaidi |
| **"Vējš griežas pa labi/kreisi → izdevīga … puse"** | Pastāvīgā maiņa | Ej uz to pusi, uz kuru vējš griežas, arī ja tagad tā halze ir sliktāka |
| **TWD maiņa ≥ ±10°** (statusa josla) | Ātrais pret 5 min vidējo | Pārrēķini layline un izdevīgo distances sānu |

Pēc brauciena zaudējumu bilances rinda **"Nepareizā halze (kritumos)"** parāda, cik sekunžu maksāja braukšana nokritušajā halzē; rinda **"Vējš"** ar "−" — cik maiņas piedāvāja.

### 5.3 Starts
| Jautājums | Rādītājs | Lēmums |
|---|---|---|
| Kurš gals? | "▲ N m" pie PIN vai RC | Izdevīgajā galā, ja ieguvums (m) lielāks par drūzmas risku |
| Kad sākt braukt? | TTB un LED | Zils — dedzini laiku; dzeltens — sāc braukt; oranžs — kavējies |
| Vai būsi pāri? | "Pie starta … m PĀRI" (sarkans) | Palēnini vai brauc paralēli līnijai |
| Vai būsi par tālu? | "Pie starta … m aiz" | Paātrini vai brauc taisnāk uz līniju |
| OCS | Sarkans taimeris, mirgojoši LED | Atgriezies (I/Z/U/melnais karogs nosaka, kā) |

Pēc brauciena: zaudējumu bilances rinda **"Starts"** = attālums aiz līnijas šāvienā sekundēs.

### 5.4 Vārti un finišs
- **Vārti:** laiks līdz abām vārtu zīmēm (ar manevriem un straumi) → mērķē uz ātrāko ("4p"/"4s").
- **Finišs:** mērķē uz tuvāko līnijas punktu; layline rēķināts uz to.

### 5.5 Konkurenti un ORC labotais laiks
| Rādītājs | Lēmums |
|---|---|
| Rezerve s/NM liela (piem. > 20 s/NM) | Vari atļauties drošāku taktiku un manevrus; katrs manevrs maksā ~halzes zudumu no rezerves |
| Jāatgūst N s/NM | Tik daudz jāiegūst uz katru atlikušo jūdzi: ja tas pārsniedz to, ko dod ātrums (dažas s/NM), vajag vēju vai pusi — risks |
| Labotā starpība + un tendence ▲ | Tu priekšā pēc ORC un iegūsti: sedz konkurentu, neriskē |
| Labotā starpība + bet tendence ▼ | Konkurents tuvojas: sedz viņa pusi, ja viņš ir otrā pusē, apsver halzi uz viņu |
| Labotā starpība − | Jāiegūst: meklē citu vēju vai pusi (riskantāka stratēģija) |
| Uz ūdens priekšā, labotajā aizmugurē | Lielākai (ātrākai) jahtai priekšā nepietiek: vajag tik, cik prasa koeficientu starpība |
| Vērtēšanas metode | **ToT:** rezerve sekundēs aug ar brauciena ilgumu — lēnā vējā katrs aizkavējums maksā proporcionāli ToT; **ToD:** starpība fiksēta s/NM, nav atkarīga no vēja; **PCS:** koeficients izriet no brauciena "scoring wind" (pēc uzvarētāja laika), tāpēc rezerve mainās līdzi vējam — lietotne to pārrēķina skaitliski. Metodi ņem no sacensību instrukcijas kartītē "Sacensības" |
| Konkurenta sertifikāts | Ja ⚠ "izdots pēc sacensību sākuma" vai "sarakstā cits", labotā starpība var būt nepareiza par minūtēm (Gulf of Riga 2026: Blue Jade +282 s, World of Love −614 s) — pirms starta pārbaudi |

### 5.6 Buras maiņa
| Rādītājs | Lēmums |
|---|---|
| "Ieteicams …" un dzeltena ⛵ poga (≥ 15 s) | Pēc tabulas šajā TWS un TWA labāka cita bura. Maini, ja apstākļi saglabāsies ilgāk, nekā maksā maiņa |
| Īss posms līdz zīmei | Bieži izdevīgāk palikt ar esošo buru, nekā mainīt divreiz |

Pēc braucieniem **"Buru izvēle no datiem"** parāda, kurā šūnā katra bura tiešām bija ātrāka, un tabulu var labot.

### 5.7 Manevra cena
- Zaudējumu bilances manevru tabula katrai halzei un pagriezienam dod **izmērīto zudumu** (s un m) un vidējo.
- Poga "Lietot N s kā halzes zudumu" ieliek to visos 5.1–5.2 aprēķinos (layline laiks, TTL). Mazāks zudums = vairāk halžu atmaksājas.

### 5.8 Halze uz layline: par agru vai par vēlu
Lietotnes layline balstās uz ORC mērķa TWA + dreifa iestatījumu + straumi. Pēc brauciena "Layline precizitāte" parāda, cik tas atbilda realitātei.

| Rezultāts | Nozīme | Lēmums nākamreiz |
|---|---|---|
| "Faktiski" + (pārsniegts) | Halzēji par vēlu, lieks ceļš | Halzē agrāk; ja lietotnes kļūda arī +, lietotne ir piesardzīga — vari uzticēties tās layline |
| "Faktiski" − un +H | Halzēji par agru, vajadzēja papildu halzes | Atstāj rezervi: halzē dažus garumus pēc layline, īpaši tālu no zīmes (1° kļūda pie 500 m ≈ 9 m) |
| "Lietotne" − (solīja asāku kursu) | Laiva brauc platāk nekā polārs + dreifs | Spied "Lietot dreifu N°" vai pārbaudi stūrēšanu (kolonna "Stūrēšana") |
| Dreifs atšķiras starp halzēm | Šķērsstraume | Straumi ievadi vai ļauj to mērīt (B&G BSP + HDG) |

**Ar manevru vai bez, tuvu zīmei:** ja layline ir neskaidrs (vējš svārstās, straume), drošāk pārsniegt par dažiem metriem, nekā pietrūkt: divas papildu halzes maksā 2 × halzes zudums, bet neliels pārsniegums — sekundes.

### 5.9 Implied wind — kur meklēt ātrumu
| Rezultāts | Nozīme | Lēmums |
|---|---|---|
| Iztrūkums līdzīgs visos kursos | Vēja mērītājs rāda par daudz vai polārs optimistisks | Neliec spiedienu uz komandu; salīdzini TWS ar meteostaciju, pārbaudi masta augstumu un TWS koeficientu |
| Viens kurss vājāks (piem. augšvējš −1,5 kn) | Sniegums vai TWA kalibrācija šajā kursā | Trima darbs šim kursam; pārbaudi "Kalibrācijas pārbaudi" (upwash) |
| Iztrūkums aug ar vēju | Laiva vai komanda neiztur stiprāku vēju | Ierigošanas tabula stiprām joslām, sasvēruma mērķis |

### 5.10 Trims un leņķis (nav manevrs, bet lēmums)
- **Sasvērums "par daudz"** → atlaid trimu vai pievelc bakštāgu, sēdi uz borta; **"par maz"** → vairāk jaudas.
- Pēc katras izmaiņas skaties **BSP bultu**: ↑ = izmaiņa palīdz.
- **Stūrēšanas norāde** un josla "TWA pret mērķi": aizvējā "DZIĻĀK" / "AUGSTĀK" līdz mērķa leņķim.
- Pēc braucieniem "Mērķi pa vēja joslām" un "Mērķa sasvērums" parāda, vai mērķi atbilst savai laivai; pirms mērķa maiņas pārbauda kalibrāciju.

---

## 6. Ierobežojumi un kas nav pārbaudīts
- **Nemodelē:** vēja maiņu nākotnē (izņemot svārstību perioda novērtējumu), brāzmas, citu laivu aizēnojumu un satiksmi, noteikumu situācijas.
- **ORC labotā starpība tiešraidē** ir novērtējums (konkurenta atlikušo laiku rēķina ar tavu polāru un koeficientu attiecību). Alternatīvā ORC metode (vietas tikai pēc scoring wind, 402.10) nav ieviesta.
- **Buru tabulas noklusējums** ir pieņēmums: ORC nepublicē polāru katrai burai.
- **Halzes zudums** ir viens skaitlis halzēm un pagriezieniem.
- **Pārbaudīts tikai ar simulāciju un sintētiskiem datiem:** kalibrācija, savas polāras, zaudējumu bilance, mērķi, sasvērums, buru izvēle, implied wind, layline precizitāte, prasītais laiks pret konkurentu.
- **Pārbaudīts pret publicētiem rezultātiem:** ORC ToT All Purpose — Gulf of Riga Regatta 2026, ORC Cruisers I, braucieni 29.06 Rīga–Rīga un 01.07 Kihnu–Pērnava (Manage2Sail): novirze 0,4 s, vietas sakrīt. ToD, Triple Number un PCS pret oficiāliem protokoliem vēl nav pārbaudīti (tikai sintētiski).
- **Sertifikāti sezonā mainās.** Bez sacensību kartītes lietotne lieto pašreizējos sertifikātus; pagātnes regatēm tie var neatbilst (iebūvētajā sarakstā Blue Jade un World of Love jau ir jaunāki nekā Gulf of Riga 2026).
- **Protokolu ielīmē ar roku** (lietotne rezultātus no interneta neielādē). Manage2Sail jāizvēlas konkrēts brauciens, nevis kopvērtējums.
- **Layline prognozē pēc brauciena nav straumes** (mērītā straume netiek ierakstīta); zīmes vieta ierakstā ir tikai no versijas `.14`.
- **Analīzēm vajag B&G datus** (TWS, TWA, BSP); bez tiem darbojas tikai GPS daļa (starts, manevru zudums, karte).
