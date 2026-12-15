# Ročníkový projekt – Realizace elektroinstalace v půdních prostorách

| Parametr | Údaj |
| :--- | :--- |
| **Řešitel projektu** | Samostatná práce Kunc Matouš S3E |
| **Obor** | Elektrotechnika |
| **Školní rok** | 2026/2027 |
| **Stav projektu** | Dokončeno a uvedeno do provozu |

---

## 1. Zadání a cíl projektu

Cílem ročníkového projektu bylo navrhnout a zrealizovat kompletní nástěnnou elektroinstalaci v půdních prostorách objektu. Původní půdní prostor postrádal vlastní osvětlení i možnost připojení elektrických spotřebičů.

**Hlavní požadavky realizace:**
* Zřízení světelného okruhu se dvěma lineárními LED svítidly ovládanými jednopólovým vypínačem.
* Zřízení zásuvkového místa (nástěnná dvojzásuvka 230 V) pro připojení ručního nářadí a údržbové techniky.
* Mechanická ochrana kabeláže při prostupu podlahou a vedení po konstrukci dřevěného krovu.
* Dodržení platných elektrotechnických norem pro montáž na hořlavé podklady.

*Poznámka: Z důvodu ochrany soukromí majitele objektu nejsou v dokumentaci uvedeny přesné adresní a dispoziční údaje.*

---

## 2. Technický návrh a bezpečnostní řešení

* **Přívod a dimenzování jištění:** Instalace je napájena přívodním kabelem **CYKY-J 3×1,5 mm²** z podružného rozvaděče, kde je obvod jištěn jističem s charakteristikou B a proudovým chráničem ($I_{\Delta n} = 30\text{ mA}$). Vzhledem k tomu, že společný přívodní kabel má průřez $1,5\text{ mm}^2$, je maximální povolené jištění omezeno na **10 A (příp. 13 A)** podle nejslabšího vodiče v obvodu (nikoliv 16 A jako u samostatných zásuvkových okruhů průřezu $2,5\text{ mm}^2$), aby nemohlo dojít k tepelnému přetížení vedení.
* **Rozbočení obvodu:** Přívod je ukončen v nástěnné odbočné krabici na trámu, kde je pomocí bezšroubových svorek **WAGO** rozdělen na trvalý přívod pro dvojzásuvku a spínanou větev pro osvětlení.
* **Montáž na hořlavý podklad (dřevo):** Celá instalace je vedena po dřevěných prvcích krovu. Z tohoto důvodu byly použity elektroinstalační lišty a krabice ze samozhášivého PVC materiálu nešířícího plamen a LED svítidla konstrukčně určená pro montáž na hořlavé podklady dle normy **ČSN 33 2000-5-52**.

---

## 3. Schéma zapojení a rozpis vodičů

![Schéma zapojení elektroinstalace](schema_zapojeni.png)

### Tabulka zapojení jednotlivých větví

| Část obvodu | Fázový vodič `L` (hnědý / černý) | Střední vodič `N` (modrý) | Ochranný vodič `PE` (zelenožlutý) |
| :--- | :--- | :--- | :--- |
| **Přívod do krabice** | Přiveden na svorku WAGO (fáze) | Přiveden na svorku WAGO (N) | Přiveden na svorku WAGO (PE) |
| **Větev dvojzásuvky** | Trvalá fáze ze svorky WAGO na levou zdířku zásuvky (při pohledu zepředu s kolíkem nahoře) | Ze svorky WAGO na pravou zdířku zásuvky | Ze svorky WAGO na ochranný kolík zásuvky |
| **Větev vypínače** | Ze svorky WAGO na vstupní svorku vypínače; výstup ze svorky vypínače (`L'`) vede ke svítidlům | Vypínačem neprochází (veden přímo přes krabici ke svítidlům) | Vypínačem neprochází (veden přímo přes krabici ke svítidlům) |
| **LED svítidla 1 a 2** | Spínaná fáze `L'` z vypínače připojena paralelně na svorky L obou svítidel | Připojen paralelně na svorky N obou svítidel | Připojen na ochranné svorky obou svítidel |

---

## 4. Použitý materiál (kusovník)

| Položka | Technická specifikace | Množství |
| :--- | :--- | :---: |
| **Instalační kabel** | CYKY-J 3×1,5 mm² (pevný měděný vodič) | cca 15 m |
| **Ohebná chránička** | Husí krk PVC pro mechanickou ochranu prostupu podlahou | 2 ks |
| **Kabelový žlab** | Drátěný kabelový žlab (svislé stoupací vedení) | 1 ks |
| **Elektroinstalační lišty** | Nástěnné vkládací lišty z samozhášivého PVC (bílé) | cca 10 m |
| **Odbočná krabice** | Nástěnná instalační krabice s vývodkami | 1 ks |
| **Spojovací svorky** | Bezšroubové instalační svorky WAGO | 3 ks |
| **Vypínač** | Nástěnný jednopólový spínač, řazení č. 1 | 1 ks |
| **Zásuvka** | Nástěnná dvojzásuvka 230 V / 16 A s ochranným kolíkem | 1 ks |
| **Svítidla** | Prachotěsné lineární LED svítidlo (vhodné na hořlavý podklad) | 2 ks |
| **Drobný materiál** | Lisovací dutinky na propojovací vodiče, vruty do dřeva, příchytky | sada |

---

## 5. Postup realizace (krok za krokem)

1. **Příprava trasy a prostupu podlahou:** Přívodní vedení bylo vyvedeno prostupem v podlaze v ochranných ohebných chráničkách (husích krcích), které zabraňují poškození izolace kabelu o hrany podlahové konstrukce.
2. **Montáž stoupacího žlabu a lišt:** Na svislý dřevěný sloupek byl upevněn drátěný kabelový žlab, ze kterého trasa plynule navazuje do plastových elektroinstalačních lišt. Lišty byly nařezány na přesné délky a přišroubovány po trámech krovu ke svítidlům a podél podlahy kolem zábradlí půdního výlezu.
3. **Osazení a zapojení odbočné krabice:** Na vodorovný trám byla upevněna odbočná krabice. Po odizolování pláště a jednotlivých žil kabelů CYKY-J 3×1,5 byly vodiče přehledně rozbočeny pomocí svorek WAGO na zásuvkovou a světelnou větev.
4. **Montáž a zapojení dvojzásuvky a vypínače:** Na dřevěný sloupek v dosahu od vstupu na půdu byla upevněna nástěnná dvojzásuvka a vedle ní jednopólový vypínač. Uvnitř dvojzásuvky byly propojovací vodiče mezi levou a pravou zásuvkou opatřeny zalisovanými dutinkami pro zajištění spolehlivého a trvalého spoje pod šroubovými svorkami.
5. **Montáž LED svítidel:** Na šikmé krokve krovu byly pomocí montážních spon upevněny dvě lineární LED svítidla a propojeny kabelem vedeným v liště.
6. **Kontrola zapojení a uvedení do provozu:** Před zakrytováním prvků byla provedena vizuální kontrola dotažení všech šroubových spojů, správného zasunutí vodičů ve svorkách WAGO a ověření správného zapojení fázového vodiče vlevo od ochranného kolíku dle ČSN 33 2130. Po zapnutí jističe byla ověřena funkčnost vypínače i obou LED svítidel.

---

## 6. Řešené technické problémy při realizaci

* **Přechod mezi podlahou, žlabem a lištami:** Bylo nutné mechanicky ochránit kabely v místě průchodu podlahou a zajistit plynulý přechod z drátěného žlabu do uzavřené plastové lišty bez ostrých ohybů kabelu CYKY-J 3×1,5.
* **Lícování lišt na konstrukci krovu:** Dřevěné trámy a okolí zábradlí půdního výlezu vyžadovaly přesné měření a zařezávání lišt pod úhlem, aby víka lišt pevně držela a nikde nevznikaly mezery, kudy by se k vodičům dostal prach nebo piliny.
* **Spolehlivé propojení dvojzásuvky:** Při propojení obou zásuvek uvnitř krabice bylo nutné dbát na dostatečnou délku propojovacích vodičů a použití nalisovaných dutinek, aby nedošlo k uvolnění spoje při zasouvání vidlice spotřebiče.

---

## 7. Fotodokumentace a video ukázka funkčnosti

### Fotodokumentace z realizace

* **Prostup podlahou v chráničkách a napojení do drátěného žlabu:**
  ![Prostup podlahou a kabelový žlab](01_prostup_zlab.png)

* **Přechod vedení z žlabu do elektroinstalační lišty na trámu:**
  ![Přechod do lišty na trámu](02_listy_tram.png)

* **Nástěnná odbočná krabice na trámu (rozbočení WAGO svorkami):**
  ![Odbočná krabice](03_odbocna_krabice.png)

* **Detail osazení nástěnného vypínače:**
  ![Detail vypínače](vypinac_detail.png)

* **Detail osazení nástěnné dvojzásuvky:**
  ![Detail dvojzásuvky](zasuvka_detail.png)

* **Detail vnitřního zapojení dvojzásuvky s nalisovanými dutinkami:**
  ![Vnitřní zapojení dvojzásuvky](05_zapojeni_dvojzasuvky.png)

* **Finální stav – obě lineární LED svítidla v provozu:**
  ![Funkční LED svítidla](06_svitici_svitidla.png)

### Video ukázka instalace a funkčnosti

* **Odkaz na video:** `https://youtube.com/shorts/Os412rk03c0?feature=share`
* **Průběh záznamu:**
  * `0:00 – 0:03`: Ukázka prostupu chrániček podlahou, stoupacího drátěného žlabu a přechodu do PVC lišt na trámu.
  * `0:04 – 0:06`: Pohled na nástěnnou odbočnou krabici a rozvodnou lištu podél krovu.
  * `0:07 – 0:11`: Detail osazení nástěnné dvojzásuvky, vypínače a lištování kolem podlahového zábradlí.
  * `0:12 – 0:15`: Ukázka funkčnosti – sepnutí vypínače a plný svit obou lineárních LED svítidel.

---

## 8. Použité zdroje a citace

1. Úřad pro technickou normalizaci, metrologii a státní zkušebnictví. *ČSN 33 2130 ed. 3: Elektrické instalace nízkého napětí – Vnitřní elektrické rozvody*. Praha: ÚNMZ, 2014.
2. Úřad pro technickou normalizaci, metrologii a státní zkušebnictví. *ČSN 33 2000-5-52 ed. 2: Elektrické instalace nízkého napětí – Část 5-52: Výběr a stavba elektrických zařízení – Elektrická vedení*. Praha: ÚNMZ, 2012.
3. Úřad pro technickou normalizaci, metrologii a státní zkušebnictví. *ČSN 33 2000-4-41 ed. 3: Elektrické instalace nízkého napětí – Část 4-41: Ochrana pro zajištění bezpečnosti – Ochrana před úrazem elektrickým proudem*. Praha: ÚNMZ, 2018.
4. WAGO Kontakttechnik GmbH & Co. KG. *Instalační svorky WAGO – technický katalog a montážní pokyny* [online]. Dostupné z: https://www.wago.com

---

## 9. Poděkování

Děkuji svému bratranci za poskytnutí půdních prostor pro realizaci projektu a součinnost při montáži. Dále děkuji svému otci za odborné konzultace, kontrolu zapojení a poskytnutí potřebného materiálu a nářadí.
