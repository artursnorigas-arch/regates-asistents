# Regates asistents — projekta apraksts

Stāvoklis 2026-10-31. Apkopots no repozitorija, `../ra-dati/`, izlaišanas prasmes un sarunām Claude Code. Atjaunini, kad mainās uzbūve vai plāni.

## Kas tas ir
Burāšanas regates asistents telefonam un planšetei (pārlūkā, iOS un Android lietotnē), ko izstrādā un lieto komanda uz **Gabriel LAT-3** (ORC Club 2026, sert. Nr. 040/26). Darbojas bez interneta; dati glabājas tikai ierīcē.

- Publicēts: https://artursnorigas-arch.github.io/regates-asistents/ (GitHub Pages, zars `main`)
- Repozitorijs: `artursnorigas-arch/regates-asistents`
- Artefakts claude.ai: "Regates asistents" — https://claude.ai/artifact/WAnAidDUNYe5jjmh3iKJBt
- Pašreizējā versija: `2026-12-03.6` (`APP_VER` kodā un `version.json`)
- Android APK: GitHub Release `android-latest` (testa versija planšetei)

## Faili
| Ceļš | Saturs |
|---|---|
| `index.html` | **Visa lietotne vienā failā** (~1400 rindu, HTML+CSS+JS, bez bibliotēkām). Tas ir "telefona fails": pirmkods ietīts `<!doctype>` skeletā. |
| `version.json` | `{"v","note"}` — lietotne to nolasa un rāda zilo joslu "Jauna versija" ar pogu Atjaunināt. |
| `mobile/` | Capacitor 8 čaula iOS un Android (`appId` `lv.regatesasistents.test`; spraudņi filesystem, share). `npm run sync` iekopē `../index.html` uz `www/` un sinhronizē. `ios/App/build/` ir būvējuma artefakti — nelabot ar roku. |
| `.github/workflows/android.yml` | Pēc push uz `main` (ja mainīts `index.html` vai `mobile/`) būvē debug APK un publicē to kā Release `android-latest`. |
| `../ra-dati/` | Braucienu dati: `IndexedDB.sqlite3` (izvilkta no ierīces), `dec.py` (dekodē IndexedDB ierakstus uz `sess.json`), `brauciens-*.csv`. Pagaidām divi īsi testa ieraksti no 2026-10-25. |

## Lietotnes uzbūve (`index.html`)
- **Cilnes:** Ekrāns · Distance · AIS · Braucieni · Iestatījumi.
- **Ekrāna skati:** starta skats (taimeris, līdz līnijai, rezerve, favorizētais gals, starta temps) un brauciena skati (Starts/Stūre u.c.) ar konfigurējamiem rādītājiem (`METRICS`, `BARS`).
- **Funkcijas (`MODS`, `has(m)`):** Free/Pro dalījuma nav (lēmums 2026-12-01). `core` darbojas vienmēr; `orc` (polāras, mērķa ātrums, sniegums), `course` (distance, laylines, zīmju apņemšana, laiks līdz finišam), `instr` (Signal K), `ais` ir ieslēgtas pēc noklusējuma, lietotājs tās var izslēgt iestatījumos (`S.off`).
- **Stāvoklis:** `S` (iestatījumi, zīmes, polāras, halzes) → `localStorage["regate-v1"]`. Braucieni → IndexedDB `regate`, store `sess` (`{id,start,end,status,boat,course,pts[],ev}`).
- **Avoti:** telefona GPS (Geolocation), kustības sensori (sasvērums, garensvēre, kompass ar "Nulle" kalibrāciju; ķeksis "Telefons nostiprināts"), Signal K WebSocket (noklusējums `ws://10.10.10.1:3000/signalk/v1/stream`): SOG/COG, STW, heading, AWA/AWS, TWS/TWA. Wake Lock, vibrācija, skaņas signāli (AudioContext). No `.6`: pilnekrāna režīms, GPS brīdinājums, manevra noteikšana.
- **Starta procedūra:** 5/4 min, SINHR., PIN/RC fiksēšana vai koordinātas. Komitejas signālu pogas (AP, X, 1. aizstāšana) un ±1 min korekcija izņemtas `2026-12-01.3` (tās der tiesnešiem, ne komandai).
- **Darbību logs:** pieskāriens instrumentu panelim (ne pogai, ne vilkšana) atver logu: ↺ Jauns starts, STOP un saglabāt ierakstu (abi ar apstiprinājumu), pilnekrāns, dienas režīms. Aizveras pēc 10 s. Ieraksta laiks redzams cilņu rindā (● 1:18). Pēc starta panelī pogu nav.
- **Vējš:** TWD no halžu kursiem vai instrumentiem; vēja maiņa (lift/header) pret atskaites kursu; straumes novērtējums.
- **Vējš no instrumentiem:** šķietamais vējš (AWA/AWS) nāk no masta sensora; patieso (TWA/TWS) lietotne rēķina pati no AWA/AWS un BSP (pret ūdeni), TWD = kompasa kurss + TWA.
- **Straume (`curNow()`):** mērīta = GPS ātruma vektors (SOG/COG) − ūdens ātruma vektors (BSP pa kursu, augšvējā ar dreifu uz aizvēja pusi), vidējā ~1 min, pagriezienos izlaiž. Lieto pēc 30 s datu; citādi iestatījumos ievadītā. Slēdzis `S.curAuto`.
- **Statusa josla (no `.8`):** GPS avots, BSP, TWS, TWA (Lb zaļš / Kr sarkans), TWD ar maiņu 5° soļos (`twdShift5()`: ātrais TWD ~15 s pret 5 min vidējo; + = pa labi/veer, − = pa kreisi/back; ≥10° izcelts). SOG un COG noņemti (redzami skatos). TWD maiņa arī Stūre galvenē.
- **Krāsas instrumentu panelī:** sarkans/zaļš tikai bortam (Kr/Lb); sniegums % balts ≥95, dzeltens 85–95, oranžs <85; dzeltens = mērķi un norādes; zils = īstais vējš; violets = straume; pelēks = paraksti.
- **Trims (`2026-12-03.5`):** cilne Trims starp Ātrums un Zīme (`SCREENS[6]`, `SCR_ORDER=[0,1,5,2,6,3,4]`). `drawTrim()`: sniegums % (krāsas kā citur), BSP ar tendences bultu (`bspTrend()`: vid. pēdējās 5 s pret 12–20 s atpakaļ, slieksnis 0,08 kn), mērķis (polāras BSP, TWA/mērķa TWA), sasvēruma loks 0–35° ar mērķa joslu ±2° (zaļš ±2°, dzeltens ±5°, oranžs vairāk), stabilitātes josla (σ sasvērumam 30 s, 10 posmi). Sasvērums `heelNow()` no telefona (jānostiprina, "Nulle"); simulācijā sintētisks. Ierigošanas tabula `S.rig` (6 TWS joslas: mērķa sasvērums, vantis, bakštāgs, travelers, karietes, cits) Iestatījumos; pašreizējā josla redzama skata apakšā. Trima žurnāls `S.trimLog`: poga "✎ Pierakstīt trimu" saglabā iestatījumus + 60 s vidējos (TWS, TWA, BSP, sniegums, sasvērums ±σ) un notikumu `trims` ierakstā; cilnē Braucieni saraksts pa joslām, ★ labākais, "→ Tabulā" pārnes iestatījumus (un sasvērumu, ja sniegums ≥ 95 %). Mērķa sasvēruma noklusējumi ir minējums — jāprecizē ar saviem datiem.
- **Kalibrācija un analīze (`2026-12-03.6`):** polāra `EX_POLAR` pārbaudīta pret ORC datubāzes ierakstu (data.orc.org DownRMS LAT, sert. 040/26): sakrīt ±0,005 kn, izlabots halzes leņķis 12 kn 157,9→157,8. `S.cal` {bspK, awsK, awaOff, up, heel, mastH}; `calAW()` pieliek tos neapstrādātajiem Signal K datiem `skInst()` pirms patiesā vēja aprēķina (sasvere: x/cos φ no `navigation.attitude` roll; upwash atņem no |AWA| pilnībā līdz 30°, izzūd līdz 90°); `twsF()` = twsK·(10/h)^(1/7), ja sensora augstums h > 10,5 m. Sasvērums no B&G priekšroka pār telefonu (`heelNow`, ieraksts). Ierakstā papildus `rbsp/raws/rawa` (CSV `*_neapstr`), lai vecus braucienus pārrēķinātu ar jaunu kalibrāciju. Braucieni: „Kur zem ORC” (`ownPolar()`: vienmērīgi punkti ±8° 20 s logā, šūna = 90. procentile % pret ORC pa TWS×TWA + VMG rindas, ≥ 30 punkti) un „Kalibrācijas pārbaude” (`calCheck()`: blakus halžu pāri augšvējā ≥ 45 s → |AWA| asimetrija → AWA nobīde, TWD lēciens → upwash ar dAWA/dTWA, SOG/BSP mediāna → bspK). Pārbaudīts ar sintētisku braucienu (AWA +3°, upwash 4°, BSP −5 %): divās iterācijās atlikums ≈ 0.
- **No Sailmon (`2026-12-03.4`):** (1) attālums no līnijas šāviena brīdī — `startCalc().gun` = DTL + ātrums uz līniju × atlikušais laiks (rāda pēdējās 3 min starta panelī "Pie starta 12 m aiz / PĀRI" un apli prognozētajā vietā; rādītājs `gun` Savs skatam); šāviena brīdī ieraksta notikumu `šāviens` (DTL, SOG). (2) Brauciena atskaite `sessReport()` cilnē Braucieni: starts, pirmās minūtes SOG, brauciena laiks, posmu laiki (notikums `zīme` pie apņemšanas), labā/kreisā halze %, halžu skaits, sniegums (kopā, augšvējā, aizvējā), BSP, TWS diapazons, TWD svārstības. (3) Darbību logā "Zīmes — uzņem šeit": mērķa zīmes pārvietošana uz GPS vietu, jauna zīme (Z1, Z2… pirms finiša), finiša līnijas abi gali (izveido F, ja nav). (4) Automātisks ieraksts (`S.autoRec`, noklusējumā ieslēgts, ne simulācijā): sākas pēc 30 s > 2 kn, beidzas pēc 5 min < 0,8 kn (tikai automātiski sāktam ierakstam).
- **Starta skats `2026-12-03.3`:** izskats pārveidots tuvāk Vakaros: tumšs rāmis, 7 īsi LED centrā, info josla (procedūra, pulkstenis, GPS), violeti pelēks taimera bloks, gaišs LCD panelis ar melnām laivām un līniju (izdevīgais gals "▲ 14 m"), panelis redzams apakšējā trapeces izgriezumā; BSP/KN un HDG ar pasvītrojumu; DTL | TTB. TWD bulta un PIN/RC uzraksti noņemti.
- **Grafisks starta skats (`2026-12-03.2`, pēc Vakaros Atlas 2 parauga):** Starts cilnē līdz starta brīdim (pēc starta paliek COG/SOG skaitļi); izslēdzams Iestatījumi → Ekrāns (`S.startGfx`). Kanvas `drawStart()`: augšā 7 LED josla (zils = 5 s rezerves katrs, dzeltens < 5 s, oranžs = kavējies, sarkans mirgo = pāri līnijai; bez līnijas pēdējā minūtē pelēka taimera josla), taimera bloks ar pulksteni (OCS: sarkans fons), līnijas panelis (līnija horizontāli, PIN pa kreisi, RC ar karodziņu pa labi, kursa puse augšā, punktētas attāluma līnijas 10–1000 m soļos, sava laiva pildīta, AIS laivas kontūra, izdevīgais gals ar +m, TWD bulta), apakšā BSP/SOG un HDG, DTL (m no priekšgala) un TTB. `startCalc()`: TTL = attālums / ātrums uz līniju; ja nebrauc uz līniju — ≈ attālums / polāras augšvēja VMG + halzes zudums (`S.loss`), apzīmē "TTB ≈".
- **Vējš skats (`2026-12-03.1`):** cilne starp Stūre un Ātrums (`SCREENS[5]`, vilkšanas secība `SCR_ORDER`). TWD žurnāls `windLog` ik 5 s (TWD + TWS), glabā 60 min arī pēc pārlādes (`localStorage` `ra_wind`); manuālo TWD neieraksta. Grafiks: laiks uz leju (augšā tagad), TWD novirze pa kreisi/labi no vidējā; tendences līnija (dzeltena, raustīta) ar svārstību joslu; laukums pa labi no tendences zaļš (vējš pa labi → labā halze pacelta), pa kreisi sarkans (kreisā halze pacelta); labajā malā TWS līkne. `windTrend()`: lineārā regresija (pastāvīgā maiņa °/10 min) + atlikumu svārstību amplitūda (p10–p90) un periods (nulles šķērsojumi ar histerēzi); klase stabils / svārstīgs / pastāvīgs; tagadējā fāze un aptuvenais laiks līdz maiņai atpakaļ. Galvenē ieteikums ("Labā halze pacelta +6°", "Vējš griežas pa labi → izdevīga labā puse"). Periods iestatāms 10/20/30/60 min (`S.windWin`, noklusējums 20). Savs skatam rādītāji `wtrend` (Vēja tendence) un `wphase` (Pacelta halze). Vajag ≥3 min datu.
- **Stūre izkārtojums (no `.7`):** galvene 2 rindās (fonts ~4 % no platuma), apakšējos stūros dziļums un AWA·AWS; aplis tik liels, cik ietilpst starp tiem; visi apļa izmēri proporcionāli apļa rādiusam (`k=Ro/165`). Stūrēšanas norāde laivas korpusā zem priekšgala.
- **Stūre skats (`2026-12-01.4`):** rāmī kurss no kompasa (ja ir), COG kā punkts uz skalas; sarkanais/zaļais sektors pie priekšgala ±mērķa TWA (B&G stils, no `.5`; vēja marķieri tajā iekrīt, braucot augšvējā); "A" = šķietamais vējš; straume (violeta bulta ar kn, mērīta/ievadīta) laivas korpusā, AWA·AWS apakšējā labajā stūrī; apakšā mērķa TWA pēc režīma (augšvējš/aizvējš/šķērsvējš) un polāras BSP pie tagadējā TWA, lai % sakrīt. No `.5`: laiks līdz layline abām halzēm (Lb/Kr), stūrēšanas norāde "◀ 5°" / "✓ KURSĀ" (uz kursu uz zīmi vai mērķa TWA šajā halzē), COG trīsstūris, dziļums no Signal K `environment.depth.belowTransducer` ar sekla ūdens brīdinājumu (`S.depthMin`, noklusējums 3 m).
- **Eksports:** CSV (`laiks_utc,lat,lon,sog_kn,cog_deg,…,telefons_nostiprinats,bsp_kn,aws_kn,awa_deg,tws_kn,twa_deg,kurss_deg,sniegums_pct,polaras_bsp_kn,avots`), GPX, JSON. Instrumentu lauki ierakstā kopš `2026-12-01.1`.
- **Pozīcija:** telefona GPS; ja tā nav (piem., `http://` lapa iOS), no Signal K `navigation.position` ("Jahtas GPS"). No privātas `http://` adreses (ESP32/Pi) Signal K ieslēdzas automātiski uz tā paša hosta portu 3000.

## Izlaišana
Lieto prasmi `regates-asistents-izlaisana`. Galvenais: palielināt `APP_VER` (`GGGG-MM-DD.N`) → `node --check` skriptam → Playwright simulācijas tests 390×844 (Free un Pro) → artefakts → `index.html` + `version.json` → commit un push uz `main`. Sezonā (maijs–septembris) pirms nedēļas nogales tikai labojumi.

## Plāni un idejas (no 2026-10-31 sarunas)
Prioritāte:
1. **Savas polāras no ierakstiem** — šūnas TWS × TWA, 90. percentile, bez manevriem; režīmi ORC / Savas / Jaukts.
2. **Liels "% no polāras" skats** (rādītājs `perf` jau ir; vajag atsevišķu lielu skatu).
3. **Sasvērums pret vēju** — labākā sasvēre katrai šūnai, brīdinājums par pārtrimmēšanu (ierakstos sasvere jau ir).

Citas idejas: regulācijas žurnāls ar ātrajām pogām; "labākā zināmā regulācija" līdzīgos apstākļos; A/B tests; viļņu indekss no akselerometra; drifts (leeway); reakcija uz brāzmām; balss paziņojumi; manevru vērtējums; lomas komandā; ekrāni katram komandas loceklim; foto un balss piezīmes ar laiku; automātisks atskats pēc brauciena; salīdzinājums ar konkurentiem caur AIS.

Aparatūras virziens: Raspberry Pi kā Signal K serveris ar savu Wi-Fi, NMEA 0183/2000 multipleksers, ekrāns pie kajītes ieejas.

## Kas nav pieejams Claude Code sesijās
- claude.ai projekta "Regates asistents" Instructions, Context (4 faili, t.sk. `claude/regates-asistents.html`, `claude/README-projekts.md`), projekta karte un lēmumu žurnāls.
- Agrākās sarunas: "Gabriel NMEA 2000 datu pieslēgšana", "Burāšanas sniegumu rādītāji", "Burāšanas regates aprēķins".

Ja tur ir lēmumi vai dati, kas vajadzīgi kodam, pārnes tos uz šo failu vai `CLAUDE.md`.

## Atvērti jautājumi
- Izmaiņas tiek veiktas arī citur (versijas `.6`–`.7` nāca no citas vides). Pirms darba vienmēr `git pull`.
- Repozitorijā nav automātisko testu; simulācijas tests tiek rakstīts izlaišanas laikā.
- Prasme min `regates-asistents.html` (pirmkods bez skeleta), bet repozitorijā ir tikai ietītais `index.html`; labojot kodu, rediģē `index.html` tieši.
