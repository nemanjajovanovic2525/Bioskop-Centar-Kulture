# Scenariji korišćenja i matrica sledljivosti

## SC-01 – Onlajn kupovina bioskopskih karata

### Cilj
Posetilac želi da kupi bioskopske karte putem veb aplikacije.

### Akteri
- Posetilac
- Servis za plaćanje

### Povezani zahtevi
FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-18, FR-20.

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
FR-01, FR-02, FR-04, FR-07, FR-09, FR-10, FR-23, NFR-03.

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
