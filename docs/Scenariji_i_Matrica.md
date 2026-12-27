# Scenariji korišćenja i matrica sledljivosti

## SC-01 – Onlajn kupovina bioskopskih karata

### Cilj
Posetilac želi da kupi bioskopske karte putem veb aplikacije.

### Akteri
- Posetilac
- Servis za plaćanje

### Povezani zahtevi
FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-18, FR-20, FR-30.

### Preduslovi
- Projekcija je dostupna za prodaju.
- Postoje slobodna mesta.
- Servis za plaćanje je dostupan.

### Okidač
Posetilac bira projekciju za koju želi da kupi karte.

### Osnovni tok
1. Posetilac pregleda repertoar i bira projekciju.
2. Aplikacija prikazuje dostupna mesta.
3. Posetilac bira željena mesta.
4. Posetilac unosi ime, prezime i adresu elektronske pošte.
5. Aplikacija prikazuje pregled kupovine i ukupan iznos.
6. Posetilac potvrđuje nastavak na plaćanje.
7. Aplikacija proverava dostupnost i zaključava mesta na 10 minuta.
8. Broj slobodnih mesta se smanjuje i započinje odbrojavanje.
9. Posetilac izvršava plaćanje.
10. Servis za plaćanje potvrđuje uspešnu transakciju.
11. Aplikacija evidentira prodaju i označava mesta kao prodata.
12. Aplikacija generiše elektronske karte sa jedinstvenim QR kodovima.
13. Karte se šalju na adresu elektronske pošte posetioca.

### Alternativni tok A1 – Istek zaključavanja
1. Posetilac ne završi plaćanje u roku od 10 minuta.
2. Aplikacija automatski oslobađa zaključana mesta.
3. Broj slobodnih mesta se ažurira.
4. Posetilac dobija obaveštenje o isteku vremena.
5. Kupovina se prekida bez izdavanja karata.

### Alternativni tok A2 – Odbijeno plaćanje
1. Servis za plaćanje odbija transakciju.
2. Aplikacija obaveštava posetioca o neuspešnom plaćanju.
3. Zaključana mesta se oslobađaju u roku od 5 sekundi.
4. Broj slobodnih mesta se ažurira.
5. Karte se ne izdaju.

### Ishod
Nakon uspešne kupovine prodaja je evidentirana, mesta su
označena kao prodata i posetilac dobija elektronske karte.
U slučaju odbijenog plaćanja ili isteka zaključavanja mesta
ponovo postaju dostupna za prodaju.

---

## SC-02 – Izdavanje karte na blagajni kada je ostalo jedno mesto

### Cilj
Operater izdaje kartu za poslednje slobodno mesto na izabranoj projekciji.

### Akteri
- Operater
- Posetilac

### Povezani zahtevi
FR-01, FR-02, FR-04, FR-07, FR-09, FR-10, FR-23, FR-30, NFR-03.

### Preduslovi
- Operater je prijavljen na svoj korisnički nalog.
- Projekcija je dostupna za prodaju.
- Preostalo je jedno slobodno mesto.

### Okidač
Posetilac na blagajni traži kartu za određenu projekciju.

### Osnovni tok
1. Posetilac saopštava operateru naziv filma i termin projekcije.
2. Operater bira odgovarajuću projekciju.
3. Aplikacija prikazuje jedno preostalo slobodno mesto.
4. Operater bira poslednje slobodno mesto.
5. Posetilac potvrđuje kupovinu.
6. Operater potvrđuje izdavanje karte.
7. Aplikacija ponovo proverava dostupnost mesta.
8. Aplikacija evidentira prodaju pod nalogom operatera.
9. Mesto dobija status prodatog mesta.
10. Broj slobodnih mesta se smanjuje sa 1 na 0.
11. Aplikacija generiše kartu.
12. Operater predaje kartu posetiocu.

### Alternativni tok A1 – Poslednje mesto je u međuvremenu zauzeto
1. Drugi posetilac putem onlajn kupovine zaključava poslednje mesto.
2. Operater pokušava da potvrdi izdavanje karte.
3. Aplikacija proverava dostupnost i utvrđuje da je mesto zaključano.
4. Aplikacija odbija izdavanje karte i prikazuje obaveštenje.
5. Operater obaveštava posetioca da trenutno nema slobodnih mesta.

### Ishod
U slučaju uspešnog izdavanja prodaja je evidentirana i karta
je izdata posetiocu. Ukoliko je poslednje mesto u međuvremenu
zauzeto, izdavanje se odbija i sprečava se dupla prodaja.

---

## Matrica sledljivosti zahteva

Matrica sledljivosti povezuje funkcionalne i nefunkcionalne zahteve sa potrebama korisnika, slučajevima korišćenja, UML dijagramima i test slučajevima.

Status označava pokrivenost zahteva dokumentovanim test slučajevima.

- **Da** – postoji odgovarajući test slučaj.
- **Delimično** – test slučajevi pokrivaju deo zahteva.
- **Ne** – ne postoji poseban test slučaj.

| Zahtev | Izvor / potreba | Slučaj korišćenja | UML dijagrami | Test | Status |
|---|---|---|---|---|---|
| FR-01 – Prikaz filmova i projekcija | Dostupnost repertoara | Pregled filmova i projekcija | Slučajeva upotrebe, Klasni, Aktivnosti, Sekvence | TEST-01, TEST-04 | Da |
| FR-02 – Prikaz preostalih mesta | Sprečavanje grešaka pri ručnom brojanju | Pregled dostupnih mesta | Klasni, Objektni, Aktivnosti, Sekvence, Stanja | TEST-01, TEST-03, TEST-08, TEST-26 | Da |
| FR-03 – Onlajn kupovina bez naloga | Jednostavnija kupovina karata | Onlajn kupovina (SC-01) | Slučajeva upotrebe, Klasni, Aktivnosti, Sekvence | TEST-02 | Da |
| FR-04 – Privremeno zaključavanje mesta | Sprečavanje duple prodaje | Zaključavanje mesta tokom kupovine (SC-01, SC-02) | Klasni, Aktivnosti, Sekvence, Stanja | TEST-07, TEST-08, TEST-26 | Da |
| FR-05 – Oslobađanje mesta | Ponovna dostupnost mesta nakon neuspešne kupovine | Prekid kupovine (SC-01) | Aktivnosti, Sekvence, Stanja | TEST-06, TEST-07, TEST-08, TEST-26 | Da |
| FR-06 – Integracija sa servisom za plaćanje | Elektronska naplata karata | Onlajn plaćanje (SC-01) | Slučajeva upotrebe, Klasni, Komponenti, Raspoređivanja, Aktivnosti, Sekvence | TEST-02, TEST-06, TEST-07 | Da |
| FR-07 – Generisanje elektronske karte | Jedinstvena identifikacija karata | Izdavanje karata (SC-01, SC-02) | Klasni, Objektni, Aktivnosti, Sekvence | TEST-02, TEST-03, TEST-06 | Da |
| FR-08 – Dostavljanje elektronskih karata | Dostavljanje karata posetiocu | Slanje elektronskih karata (SC-01) | Komponenti, Aktivnosti, Sekvence | TEST-02 | Da |
| FR-09 – Izdavanje karata na blagajni | Prodaja karata na fizičkoj blagajni | Izdavanje karata (SC-02) | Slučajeva upotrebe, Klasni, Komponenti | TEST-03, TEST-07, TEST-08, TEST-26 | Da |
| FR-10 – Prijava zaposlenih | Kontrola pristupa zaposlenih | Prijava zaposlenih | Slučajeva upotrebe, Klasni, Paketa, Komponenti | TEST-24 | Da |
| FR-11 – Odjava zaposlenih | Zaštita korisničkih naloga | Odjava zaposlenih | Slučajeva upotrebe, Paketa, Komponenti | TEST-25 | Da |
| FR-12 – Provera korisničkih ovlašćenja | Razdvajanje odgovornosti zaposlenih | Provera prava pristupa | Slučajeva upotrebe, Klasni, Paketa, Komponenti | TEST-05, TEST-24 | Da |
| FR-13 – Upravljanje rasporedom projekcija | Organizacija bioskopskog repertoara | Upravljanje projekcijama | Slučajeva upotrebe, Klasni, Paketa | TEST-04 | Da |
| FR-14 – Upravljanje nalozima zaposlenih | Kontrola zaposlenih i njihovih uloga | Upravljanje korisničkim nalozima | Slučajeva upotrebe, Klasni, Paketa | TEST-05, TEST-24 | Delimično |
| FR-15 – Upravljanje podacima o filmovima | Priprema i održavanje repertoara | Upravljanje filmovima | Slučajeva upotrebe, Klasni | TEST-09 | Da |
| FR-16 – Pretraga filmova po nazivu | Brže pronalaženje filmova | Pretraga repertoara | — | TEST-10 | Da |
| FR-17 – Filtriranje projekcija po datumu | Lakše planiranje posete | Filtriranje projekcija | — | TEST-11 | Da |
| FR-18 – Pregled ukupne cene | Transparentnost naplate | Pregled kupovine (SC-01) | Aktivnosti (posredno) | TEST-12 | Da |
| FR-19 – Označavanje rasprodatih projekcija | Informisanje o dostupnosti karata | Pregled dostupnosti projekcije | — | TEST-13 | Da |
| FR-20 – Prikaz preostalog vremena | Informisanje o isteku zaključavanja | Praćenje vremena plaćanja (SC-01) | Stanja, Aktivnosti (posredno) | TEST-14 | Da |
| FR-21 – Preuzimanje elektronske karte | Dostupnost karata nezavisno od elektronske pošte | Preuzimanje karata | Slučajeva upotrebe, Aktivnosti | TEST-15 | Da |
| FR-22 – Štampanje karata na blagajni | Podrška fizičkoj prodaji | Štampanje izdatih karata | — | TEST-16 | Da |
| FR-23 – Evidencija kanala prodaje | Praćenje porekla prodaje | Evidentiranje prodaje | Slučajeva upotrebe, Klasni, Objektni, Komponenti | TEST-17 | Da |
| FR-24 – Pregled prodaje po projekciji | Kontrola prodaje | Pregled evidencije prodaje | Slučajeva upotrebe | TEST-18 | Da |
| FR-25 – Dnevni pregled prodaje | Kontrola dnevnih prihoda | Pregled dnevne prodaje | — | TEST-19 | Da |
| FR-26 – Pregled sopstvenih prodaja | Praćenje rada operatera | Pregled prodaja operatera | — | TEST-20 | Da |
| FR-27 – Ponovno slanje karata | Rešavanje problema sa dostavom | Ponovno slanje elektronskih karata | — | TEST-21 | Da |
| FR-28 – Zatvaranje prodaje | Sprečavanje prodaje nakon početka projekcije | Provera termina projekcije | — | TEST-22 | Da |
| FR-29 – Evidencija administrativnih izmena | Praćenje administrativnih aktivnosti | Pregled istorije izmena | — | TEST-23 | Da |
| FR-30 – Izbor numerisanih sedišta | Izbor konkretnog sedišta i sprečavanje duple prodaje | Izbor sedišta (SC-01, SC-02) | Slučajeva upotrebe, Klasni, Objektni, Aktivnosti, Stanja | TEST-07, TEST-26 | Delimično |
| NFR-01 – Bezbednost korisničkih naloga | Zaštita podataka i pristupa | Prijava, odjava i provera ovlašćenja | Paketa, Komponenti | TEST-05, TEST-24, TEST-25 | Delimično |
| NFR-02 – Brzina odziva aplikacije | Brz prikaz podataka | Pregled repertoara i slobodnih mesta | Raspoređivanja (posredno) | — | Ne |
| NFR-03 – Pouzdanost evidencije i konkurentnost prodaje | Sprečavanje duple prodaje | Onlajn kupovina i izdavanje na blagajni (SC-01, SC-02) | Raspoređivanja, Komponenti, Sekvence, Stanja | TEST-06, TEST-07, TEST-08, TEST-26 | Delimično |
| NFR-04 – Upotrebljivost korisničkog interfejsa | Jednostavno korišćenje aplikacije | Kupovina i izdavanje karata | Aktivnosti (posredno) | — | Ne |
| NFR-05 – Održavanje i kompatibilnost | Rad u različitim pregledačima i zaštita podataka | — | Raspoređivanja (posredno) | — | Ne |

Oznaka „—“ označava da odgovarajući dijagram ili poseban test slučaj trenutno nije utvrđen u dokumentaciji.
