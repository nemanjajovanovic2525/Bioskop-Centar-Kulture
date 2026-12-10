# UML Modeli — Sistem za rad sa bioskopskim kartama




U nastavku se nalazi pregled svih 9 UML dijagrama sistema sa kratkim objašnjenjima i povezanim zahtevima.

---

## 1. Dijagram slučajeva upotrebe (Use Case)
* **Status:** Završeno
* **Slika:** `06_Dijagram_slucajeva_upotrebe.png`
* **Opis:** Dijagram prikazuje granicu platforme za rad sa bioskopskim kartama, tri glavne korisničke uloge (Posetilac, Operater i Administrator) i spoljne učesnike (Servis za plaćanje i Sistemski tajmer). Prikazane su ključne funkcionalnosti poput pregleda repertoara, onlajn kupovine sa privremenim zaključavanjem mesta, izdavanja karata na blagajni, generisanja e-karata i administracije sistema uz proveru ovlašćenja. Dijagram direktno odgovara zahtevima od FR-01 do FR-14 i definiše ovlašćenja opisana u 3. poglavlju specifikacije[cite: 2, 3, 6].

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

## 4. Dijagram paketa
* **Status:** *(U izradi)*

## 5. Dijagram komponenti
* **Status:** *(U izradi)*

## 6. Dijagram raspoređivanja (Deployment)
* **Status:** *(U izradi)*

---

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

![Dijagram sekvence](./sekvence/sekvenca.drawio.png)

## 9. Dijagram stanja
* **Status:** *(U izradi)*
