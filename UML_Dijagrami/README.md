# UML Modeli — Sistem za rad sa bioskopskim kartama




U nastavku se nalazi pregled svih 9 UML dijagrama sistema sa kratkim objašnjenjima i povezanim zahtevima.

---

## 1. Dijagram slučajeva upotrebe (Use Case)
- **Status:** Završeno
- **Izvorni model za uređivanje (StarUML):** [`use_case/Usecase.mdj`](./use_case/usecase.mdj)
- **Slika:** `use_case/Usecase.jpg`
- **Opis:** Dijagram prikazuje tri glavne korisničke uloge (Operator, Administrator i Posetilac) i spoljni servis za plaćanje u okviru sistema za rad sa bioskopskim kartama. Prikazani su slučajevi upotrebe za prodaju karata na blagajni uz automatsko evidentiranje prodaje i proveru slobodnih mesta (`include`), prijavu i odjavu zaposlenih, pregled evidencije prodaje, administriranje filmova, projekcija i naloga zaposlenih sa dodelom uloga, kao i korisnički tok onlajn kupovine (pregled repertoara i projekcija, unos podataka kupca, izbor mesta, onlajn plaćanje preko eksternog servisa i preuzimanje elektronskih karata nakon uspešne kupovine).

![Dijagram slučajeva upotrebe](./use_case/Usecase.png)
### Dodatni dijagram slučajeva upotrebe

![Dijagram slučajeva upotrebe](./06_Dijagram_slucajeva_upotrebe.png)

---

## 2. Dijagram klasa
- **Status:** Završeno
- **Slika:** `klasni/Klasni.jpg`
- - **Izvorni model za uređivanje (StarUML):** [`Klasni/Klasni.mdj`](./Klasni/Klasni.mdj)
- **Opis:** Dijagram prikazuje statičku strukturu sistema za rad sa bioskopskim kartama kroz ključne klase (`Film`, `Sala`, `Projekcija`, `Mesto`, `ZakljucavanjeMesta`, `Karta`, `Prodaja`, `Placanje`, `Podatci Kupca`, `Operater`, `Administartor` i `NaloziZaposlenih`), njihove atribute, metode i međusobne relacije (asocijacije, kompozicije i kardinalnosti) neophodne za upravljanje repertoarom, rezervacijom sedišta i evidencijom prodaje karata.

![Dijagram klasa](./Klasni/Klasni.png)

---

## 3. Dijagram objekata
- **Status:** Završeno
- **Izvorni model za uređivanje (StarUML):** [`Objektni/Objektni.mdj`](./Objektni/Objektni.mdj)
- **Slika:** `Objektni/Objektni.png`
- **Opis:** Dijagram prikazuje konkretan snimak stanja sistema (instance klasa i njihove trenutne vrednosti atributa) u realnom scenariju onlajn kupovine bioskopske karte. Obuhvaćene su instance projekcije, sale, konkretnog sedišta, aktivnog privremenog zaključavanja mesta, evidentirane prodaje, izvršenog plaćanja, podataka o kupcu i generisane karte, čime se na konkretnom primeru potvrđuje ispravnost relacija i kardinalnosti definisanih u dijagramu klasa.

![Dijagram objekata](./Objektni/Objektni.png)

## 4. Dijagram paketa (Package Diagram)

- **Status:** Završeno
- **Izvorni model za uređivanje (Draw.io):** [`paketi/Paketi.drawio`](./packet/packet.drawio)
- **Slika:** `packet/packet.drawio.png`
- **Opis:** Dijagram prikazuje logičku organizaciju sistema za rad sa bioskopskim kartama kroz glavne pakete i njihove međusobne zavisnosti. Sistem je organizovan u pakete Autentifikacija i nalozi, Korisnički interfejs, Poslovna logika i Podaci. Paket Poslovna logika obuhvata funkcionalnosti onlajn kupovine, upravljanja mestima, evidencije prodaje, elektronskih karata i plaćanja, dok je paket Podaci organizovan kroz podpakete Mesta, Katalog, Karte i Prodaja i plaćanje. Prikazane su zavisnosti između paketa, povezanost poslovne logike sa slojem podataka, kao i integracija sa eksternim servisima za plaćanje i elektronsku poštu. Dijagram omogućava pregled modularne organizacije sistema i načina na koji su njegove funkcionalnosti grupisane.
  
![Dijagram komponenti](./packet/packet.drawio.png)

## 5. Dijagram komponenti (Component Diagram)

- **Status:** Završeno
- **Izvorni model za uređivanje (Draw.io):** [`komponente/Komponente.drawio`](./component/component.drawio)
- **Slika:** `component/component.png`
- **Opis:** Dijagram prikazuje komponentnu arhitekturu sistema za rad sa bioskopskim kartama, odnosno raspodelu sistema na međusobno povezane softverske komponente. Prikazane su tri glavne korisničke uloge (Posetilac, Operater i Administrator), koje pristupaju odgovarajućim delovima sistema: Javnom delu sistema, Modulu za rad na blagajni i Administrativnom modulu. Poslovne funkcionalnosti realizovane su kroz komponente za onlajn kupovinu, autentifikaciju i ovlašćenja, elektronske karte, upravljanje mestima i evidenciju prodaje. Komponente međusobno komuniciraju i koriste Centralnu bazu podataka za čuvanje i pristup podacima, dok su za obradu transakcija i slanje elektronskih karata povezane sa eksternim servisom za plaćanje i servisom za elektronsku poštu. Dijagram prikazuje međusobne zavisnosti komponenti i njihovu ulogu u realizaciji funkcionalnosti celokupnog sistema.
- 
![Dijagram komponenti](./component/component.png)

## 6. Dijagram raspoređivanja (Deployment)
* **Status:** *Završeno*
**Izvorni model za uređivanje (Draw.io):** [deployment/Deployment.drawio](./rasporedjivanje/DeCentar_Kulture_Deployment_Diagram_v1.2.drawio)
**Slika:** deployment/Deployment.png
**Opis:** Dijagram prikazuje fizičku arhitekturu sistema za rad sa bioskopskim kartama, raspodelu softverskih komponenti po hardverskim čvorovima (klijentski uređaji posetilaca, blagajnički terminali operatera, aplikativni i veb server, server baze podataka i eksterni servis za plaćanje) kao i komunikacione protokole putem kojih čvorovi međusobno razmenjuju podatke.

![Dijagram raspoređivanja](./rasporedjivanje/Centar_Kulture_Deployment_Diagram_v1.2.drawio.png)

## 7. Dijagram aktivnosti (Activity Diagram)

- **Status:** Završeno
- **Izvorni model za uređivanje (Draw.io):** [`aktivnosti/Aktivnosti.drawio.svg`](./aktivnosti/aktivnosti.drawio.svg)
- **Slika:** `aktivnosti/aktivnosti.drawio.png`
- **Opis:** Dijagram prikazuje proces onlajn kupovine bioskopskih karata, od izbora filma i termina projekcije do slanja i preuzimanja elektronskih karata. Prikazane su aktivnosti posetioca, platforme i servisa za plaćanje. Dijagram obuhvata proveru slobodnih mesta, privremeno zaključavanje mesta (10 minuta), uspešno i neuspešno plaćanje, kao i oslobađanje mesta u slučaju neuspešne kupovine.

![Dijagram aktivnosti](./aktivnosti/aktivnosti.drawio.png)
## 8. Dijagram sekvence (Sequence Diagram)

- **Status:** Završeno
- **Izvorni model za uređivanje (Draw.io):** [`sekvencnidijagram.drawio.svg`](./Sekvenca/sekvencnidijagram.drawio.svg)
- **Slika:** `Sekvenca/sekvencnidijagram.drawio.png`
- **Opis:** Dijagram prikazuje redosled razmene poruka između posetioca, platforme, evidencije mesta i servisa za plaćanje tokom onlajn kupovine bioskopskih karata. Obuhvata izbor projekcije, proveru raspoloživosti mesta, privremeno zaključavanje mesta i plaćanje. Pomoću ALT fragmenta prikazana su dva alternativna toka: uspešno plaćanje, nakon kojeg se evidentira prodaja i izdaju elektronske karte, i odbijeno plaćanje, nakon kojeg se zaključana mesta oslobađaju, a posetilac dobija obaveštenje o neuspešnoj uplati. Dijagram je usklađen sa dijagramom aktivnosti za isti scenario.

![Dijagram sekvence](./Sekvenca/sekvencnidijagram.drawio.png)


## 9. Dijagram stanja (State Diagram)

- **Status:** Završeno
- **Izvorni model za uređivanje (Draw.io):** [`stanje.drawio.svg`](./Stanje/stanje.drawio.svg)
- **Slika:** `Stanje/stanje.drawio.png`
- **Opis:** Dijagram prikazuje životni ciklus bioskopskog mesta za određenu projekciju kroz četiri stanja: slobodno, zaključano, prodato i zatvoreno. Prelazi između stanja definisani su odgovarajućim događajima, uslovima i akcijama. Nakon uspešnog plaćanja mesto prelazi u prodato stanje, dok se u slučaju odbijenog plaćanja ili isteka vremena od 10 minuta ponovo oslobađa. Završetkom projekcije mesto prelazi u zatvoreno stanje, čime se završava njegov životni ciklus.

![Dijagram stanja](./Stanje/stanje.drawio.png)
