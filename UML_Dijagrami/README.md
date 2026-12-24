# UML Modeli — Sistem za rad sa bioskopskim kartama

U nastavku se nalazi pregled svih 9 UML dijagrama sistema sa kratkim objašnjenjima i povezanim zahtevima.

---

## 1. Dijagram slučajeva upotrebe (Use Case)

- **Status:** Završeno
- **Izvorni model za uređivanje (StarUML):** [`use_case/usecase.mdj`](./use_case/usecase.mdj)
- **Slika:** [`use_case/Usecase.png`](./use_case/Usecase.png)
- **Dodatni dijagram:** [`06_Dijagram_slucajeva_upotrebe.png`](./06_Dijagram_slucajeva_upotrebe.png)
- **Povezani zahtevi:** FR-01, FR-02, FR-03, FR-04, FR-06, FR-07, FR-09, FR-10, FR-11, FR-12, FR-13, FR-14, FR-15, FR-21, FR-23, FR-24.
- **Opis:** Dijagram prikazuje tri glavne korisničke uloge (Operater, Administrator i Posetilac) i spoljni servis za plaćanje. Prikazani su slučajevi upotrebe za prodaju karata na blagajni uz automatsko evidentiranje prodaje i proveru slobodnih mesta, prijavu i odjavu zaposlenih, pregled evidencije prodaje, administriranje filmova, projekcija i naloga zaposlenih sa dodelom uloga, kao i proces onlajn kupovine koji obuhvata pregled repertoara, izbor mesta, unos podataka kupca, elektronsko plaćanje i preuzimanje karata.

### Dijagram izrađen u StarUML-u

![Dijagram slučajeva upotrebe](./use_case/Usecase.png)

### Dodatni dijagram slučajeva upotrebe

![Dodatni dijagram slučajeva upotrebe](./06_Dijagram_slucajeva_upotrebe.png)

---

## 2. Dijagram klasa (Class Diagram)

- **Status:** Završeno
- **Izvorni model za uređivanje (StarUML):** [`Klasni/Klasni.mdj`](./Klasni/Klasni.mdj)
- **Slika:** [`Klasni/Klasni.png`](./Klasni/Klasni.png)
- **Povezani zahtevi:** FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-09, FR-10, FR-12, FR-13, FR-14, FR-15, FR-23.
- **Opis:** Dijagram prikazuje statičku strukturu sistema za rad sa bioskopskim kartama kroz ključne klase (`Film`, `Sala`, `Projekcija`, `Mesto`, `ZakljucavanjeMesta`, `Karta`, `Prodaja`, `Placanje`, `PodaciKupca`, `Operater`, `Administrator` i `NaloziZaposlenih`), njihove atribute, metode i međusobne relacije. Prikazane su asocijacije, kompozicije i kardinalnosti koje omogućavaju upravljanje repertoarom, privremeno zaključavanje mesta, obradu plaćanja i evidenciju prodaje karata.

![Dijagram klasa](./Klasni/Klasni.png)

---

## 3. Dijagram objekata (Object Diagram)

- **Status:** Završeno
- **Izvorni model za uređivanje (StarUML):** [`Objektni/Objektni.mdj`](./Objektni/Objektni.mdj)
- **Slika:** [`Objektni/Objektni.png`](./Objektni/Objektni.png)
- **Povezani zahtevi:** FR-01, FR-02, FR-03, FR-06, FR-07, FR-23.
- **Opis:** Dijagram prikazuje konkretan primer stanja objekata tokom onlajn kupovine bioskopske karte. Prikazane su instance klasa koje učestvuju u procesu kupovine, njihove vrednosti atributa i međusobne veze. Na konkretnom primeru prikazana je povezanost projekcije, sale, mesta, prodaje, plaćanja i generisane karte.

![Dijagram objekata](./Objektni/Objektni.png)

---

## 4. Dijagram paketa (Package Diagram)

- **Status:** Završeno
- **Izvorni model za uređivanje (Draw.io):** [`packet/packet.drawio.xml`](./packet/packet.drawio.xml)
- **Slika:** [`packet/packet.drawio.png`](./packet/packet.drawio.png)
- **Povezani zahtevi:** FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-09, FR-10, FR-11, FR-12, FR-13, FR-14, FR-23.
- **Opis:** Dijagram prikazuje logičku organizaciju sistema za rad sa bioskopskim kartama kroz glavne pakete i njihove međusobne zavisnosti. Sistem je organizovan u pakete Autentifikacija i nalozi, Korisnički interfejs, Poslovna logika i Podaci. Paket Poslovna logika obuhvata funkcionalnosti onlajn kupovine, upravljanja mestima, evidencije prodaje, elektronskih karata i plaćanja, dok je paket Podaci organizovan kroz potpakete Mesta, Katalog, Karte i Prodaja i plaćanje. Prikazane su zavisnosti između paketa, povezanost poslovne logike sa slojem podataka i integracija sa spoljnim servisima za plaćanje i elektronsku poštu.

![Dijagram paketa](./packet/packet.drawio.png)

---

## 5. Dijagram komponenti (Component Diagram)

- **Status:** Završeno
- **Izvorni model za uređivanje (Draw.io):** [`component/component (2).xml`](./component/component%20%282%29.xml)
- **Slika:** [`component/component.png`](./component/component.png)
- **Povezani zahtevi:** FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-09, FR-10, FR-11, FR-12, FR-23.
- **Opis:** Dijagram prikazuje komponentnu arhitekturu sistema za rad sa bioskopskim kartama i raspodelu funkcionalnosti između softverskih komponenti. Obuhvata javni deo aplikacije, modul za rad na blagajni i administrativni modul. Poslovne funkcionalnosti realizovane su kroz komponente za onlajn kupovinu, autentifikaciju i ovlašćenja, elektronske karte, upravljanje mestima i evidenciju prodaje. Komponente međusobno komuniciraju i koriste centralnu bazu podataka za čuvanje i pristup podacima. Za obradu transakcija i slanje elektronskih karata koriste se spoljni servis za plaćanje i servis za elektronsku poštu.

![Dijagram komponenti](./component/component.png)

---

## 6. Dijagram raspoređivanja (Deployment Diagram)

- **Status:** Završeno
- **Izvorni model za uređivanje (Draw.io):** [`rasporedjivanje/DeCentar_Kulture_Deployment_Diagram_v1.2.drawio`](./rasporedjivanje/DeCentar_Kulture_Deployment_Diagram_v1.2.drawio)
- **Slika:** [`rasporedjivanje/Centar_Kulture_Deployment_Diagram_v1.2.drawio.png`](./rasporedjivanje/Centar_Kulture_Deployment_Diagram_v1.2.drawio.png)
- **Povezani zahtevi:** FR-01, FR-02, FR-03, FR-04, FR-06, FR-08, FR-09, FR-10, FR-23.
- **Opis:** Dijagram prikazuje fizičku arhitekturu sistema za rad sa bioskopskim kartama i raspodelu softverskih komponenti po hardverskim čvorovima. Obuhvata klijentske uređaje posetilaca, blagajničke terminale operatera, aplikativni i veb server, server baze podataka i spoljni servis za plaćanje. Prikazani su komunikacioni protokoli putem kojih čvorovi međusobno razmenjuju podatke.

![Dijagram raspoređivanja](./rasporedjivanje/Centar_Kulture_Deployment_Diagram_v1.2.drawio.png)

---

## 7. Dijagram aktivnosti (Activity Diagram)

- **Status:** Završeno
- **Izvorni model za uređivanje (Draw.io):** [`aktivnosti/aktivnosti.drawio.svg`](./aktivnosti/aktivnosti.drawio.svg)
- **Slika:** [`aktivnosti/aktivnosti.drawio.png`](./aktivnosti/aktivnosti.drawio.png)
- **Povezani zahtevi:** FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-21.
- **Opis:** Dijagram prikazuje proces onlajn kupovine bioskopskih karata, od izbora filma i termina projekcije do slanja i preuzimanja elektronskih karata. Prikazane su aktivnosti posetioca, platforme i servisa za plaćanje. Dijagram obuhvata proveru slobodnih mesta, privremeno zaključavanje mesta na 10 minuta, uspešno i neuspešno plaćanje, izdavanje elektronskih karata i oslobađanje mesta u slučaju neuspešne kupovine.

![Dijagram aktivnosti](./aktivnosti/aktivnosti.drawio.png)

---

## 8. Dijagram sekvence (Sequence Diagram)

- **Status:** Završeno
- **Izvorni model za uređivanje (Draw.io):** [`Sekvenca/sekvencnidijagram.drawio.svg`](./Sekvenca/sekvencnidijagram.drawio.svg)
- **Slika:** [`Sekvenca/sekvencnidijagram.drawio.png`](./Sekvenca/sekvencnidijagram.drawio.png)
- **Povezani zahtevi:** FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08.
- **Opis:** Dijagram prikazuje redosled razmene poruka između posetioca, platforme, evidencije mesta i servisa za plaćanje tokom onlajn kupovine bioskopskih karata. Obuhvata izbor projekcije, proveru raspoloživosti mesta, privremeno zaključavanje mesta i plaćanje. Pomoću ALT fragmenta prikazana su dva alternativna toka. Nakon uspešnog plaćanja evidentira se prodaja i izdaju se elektronske karte. U slučaju odbijenog plaćanja zaključana mesta se oslobađaju, a posetilac dobija obaveštenje o neuspešnoj uplati.

![Dijagram sekvence](./Sekvenca/sekvencnidijagram.drawio.png)

---

## 9. Dijagram stanja (State Diagram)

- **Status:** Završeno
- **Izvorni model za uređivanje (Draw.io):** [`Stanje/stanje.drawio.svg`](./Stanje/stanje.drawio.svg)
- **Slika:** [`Stanje/stanje.drawio.png`](./Stanje/stanje.drawio.png)
- **Povezani zahtevi:** FR-02, FR-04, FR-05, FR-06, FR-07, FR-28.
- **Opis:** Dijagram prikazuje životni ciklus bioskopskog mesta za određenu projekciju kroz četiri stanja (slobodno, zaključano, prodato i zatvoreno). Prelazi između stanja definisani su odgovarajućim događajima, uslovima i akcijama. Nakon uspešnog plaćanja mesto prelazi u prodato stanje, dok se u slučaju odbijenog plaćanja ili isteka vremena od 10 minuta ponovo oslobađa. Završetkom projekcije mesto prelazi u zatvoreno stanje, čime se završava njegov životni ciklus.

![Dijagram stanja](./Stanje/stanje.drawio.png)
