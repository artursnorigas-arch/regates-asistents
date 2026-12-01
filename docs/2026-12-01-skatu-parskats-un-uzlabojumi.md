# Regates asistents: skatu pārskats un uzlabojumu priekšlikumi

Stāvoklis 2026-12-01, versija `2026-10-25.7` plus neizlaists labojums "Jahtas GPS". Pārbaudīts pārlūkā telefona (375×812) un planšetes (1024×768) izmērā, Free un Pro režīmā, ar simulāciju un parauga distanci. Konsolē kļūdu nav.

Uzlabojumi netiek ieviesti bez saskaņošanas. Katram ir numurs, lai var atbildēt, piemēram, "1, 3, 6".

## 1. Skatu apraksts

### Statusa josla (visām cilnēm)
GPS avots (GPS ar precizitāti / Jahtas GPS / SIM / kļūda), SOG, BSP, COG, TWD. Ja pozīcija nav aktuāla, sarkans brīdinājums.

### Ekrāns: instrumentu skati
Melns pilnekrāna panelis ar lieliem cipariem, skatu cilnes augšā, pilnekrāna poga ⤢. Dienas režīms (melns uz balta) iestatījumos.

| Skats | Ko rāda | Režīms |
|---|---|---|
| **Starts** | Pirms starta: taimeris, attālums līdz līnijai, favorizētais gals (josla PIN–RC), pogas PIN / SĀKT (pēc tam SINHR.) / RC. Zemāk komitejas signāli (AP, X, 1. aizst., Apturēt) un laika korekcija ±1 min. Pēc starta: COG, SOG, vēja maiņa. | Free |
| **Stūre** | Kompasa aplis ar laivu, vēja virzienu, mērķa TWA sektoriem, laylines, zīmi un straumi; apakšā BSP, TWA (pret mērķi), mērķa BSP un %. Augšā "Uz zīmi · attālums · layline laiks", TWD un TWS. | Free (pilnībā ar Pro) |
| **Ātrums** | Sniegums pret ORC %, BSP ar ORC mērķi pie pašreizējā TWA/TWS, josla "TWA pret mērķi" (augstāk/zemāk). Free: SOG un laiks distancē. | Pro: ORC |
| **Zīme** | Laiks līdz layline vai zīmei, ceļš līdz zīmei, josla "Sniegums" (lēnāk/ātrāk). Redzams tikai ar distanci. | Pro: distance |
| **Savs** | Divi brīvi izvēlami rādītāji un josla (no ~25 rādītājiem). Noklusējums: SOG, COG, vēja maiņa. | Free |

### Distance (Pro)
Posms (1/4, uz zīmi, augšvējš/sānvējš), zīmju secības pogas, ieteikums ("Turpini šajā halzē. Halze pie layline."), līdz layline un zīmei, attālums, peilējums, VMC, ceļš, mērķa TWA un BSP, TWS ar ±, sniegums, halze, vēja maiņa, līdz finišam. Karte ar distanci. Zemāk distances veidnes (vējš–aizvējš, trapece, trijstūris, brīva) un zīmju saraksts ar koordinātām.

### AIS (Pro)
Karte ar savu laivu un AIS mērķiem, izvēle līdz 3 konkurentiem (laika starpība, tendence, ātrums, kurss).

### Braucieni
Ieraksts (automātiski ar starta signālu vai ar roku), STOP un saglabāt, saglabāto braucienu saraksts ar karti (krāsa pēc ātruma, halzes) un eksportu uz CSV, JSON un GPX.

### Iestatījumi
Licence (Free/Pro, izstrādes režīms), starta procedūra (5-4-1-0 / 3-2-1-0, klašu skaits, sagatavošanās karogs, halzes zudums, signāli), vējš (TWD, avots), ORC polāras (tabula, ielīmēšana, laylines avots, TWS, dreifs, straume, TWS koeficients), starta līnijas koordinātas, telefona nostiprināšana (novietojums, nulle, kompass), ekrāns (dienas režīms, "Savs" rādītāji), Signal K, simulācija un dati.

## 2. Novērojumi

- **Ieraksts nesaglabā instrumentu datus.** Punktā ir pozīcija, SOG, COG, vēja maiņa, TWD, halze, sasvērums, garensvēre un kompass, bet nav BSP, AWS/AWA, TWS/TWA, kursa pēc kompasa, snieguma % un mērķa BSP. Bez tiem nevar uzbūvēt savas polāras vai analizēt braucienu.
- **"Līdz līnijai −174"**: zīmes nozīme nav skaidra bez paskaidrojuma (pirms līnijas vai pāri?).
- **TWA "42°L"**: "L" var lasīt gan kā "labais", gan kā angļu "left" (kreisais).
- **Statusa josla telefonā lūzt divās rindās** (TWD un "SIMULĀCIJA" pāriet otrā rindā).
- **Planšetē ainavā** instrumentu panelis ir šaura kolonna ekrāna vidū; liela daļa ekrāna netiek izmantota.
- **AIS karte** nav centrēta uz savu laivu ("Es" stūrī).
- **Braucieni**: ir tikai karte un eksports; nav grafiku un kopsavilkuma.
- **Bez interneta**: GitHub Pages versijai nav Service Worker, tātad bez tīkla tā var neatvērties, ja pārlūks to izmetis no kešatmiņas.
- **Iestatījumi ir piesaistīti adresei**: github.io un 10.10.10.1 (ESP32) versijām ir atsevišķi iestatījumi, polāras un braucieni; nav eksporta un importa.
- **ESP32 versija ir `http://`**: telefona GPS un, iespējams, kustības sensori iOS tur nestrādā; pozīcija nāk no jahtas GPS (labojums "Jahtas GPS", vēl nav izlaists).

## 3. Uzlabojumu priekšlikumi

Apjoms: **S** = dažas stundas, **M** = diena, **L** = vairākas dienas.

### A. Labojumi un skaidrība
1. **Ierakstīt instrumentu datus** (BSP, AWS, AWA, TWS, TWA, kurss, sniegums %, mērķa BSP, datu avots) CSV/JSON/ierakstā. Pamats 7. un 8. punktam. **S**
2. **"Līdz līnijai" skaidri:** "174 m līdz līnijai" / "PĀRI LĪNIJAI 12 m" ar sarkanu krāsu pirms starta signāla. **S**
3. **Borta apzīmējums:** TWA ar "Lb"/"Kr" vai krāsu (labais borts zaļš, kreisais sarkans), vienādi visos skatos. **S**
4. **Kompaktāka statusa josla telefonā** (vienā rindā). **S**
5. **Izlaist "Jahtas GPS"** un, ja lapa atvērta no 10.10.10.1, automātiski ieslēgt Signal K ar pareizo adresi. **S**

### B. Planšete
6. **Planšetes izkārtojums:** ainavā 2–3 instrumentu skati blakus (piemēram, Stūre + Ātrums + Zīme), portretā lielāki cipari. **M**

### C. Atgriezeniskā saite par gaitu un regulāciju
7. **Savas polāras no ierakstiem:** TWS × TWA šūnas, 90. procentile, bez manevriem; izvēle ORC / Savas / Jaukts. **M–L** (vajag 1. un datus no braucieniem)
8. **Brauciena atskats** cilnē Braucieni: % no polāras, BSP, TWS, sasvērums laikā; posmu un manevru tabula (zaudētie metri, laiks līdz mērķa ātrumam). **M**
9. **Regulācijas žurnāls:** ātrās pogas braucot (ahterštāgs, foka ratiņš, buras, komandas novietojums), kas tiek saglabātas ierakstā. **M**
10. **Balss paziņojumi:** starta atskaite, ik pēc N sekundēm "95 procenti", vēja maiņas brīdinājums. **S–M**
11. **Sasvēruma rādītājs un mērķis** Stūre vai Ātrums skatā (no telefona vai NMEA 2000). **S**

### D. Uzticamība un dati
12. **Darbs bez interneta** GitHub versijai (Service Worker). **S**
13. **Iestatījumu, polāru un distances eksports/imports**, lai pārnestu starp ierīcēm un starp github.io un ESP32 versiju. **S**
14. **AIS karte** centrēta uz savu laivu, mērogs automātiski. **S**

### E. Lēmums 2026-12-01: bez Free/Pro
15. **Atsevišķa Free un Pro režīma vairs nav.** Visas funkcijas pieejamas vienmēr. Iestatījumos licences izvēles vietā ir funkciju saraksts ar slēdžiem (ORC polāras, distance un laylines, Signal K instrumenti, AIS, …), ar ko lietotājs pats izslēdz nevajadzīgo; pēc noklusējuma viss ieslēgts. Pazūd "Pro" uzraksti, "Ieslēgt Pro" pogas un "Pro klucītis" ekrāni. **S**

### Ieteicamā secība
1 → 5 → 2 → 3 → 4 (viena izlaišana ar labojumiem), tad 6, tad 8 un 7, kad būs braucienu dati ar instrumentiem.
