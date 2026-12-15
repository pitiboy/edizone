# Háztáji baromfi-feldolgozó gépek – döntési kivonat

**Ellenőrzés dátuma: 2026-12-15.** A HTTP `Date` fejléc ezen a napon `Tue, 15 Dec 2026`. A kért 2025-12-15 bélyegző nem a lekérés napja. A gyártói géplista maga ezt írja: „Ezek nettó árak 2026.05.1-től.” A menü lábléce: „frissítve: 2026.05.1.”

A gyártó: Gál Ferenc, 9200 Mosonmagyaróvár, Tarcsai utca 22. Telefon: (96) 211-514, mobil: 06 30 929 6336, e-mail: info@csibekopaszto.hu. Forrás: https://www.csibekopaszto.hu/magyar/elerhetoseg.php

---

## 1. csibekopaszto.hu – elérhető lapok

A magyar keret a `magyar/index.html` frameset: `menu.php`, `fejlec.htm`, `start.htm`. A menü 2026.05.1-i.

### Termékadatot tartalmazó, lekért lapok (HTTP 200, nem CAPTCHA)

- **Géplista, nettó árak 2026.05.1-től:** https://www.csibekopaszto.hu/magyar/geplista.php
- **GÁL-60 félautomata tájékoztató** (kapacitás, ciklus, tömeg, részben törött ártábla): https://www.csibekopaszto.hu/magyar/taj60.php
- **GÁL-300 automata tájékoztató** (kapacitás, ciklus, tömeg, anyagmondat, kW, ár): https://www.csibekopaszto.hu/magyar/taj300.php
- **GÁL-300 VAR kábító használati utasítás** (230 V, 50 Hz, IP67; az ár csak a géplistán, 138 000 Ft nettó): https://www.csibekopaszto.hu/magyar/kabito.html
- **Német párhuzamos szöveg és ár** (Zink / INOX): https://www.csibekopaszto.hu/nemet/taj300.php és https://www.csibekopaszto.hu/nemet/geplista.php és https://www.csibekopaszto.hu/nemet/taj60.php
- **Angol párhuzamos szöveg és ár** (zinc / INOX, stainless steel): https://www.csibekopaszto.hu/angol/taj300.php és https://www.csibekopaszto.hu/angol/geplista.php
- **Szlovák GÁL-300 szöveg** (protikorózny oceľ): https://www.csibekopaszto.hu/slovak/taj300.php
- **Galéria fájllista** (gépnevek, videók, műszaki szám nélkül): https://www.csibekopaszto.hu/magyar/fajlok.htm
- **Vágóhíd-pályázat** (nincs számszerű spec): https://www.csibekopaszto.hu/magyar/vagohid.htm

### Elérhető, de spec nélküli lapok (HTTP 200)

- https://www.csibekopaszto.hu/ és https://www.csibekopaszto.hu/index.html (nyelvválasztó)
- https://www.csibekopaszto.hu/magyar/index.html (frameset)
- https://www.csibekopaszto.hu/magyar/menu.php
- https://www.csibekopaszto.hu/magyar/start.htm (csak a nyitókép)
- https://www.csibekopaszto.hu/magyar/celkituzes.htm
- https://www.csibekopaszto.hu/magyar/konyv.htm (csak kép)
- https://www.csibekopaszto.hu/magyar/kerdesek.htm
- https://www.csibekopaszto.hu/magyar/elerhetoseg.php
- https://www.csibekopaszto.hu/magyar/galeria.htm (frameset)
- https://www.csibekopaszto.hu/magyar/mutat.htm
- https://www.csibekopaszto.hu/magyar/fejlec.htm (második, böngészős kéréssel 200; az első kötegben BitNinja 403 volt)
- https://www.csibekopaszto.hu/nemet/index.html és https://www.csibekopaszto.hu/nemet/menu.php és https://www.csibekopaszto.hu/nemet/fejlec.htm és https://www.csibekopaszto.hu/nemet/konyv.htm és https://www.csibekopaszto.hu/nemet/galeria.htm
- https://www.csibekopaszto.hu/slovak/index.html és https://www.csibekopaszto.hu/slovak/menu.php és https://www.csibekopaszto.hu/slovak/start.htm és https://www.csibekopaszto.hu/slovak/fejlec.htm és https://www.csibekopaszto.hu/slovak/celkituzes.htm és https://www.csibekopaszto.hu/slovak/elerhetoseg.php és https://www.csibekopaszto.hu/slovak/galeria.htm
- https://www.csibekopaszto.hu/angol/start.htm és https://www.csibekopaszto.hu/angol/celkituzes.htm

Külön forrázó-, véreztető- vagy GÁL-100-adatlap nincs. A próbált `magyar/forrazo.php`, `forrazo.htm`, `verezteto.php`, `verezteto.htm`, `taj100.php`, `gal100.php`, `spec.php`, `muszaki.php`, `adatlap.php`, `prospektus.pdf`, `geplista.htm` útvonalak **HTTP 404**. A forrázó és a véreztető csak a géplista sora.

A `taj60.php` ártáblája törött: a pulykapucoló 400 V sorba a 259 Ft-os ujjár csúszott be, a 230 V pulykapucoló és a „GÁL-100 HERCULES (400V)” árüres. A döntéshez a `geplista.php` az érvényes árlista. A keresőben még látszó 139 800 / 149 800 / 189 900 Ft-os GÁL-60 számok **nem** a 2026-12-15-i élő HTML-ben vannak.

---

## 2. CAPTCHA és WAF

**BitNinja CAPTCHA** (`captcha.bitninja.io`, kb. 115 KB-os honeypot, HTTP 403, néhol HTTP 200-as testtel):

- https://csibekopaszto.hu/magyar/ könyvtárindex: a választest BitNinja honeypot, nem fájllista
- https://www.csibekopaszto.hu/angol/index.html
- https://www.csibekopaszto.hu/angol/menu.php
- https://www.csibekopaszto.hu/angol/taj60.php
- https://www.csibekopaszto.hu/nemet/start.htm
- https://www.csibekopaszto.hu/nemet/celkituzes.htm
- https://www.csibekopaszto.hu/nemet/kerdesek.htm
- https://www.csibekopaszto.hu/nemet/elerhetoseg.php
- https://www.csibekopaszto.hu/slovak/taj60.php
- https://www.csibekopaszto.hu/slovak/geplista.php
- `magyar/fejlec.htm` és `magyar/vagohid.htm` az első kérésre 403 CAPTCHA, ismételt böngészős kérésre 200 és valódi tartalom
- `nemet/kabito.html` és `slovak/kabito.html`: HTTP 404 (a magyar `kabito.html` él)

HEAD-kérésre 403 jött, tartalom nélkül, ezért nem tekinthetők terméklapnak: `magyar/arak.php`, `magyar/arlista.pdf`, `magyar/taj60.htm`.

**Jófogás és Vatera, curl:** minden kereső-URL **HTTP 202**, fejléc `x-amzn-waf-action: challenge`. A test AWS WAF JavaScript kihívás, nem hirdetéslista. Ez **nem HTTP 200**. A DuckDuckGo HTML kereső külön CAPTCHA-t adott („select all squares containing a duck”).

Egy böngésző osztályú olvasó a Jófogás és a Vatera keresőoldal szövegét visszaadta. Az egyedi hirdetés-permalinkek ebben a szövegben nem voltak benne, ezért egyetlen hirdetés-URL-t sem lehetett 200-ra tesztelni.

---

## 3. A kért gépek – minden közölt mező

Árak a géplistáról, **nettó Ft, 2026.05.1-től**. Bruttó árat, áfakulcsot és garanciát a gyártó **egyik lapon sem ír**. Dobátmérő, gép mérete, fűtő kW, víz felfűtési ideje és termosztát a GÁL-gépeknél, a forrázóknál és a véreztetőknél **nincs közölve**.

A géplista sorszámai kihagyják a 10., 12., 15., 16., 26., 35. és 46. sort.

### Véreztető, a 44 980 Ft-os tétel

A 44 980 Ft a **4. sor**: „véreztető (horganyzott, 2 liba + 2 csirke)”.

- Kapacitás: 2 liba + 2 csirke egyszerre a konzolon
- Ciklusidő: nincs
- Dobátmérő: nincs (nem dobos gép)
- Motor kW, fűtő kW, felfűtés, termosztát: nincs
- Anyag: horganyzott. A német lista ugyanitt „Verbluter (Zink)”, az angol „cutter cone (zinc)”. A saválló párja 64 980 Ft; németül „rostfrei”, angolul „stainless”
- Méret, tömeg, garancia: nincs
- Nettó: 44 980 Ft. Bruttó: nincs
- További véreztetők ugyanerről a lapról: 4 csirke horganyzott 34 980 / saválló 52 980; 2 pulyka horganyzott 54 980 / saválló 98 900; karusszel 12 csirkés 159 900. Anyag a karusszelnél nincs kiírva

### Forrázó inox 120 liter – 169 980 Ft

- 9. sor: „forrázó inox 120 liter”
- Kapacitás: csak a térfogat, 120 liter. Darabszám, ciklusidő, fűtő kW, felfűtési idő, termosztát, méret, tömeg, garancia: nincs
- Anyag: a magyar lista szerint inox. A német sor csak „Abbrüher 120 liter”, az angol „scalder 120liter”, anyag szó nélkül
- Nettó: 169 980 Ft. Bruttó: nincs

### Forrázó inox 180 liter – 239 800 Ft

- 11. sor: „forrázó inox 180 liter”
- Ugyanazok a hiányzó mezők, mint a 120 literesnél
- Nettó: 239 800 Ft. Bruttó: nincs

### GÁL-60, 230 V – 149 980 Ft

Forrás: https://www.csibekopaszto.hu/magyar/taj60.php és a géplista 14. sora. A 13. sor a 400 V-os: 144 800 Ft nettó.

- Kapacitás: óránként 60 csirke. Liba, kacsa, gyöngytyúk, fácán is; pulykához a tájékoztató a pulykapucoló változatot kéri. A pulykapucoló ára a géplistáról és a törött `taj60.php` táblából nem olvasható ki
- Ciklus: egy perc alatt egyszerre egy csirke, közben fogni kell (félautomata)
- Dobátmérő: nincs
- Motor kW: nincs. Csak a feszültség: 230 V, illetve a másik sor 400 V
- Fűtő kW, felfűtés, termosztát: nincs (nincs beépített forrázó)
- Anyag: a GÁL-60 során és a tájékoztatóban nincs kiírva
- Méret: nincs. „A gép személyautóval szállítható.”
- Tömeg: 41–45 kg (a családra írt tartomány, nem egy cikkszám mérlege)
- Garancia: nincs. Van gépvizsgálat a 6/1980. (III.) rendelet szerint és higiéniai minősítés. Utánvét lehetséges. Vásárláskor bemutatás Mosonmagyaróváron
- Nettó: 149 980 Ft. Bruttó: nincs

### GÁL-100 R1, 230 V, tűzihorganyzott – 149 980 Ft

- 17. sor, a gyártó írásmódjával: „GÁL-100 R1 kopasztógép ( 230 V Tüzihorg.)”
- Kapacitás, ciklus, dobátmérő, motor kW, fűtés, termosztát, méret, tömeg, garancia: nincs külön lap és nincs a sorban
- Anyag: a rövidítés „Tüzihorg.”, a 18. sor kiírja a „Tüzihorganyzott” szót. Ez a gyártó tűzihorganyzott (horganyzott) változata, nem az anticor sor
- A `taj60.php` még egy üres árú „GÁL-100 HERCULES (400V)” sort mutat. Ez nem azonos a géplista R1 230 V tételével
- Nettó: 149 980 Ft. Bruttó: nincs

### GÁL-300 alapgép, horganyzott, 230 V, 0,55 kW – 249 800 Ft

A 249 800 Ft a **19. sor**: „GÁL-300 alapgép (horganyzott) (230V, 0.55 KW)”. A 18. sor a 400 V-os „Tüzihorganyzott”: 239 800 Ft. Forrás: https://www.csibekopaszto.hu/magyar/taj300.php

- Kapacitás: óránként 300 csirke. Liba, kacsa, gyöngytyúk, fácán is. Pulykához a nagyobb gépet kérik
- Ciklus: egyszerre legfeljebb négy csirke, egy percen belül. Vízcsapra köthető, tollazás közben mossa a madarat
- Dobátmérő: nincs
- Motor: 0,55 kW, 230 V (a 400 V-os pár szintén 0,55 kW)
- Fűtő kW, felfűtés, termosztát: nincs
- Anyag: a 230 V-os sor szava „horganyzott”, a 400 V-osé „Tüzihorganyzott”. Németül mindkettő „Zink”, angolul „zinc”
- Méret: nincs. Személyautóval szállítható
- Tömeg: 61–110 kg (tartomány a méretváltozatokra, nem egy SKU)
- Garancia: nincs. Ugyanaz a gépvizsgálati és higiéniai mondat, mint a GÁL-60-nál
- Nettó: 249 800 Ft. Bruttó: nincs

### GÁL-300 alapgép, anticor, 230 V, 0,55 kW – 289 900 Ft

A 289 900 Ft a **21. sor**: „GÁL-300 alapgép (anticor) (230V, 0.55 KW)”. A 20. sor a 400 V-os anticor: 279 980 Ft.

- Kapacitás, ciklus, vízcsap, dobátmérő, fűtés, termosztát, méret, garancia: ugyanaz a tájékoztató, a hiányzó mezők ugyanúgy hiányoznak
- Motor: 0,55 kW, 230 V
- Anyag: a géplista szava „anticor”, a `taj300.php` ársora „antikor”. A jelentést a 4. pont írja
- Tömeg: a 61–110 kg-os tartomány a GÁL-300 családra vonatkozik, a két kivitelre külön mérleg nincs
- Nettó: 289 900 Ft. Bruttó: nincs

Ugyanerről a lapról, ha a döntés nagyobb madárra megy: GÁL-400 pulykapucoló anticor 400 V 0,75 kW 339 800; 230 V 0,75 kW 349 880; GÁL-600 GIGANT antikor 400 V 1,1 kW 549 800. Ezek ára nettó. Dobátmérő és méret ezekhez sincs.

---

## 4. Mit jelent ennél a gyártónál az „anticor”

A gyártó **nem ír egy mondatban** olyat, hogy „az anticor = rozsdamentes”. A magyar ársor és a három idegen nyelvű párja együtt olvasható.

A magyar `taj300.php` szövege:

> „Kétféle méretben és ezen belül kétféle kivitelben készül. Pulykák pucolásához célszerű a nagyobb gépet megrendelni. Egészségügyi és élelmiszer higiéniai szempontokból a rozsdamentes acéllemezből készült típus az ajánlott.”

Az angol `angol/taj300.php`:

> „The machine is produced in two sizes, and within it in two constructions. … Taking health and food-hygienic considerations into account the type made from stainless steel is advisable to be bought.”

A német `nemet/taj300.php`:

> „Die Maschine wird in zwei Größen und innerhalb dessen in zwei Ausstattungen angefertigt. … Aus gesundheitlichen und lebensmittelhygenischen Blickpunkten ist der Typ aus rostfreier Stahlplatte empfohlenswert.”

A szlovák `slovak/taj300.php`:

> „Vyhotovuje sa v dvojakom rozmere a v dvojakom prevedení. … Z pohľadu zdravotnej a potravinárskej hygieny ponúkame Vám typ vyrobený z protikorózneho oceľového materiálu.”

Az ársorok párosítása ugyanazon a két feszültségen és 0,55 kW-on:

- Magyar olcsóbb sor: „Tüzihorganyzott” / „horganyzott”. Német: „Zink”. Angol: „zinc”. Szlovák: „zin”
- Magyar drágább sor: „anticor” a géplistán (20–23. sor), „antikor” a `taj300.php` ársoraiban és a 24. GIGANT sorban. Német, angol és szlovák: „INOX”

Ebből a gyártói szövegekből az „anticor” / „antikor” ennél a cégnél a rozsdamentes (inox, rostfreier Stahl, stainless steel, protikorózny oceľ) kivitelt jelenti. A „Tüzihorganyzott” / „horganyzott” a cinkbevonatos, tűzihorganyzott acél. Ötvözetszám (1.4301, KO33, AISI 304) sehol nincs. A véreztetőnél a rozsdamentes szava nem „anticor”, hanem „saválló”.

A szlovák GÁL-300 lap eleje összecsúszott a GÁL-60 szövegével („egy perc alatt egy csirke, fogni kell”). A kapacitásra a magyar és a német/angol GÁL-300 lap a mérvadó: négy csirke, fogás nélkül, egy percen belül.

---

## 5. Alternatívák, élő oldalról, 2026-12-15

### Koliber

Baromfikopasztó vagy forrázó **nincs** a Koliber nevű, most elérhető oldalakon.

- https://koliber.hu/ vendéglátós burgergyártó (Koliber Food). HTTP 200. Kopasztógép nincs a kínálatban
- https://www.koliber24.pl/ lengyel háztartási kisgépbolt (robotgép, turmix). Kopasztógép nincs

### Kerbl – hengeres, nem dobos

A régi terméklap https://www.kerbl.com/de/produkt/rupfmaschine-94770 és a keresőben látott https://www.kerbl.com/de/product/rupfmaschine/168803/94770 **HTTP 404**.

Az élő 2026-os katalógusoldal HTTP 200: https://katalog.kerbl.com/de/hobbyfarming-2026/30/

- Cikkszám 70506, műanyag Rupfmaschine, 24 ujjas **henger** (nem 50–60 cm-es dob)
- Kb. 80 csirke/óra, 230 V, 50 Hz, munkamagasság 79 cm
- Katalógusár: 599,00 €, a gyártó német ajánlott fogyasztói ára, áfával. A katalógus szerint Made in Italy
- Fűtő, termosztát, dobátmérő: nincs, mert nem forrázós dobgép
- A https://www.stallbedarf24.de/kerbl-rupfmaschine curl-je HTTP 403, az ottani bolti árat ezért nem idézem

### Agro webshopok és 50–60 cm-es dobok

Ezek a szokásos, Kínában gyártott, EU-s webshopban forgalmazott dobkopasztók. A Wiesenfield az expondo saját márkája.

**Agrofortel, dob 50 cm, raktáron.** https://agrofortel.hu/dobos-baromfi-kopasztogep-50-cm-1500-w HTTP 200.

- Bruttó 195 453 Ft, áfa nélkül 153 900,00 Ft. A lap szerint raktáron. 30 napos legalacsonyabb ár: 195 453 Ft
- Motor 1500 W, 230 V, dob 50 cm, max. madár 8 kg, csomag 60×60×87 cm, rozsdamentes, tömlős tollelvezetés
- A műszaki tábla 98 gumis ujjat ír, egy kiemelő kártya 106 ujjat. A tábla a mérvadó, a két szám ellentmond
- Gép saját tömege, garancia, termosztát, felfűtés: a lapon nincs (forrázó nélkül árulják)

**Agrofortel AGF-P-60, kopasztó + forrázó.** https://agrofortel.hu/rangatozo-allomas-agf-p-60-rangatogep-fozokazan HTTP 200.

- Bruttó 297 089 Ft, áfa nélkül 233 928,35 Ft. Áthúzott 469 087 Ft. Készlet: „Várható érkezés: 03.16.” Év nincs a lapon
- Kopasztó 1500 W, a szöveg szerint 6–7 csirke/perc; forrázó 1800 W; 220 V; tömeg 90 kg; méret 1220×650×965 mm; dob 55 cm; forrázó kb. 100 liter; 185 ujj; max. madár 15 kg; rozsdamentes
- Termosztát és felfűtési idő: a kinyert szövegben nincs

**Gebotools WQ-50.** https://gebotools.hu/products/baromfi-forrazo-rozsdamentes-acelbol-1500w-teljesitmennyel-wq-50 HTTP 200. A cím „forrázó”, a leírás kopasztó, beépített fűtés nélkül.

- Akciós bruttó 131 572 Ft (áfa 27% a lap `data-vat-value` mezőjében), áfa nélkül 103 600 Ft, áthúzott 187 325 Ft. Schema.org: InStock
- 1500 W, 220 V, rozsdamentes, IP68, II. osztály. Ujjak: tartályban 11 rövid + 36 hosszú, talpon 50 hosszú. A leírás 30 s kopasztást és előtte 70 °C-os, legalább 30 s forrázást ír
- Méret a lapon: „61x61x91 mm”. Ez mm-ben valószínűtlen egy 15–20 kg-os madárra írt dobnál; a lap így írja, ezért nem írom át cm-re
- Terhelés: a szöveg eleje 15–20 kg és 3–4 madár, később 3–5 madár. Dobátmérő, garancia, termosztát: nincs

**Expondo / Wiesenfield, élő műszaki tábla.**

- 2 az 1-ben, dob 60 cm, cikkszám WIE-PPS-60, készleten, szállítás a lap szerint várhatóan december 21., hétfő: https://www.expondo.hu/wiesenfield-2-az-1-ben-szarnyas-kopaszto-gep-es-forrazo-gep-dob-60-cm-5-6-tyuk-percenkent-10280051 HTTP 200. Megjelenített ár 283 610 Ft, mellette 298 540 Ft. Dob 60 cm, tartály 55 l, max. vízhő 85 °C, rozsdamentes, felvett teljesítmény 3300 W, motor 1500 W, 230 V, 270 kg/óra, tartály 31×41×45 cm, kopasztó 5–6 tyúk/munkafolyamat, forrázó 3–5 tyúk/munkafolyamat, 184 gumiujj, gép 122×65×96 cm, 92,9 kg. Termosztát: a leírás szerint tartja a beállított hőfokot. Felfűtési idő és külön fűtő-kW: a táblában nincs
- 2 az 1-ben, dob 50 cm, WIE-PPS-50: https://www.expondo.hu/wiesenfield-2-az-1-ben-szarnyas-kopaszto-gep-es-forrazo-gep-dob-50-cm-2-3-tyuk-percenkent-10280049 HTTP 200. Megjelenített ár 250 540 Ft, mellette 263 730 Ft. **Elfogyott.** Dob 50 cm, tartály 55 l, 85 °C, rozsdamentes, 3300 W felvett / 1500 W motor, 230 V, 270 kg/óra, kopasztó 2–3 tyúk, forrázó 3–5 tyúk, 136 ujj, 102×55×96 cm, 80 kg
- Csak kopasztó, dob 60 cm, WI-PPM-60: https://www.expondo.hu/wiesenfield-kopasztogep-1-500-w-540-kg-ora-10280021 HTTP 200. Megjelenített ár 225 760 Ft. Dob 60 cm, menet 60 s, rozsdamentes, 1500 W, 230 V, 540 kg/óra, 6 db/futam, 181 ujj, 66×66×90,5 cm, 55,4 kg. Forrázó, fűtés, termosztát nincs
- Csak kopasztó, dob 55 cm, WI-PPM-55: https://www.expondo.hu/wiesenfield-kopasztogep-1500-w-360-kg-ora-10280020 HTTP 200. Megjelenített ár 234 620 Ft, mellette 260 690 Ft. Dob 55 cm, menet 60 s, rozsdamentes, 1500 W, 230 V, 360 kg/óra, 4 db/átjárás, 131 ujj, kábel 1 m, 61×61×90 cm, 52,2 kg

**GGM Gastro, magyar Ft-oldal.** A keresőben keringő 141 830 Ft / 128 936 Ft **nem** a 2026-12-15-i HTML ára.

- Dob 60 cm, 154 ujj, SKU GRMWX184: https://www.ggmgastro.com/hu-hu-huf/baromfikopaszto-gep-154-gumiujjal-dob-o-60-cm-grmwx184 HTTP 200. Megjelenített ár **178 148 Ft** (JSON-LD 178148.41). A HTML nem írja ki, hogy nettó vagy bruttó. Dob 600 mm, külső 670×670×950 mm, 1,50 kW, 230 V, 50 Hz, bruttó tömeg 77 kg, nettó tömeg 58,70 kg, rozsdamentes ház. A meta leírás „5–6 csirke percenként”, a törzsszöveg „óránként kb. 250 db”. A kettő nem ugyanaz. Az „átfutási idő kb. 101,00 d” szállítási sablonnak látszik, nem kopasztási ciklus
- Dob 55 cm, 142 ujj, SKU GRMWX136: https://www.ggmgastro.com/hu-hu-huf/baromfikopaszto-gep-142-gumiujjal-dob-o-55-cm-grmwx136 HTTP 200. Megjelenített ár **161 873 Ft**. Dob 550 mm, 570×570×950 mm, 1,50 kW, 230 V, bruttó 67 kg, nettó 53,10 kg. Meta: „3–4 csirke percenként”

**Tehno-MSS MS60, 50 cm.** https://tehno-mss.hu/products/ms60-baromfi-kopaszto-keszulek HTTP 200.

- Ár 170 000 Ft, összehasonlító 195 500 Ft. A shop adatában `availableForSale: false`, `quantityAvailable: 0`
- 1500 W, átmérő 50 cm, 157 ujj, rozsdamentes. Csomag a leírásban: magasság 92 cm, hossz 66 cm, szélesség 66 cm, súly 45 kg. Előforrázás 70 °C, 15–30 s, kopasztás 20–30 s. Beépített fűtés és termosztát nincs

**Gasztrocenter.** https://gasztrocenter.hu/termekek/baromfi-kopaszto-pucolo-gep/ HTTP 200.

- 249 555 Ft, az ajánlat `valueAddedTaxIncluded: true`. Elérhetőség a schema szerint: „Hamarosan érkezik”
- Dobátmérő, kW, méret, tömeg, anyag, garancia: a termékszöveg nem adja meg

---

## 6. Használt piac – élő keresés, permalink nélkül

Curl státusz a kereső-URL-ekre: **HTTP 202, AWS WAF challenge, nem 200.** Böngésző osztályú olvasó a találati szöveget visszaadta. Egyedi hirdetés-URL nincs, ezért 200-as teszt hirdetésenként nem készült.

### Jófogás

- „baromfi kopasztó”, 3 találat: https://www.jofogas.hu/magyarorszag?q=baromfi+kopaszt%C3%B3
  - „Eladó Baromfi kopasztó!”, 50 000 Ft, Vida Zoltán, magánszemély, Csömend, a lista szerint dec 7., 11:52 (év nincs a listán)
  - „elado vagy csere is baromfi kopaszto gép”, 150 000 Ft, magánszemély, Bag, nov 24., 17:49
  - „Videó! Megújult baromfi kopasztó, önmosóval /csirke kopasztógép gép/”, Bné, magánszemély, Szentistván, „több, mint egy hónapja”. **Ár a találati listán nem jelent meg**
- „GÁL kopasztó”, 1 találat: https://www.jofogas.hu/magyarorszag?q=G%C3%81L+kopaszt%C3%B3
  - „Baromfikopasztó gépek Gál300 több mint 4 évtizedes márka !!!”, 149 800 Ft, Gál Ferenc, magánszemély, Mosonmagyaróvár, nov 13., 21:34. Ez a gyártó neve és települése. Az ár **nem** a 2026.05.1-i géplista GÁL-300 ára (az 239 800–289 900 Ft nettó). A 149 800 Ft közelebb van egy korábbi, a keresőben még látszó GÁL-60 számhoz, mint a mostani 149 980 Ft-os 230 V-os GÁL-60-hoz
- „kopasztógép”, 4 találat: https://www.jofogas.hu/magyarorszag?q=kopaszt%C3%B3g%C3%A9p
  - a szentistváni, a bagi 150 000 Ft, plusz „Baromfi koppasztógép”, 120 000 Ft, magánszemély, Dombrád, „több, mint egy hónapja”, és a mosonmagyaróvári Gál-hirdetés (ezen a listán az ár mező üresen jött vissza)
- „forrázó baromfi”: https://www.jofogas.hu/magyarorszag?q=forr%C3%A1z%C3%B3+baromfi – a lap szövege: nincs találat

### Vatera

Az olvasó ezeken a kereséseken **gép-találatot nem adott**. Curl mindegyikre HTTP 202.

- „baromfi kopasztó”: https://www.vatera.hu/listings/index.php?q=baromfi+kopaszt%C3%B3 – nincs találat
- „GÁL kopasztó”: https://www.vatera.hu/listings/index.php?q=G%C3%81L+kopaszt%C3%B3 – a lap címe „Gál pásztó” lett, gép nincs
- „forrázó baromfi”: https://www.vatera.hu/listings/index.php?q=forr%C3%A1z%C3%B3+baromfi – nincs találat
- „csirkekopasztó”: https://www.vatera.hu/listings/index.php?q=csirkekopaszt%C3%B3 – nincs találat
- „kopasztó” és „forrázó” szó szerint könyvet, formázót és vízforralót hoz, baromfigépet nem

---

## 7. Döntéshez elég és nem elég

A gyártónál a kért hét tétel ára a géplistán megvan, és egyezik a megadott számokkal, ha a véreztető a 2 liba + 2 csirke horganyzott, a GÁL-300 horganyzott és anticor pedig a **230 V-os** sor. A 400 V-os párok olcsóbbak: GÁL-300 tűzihorganyzott 239 800, anticor 279 980 Ft nettó.

Ami a gyártói lapról nem dönthető el: dobátmérő, befoglaló méret, forrázó fűtőteljesítmény, felfűtési idő, termosztát, garancia, bruttó ár, és a GÁL-60 meg a GÁL-100 R1 motorja. Ezeket a 2026-12-15-i élő HTML nem tartalmazza.
