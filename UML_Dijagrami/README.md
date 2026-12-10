# UML Modeli — Sistem za rad sa bioskopskim kartama

* **Izvorni model za uređivanje (Draw.io):** [`Bioskop_UML_Modeli.drawio`](./Bioskop_UML_Modeli.drawio.svg)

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
- **Izvorni model za uređivanje (StarUML):** [`Klasni/Klasni.mdj`](./klasni/Klasni.mdj)
- **Slika:** `klasni/Klasni.jpg`
- **Opis:** Dijagram prikazuje statičku strukturu sistema za rad sa bioskopskim kartama kroz ključne klase (`Film`, `Sala`, `Projekcija`, `Mesto`, `ZakljucavanjeMesta`, `Karta`, `Prodaja`, `Placanje`, `Podatci Kupca`, `Operater`, `Administartor` i `NaloziZaposlenih`), njihove atribute, metode i međusobne relacije (asocijacije, kompozicije i kardinalnosti) neophodne za upravljanje repertoarom, rezervacijom sedišta i evidencijom prodaje karata.

![Dijagram klasa](./Klasni/Klasni.jpg)

---

## 3. Dijagram objekata
* **Status:** *(U izradi)*

## 4. Dijagram paketa
* **Status:** *(U izradi)*

## 5. Dijagram komponenti
* **Status:** *(U izradi)*

## 6. Dijagram raspoređivanja (Deployment)
* **Status:** *(U izradi)*

## 7. Dijagram aktivnosti
* **Status:** *(U izradi)*

## 8. Dijagram sekvence
* **Status:** *(U izradi)*

## 9. Dijagram stanja
* **Status:** *(U izradi)*
