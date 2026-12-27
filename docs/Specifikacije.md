**CENTAR KULTURE**

**SISTEM ZA RAD SA BIOSKOPSKIM KARTAMA**

*Projektna specifikacija softverskog projekata*

Predmet: Razvoj softverskih projekata

Članovi projektnog tima:

1. Nemanja Jovanović
2. Ognjen Bojković
3. Lav Dabić

Odeljenje / grupa: III/4 A02

Verzija dokumenta: 1.2

Datum izrade: 04.12.2026.

# SADRŽAJ

- KRATKA ISTORIJA IZMENA
- 1. UVOD
  - 1.1. Svrha sistema
  - 1.2. Namenjenost specifikacije
  - 1.3. Obim sistema
  - 1.4. Izvori informacija
  - 1.5. Rečnik pojmova
- 2. OPIS PROBLEMA
  - 2.1. Trenutni način rada
  - 2.2. Uočeni problemi i posledice
- 3. KATEGORIJE KORISNIKA
  - 3.1. Posetilac
  - 3.2. Operater
  - 3.3. Administrator
- 4. OPIS PROIZVODA
  - 4.1. Glavne celine sistema
  - 4.2. Funkcionalnosti u obimu prve verzije
  - 4.3. Funkcionalnosti van obima prve verzije
  - 4.4. Pregled kupovine pre plaćanja – Posetilac
  - 4.5. Izdavanje karata na blagajni – Operater
- 5. FUNKCIONALNI ZAHTEVI
  - 5.1. Lista funkcionalnih zahteva FR-01 – FR-29
- 6. PRETPOSTAVKE I OGRANIČENJA
  - 6.1. Pretpostavke
  - 6.2. Ograničenja
  - 6.3. Otvorena pitanja
- 7. KVALITET I PROVERE
  - 7.1. Obim testiranja
  - 7.2. Nivoi provere
  - 7.3. Odgovornosti tokom testiranja
  - 7.4. Test okruženje
  - 7.5. Kriterijumi prihvatanja
  - 7.6. Test slučajevi
  - 7.7. Dopunske provere funkcionalnih zahteva
- 8. NEFUNKCIONALNI ZAHTEVI
- 9. DODATNA DOKUMENTACIJA
  - 9.1. Spisak potrebne dokumentacije
  - 9.2. Nacrt korisničkog uputstva
  - 9.3. Nacrt uputstva za instalaciju i održavanje
- 10. PLAN RADA I PRIORITETI
  - 10.1. Organizacija projektnog tima
  - 10.2. Etape realizacije projekta
  - 10.3. MoSCoW prioritizacija
  - 10.4. WON’T – Van obima prve verzije
  - 10.5. Praćenje realizacije projekta
- DODATAK A – PRIPREMA ZA SASTANAK SA CENTROM KULTURE
  - A.1. Cilj sastanka
  - A.2. Pitanja za zaposlene i upravu

# KRATKA ISTORIJA IZMENA

| Verzija | Datum | Autor | Opis izmene |
| --- | --- | --- | --- |
| 1.0 | 04.12.2026 | Projektni tim | Izrada početnog nacrta specifikacije, definisanje osnovnog obima sistema, korisničkih uloga i funkcionalnih zahteva. |
| 1.1 | 05.12.2026 | Projektni tim | Dopuna specifikacije poglavljima 6–10 i Dodatkom A – priprema za sastanak sa Centrom kulture. |
| 1.2 | 09.12.2026 | Projektni tim | Dopuna sa 15 funkcionalnih zahteva, revizija prioriteta, plaćanja i kriterijuma prihvatanja. |

# 1. UVOD

## 1.1. Svrha sistema

Svrha projekta je razvoj informacionog sistema za rad sa bioskopskim kartama u okviru Centra kulture.

Predloženi sistem treba da omogući jednostavno, pouzdano i efikasno upravljanje bioskopskim projekcijama, prodajom karata i evidencijom slobodnih mesta.

Sistem će omogućiti posetiocima da putem interneta pregledaju dostupne projekcije i kupe elektronske karte bez obaveznog kreiranja korisničkog naloga. Pored onlajn kupovine, biće omogućena i prodaja karata na fizičkoj blagajni putem naloga operatera.

Administrator će imati mogućnost upravljanja rasporedom projekcija, korisničkim nalozima zaposlenih i njihovim ovlašćenjima.

Poseban značaj sistema ogleda se u sprečavanju izdavanja dve karte za isto mesto na istoj projekciji, automatskom ažuriranju broja slobodnih mesta i smanjenju administrativnog opterećenja zaposlenih.

## 1.2. Namenjenost specifikacije

Ova specifikacija namenjena je:

- Članovima projektnog tima koji učestvuju u analizi, projektovanju, razvoju i testiranju sistema.
- Nastavniku predmeta Razvoj softverskih proizvoda.
- Predstavnicima Centra kulture koji učestvuju u definisanju poslovnih potreba.
- Budućim administratorima i operaterima sistema.
- Osobama koje će vršiti proveru ispunjenosti definisanih zahteva.

Dokument predstavlja osnovu za dogovor o funkcionalnostima sistema i služi kao referenca tokom njegovog razvoja i testiranja.

## 1.3. Obim sistema

Sistem predviđa tri osnovne kategorije korisnika:

- Posetilac – pregled dostupnih filmova i projekcija, izbor mesta i kupovina karata putem interneta bez kreiranja naloga.
- Operater – prijava na sistem, prodaja karata na blagajni i pregled dostupnosti mesta.
- Administrator – upravljanje projekcijama, rasporedom i nalozima zaposlenih, kao i dodela korisničkih uloga.

Sistem će koristiti centralizovanu evidenciju projekcija i prodatih karata. Sve promene broja slobodnih mesta biće automatski evidentirane.

Za realizaciju onlajn kupovine predviđena je integracija sa spoljnim servisom za plaćanje. Nakon uspešno izvršenog plaćanja, sistem generiše elektronske karte sa jedinstvenim oznakama i QR kodovima.

## 1.4. Izvori informacija

Pošto u ovoj fazi projekta nije obavljen zvaničan sastanak sa predstavnicima Centra kulture, specifikacija je izrađena na osnovu sledećih pretpostavljenih izvora:

- Opšte prakse rada bioskopskih blagajni.
- Analize potreba posetilaca koji kupuju karte putem interneta.
- Uobičajenih načina upravljanja bioskopskim projekcijama.
- Pretpostavki projektnog tima o organizaciji rada Centra kulture.

## 1.5. Rečnik pojmova

| Pojam | Definicija |
| --- | --- |
| Film | Audiovizuelni sadržaj koji se prikazuje u bioskopu. Film predstavlja sadržaj, nezavisno od datuma i vremena prikazivanja. |
| Projekcija | Konkretno prikazivanje određenog filma u određenoj bioskopskoj sali, na određen datum i u određeno vreme. Jedan film može imati više projekcija. |
| Karta | Elektronska ili fizički odštampana potvrda koja posetiocu omogućava pristup određenoj projekciji i rezervisanom mestu. |
| Posetilac | Osoba koja pregledava ponudu i kupuje bioskopsku kartu, bez obaveze kreiranja korisničkog naloga. |
| Operater | Zaposleni koji se prijavljuje na sistem i obavlja prodaju karata na fizičkoj blagajni. |
| Administrator | Zaposleni sa najvišim nivoom ovlašćenja za upravljanje sistemom, projekcijama i nalozima zaposlenih. |
| Servis za plaćanje | Spoljni elektronski servis koji obrađuje i potvrđuje transakcije prilikom onlajn kupovine. |
| QR kod | Dvodimenzionalni kod koji sadrži jedinstvenu oznaku elektronske karte i omogućava njenu proveru. |
| Slobodno mesto | Mesto u bioskopskoj sali koje nije prodato niti privremeno zaključano za drugu kupovinu. |
| Privremeno zaključavanje | Vremenski ograničeno zauzimanje mesta tokom procesa plaćanja, kojim se sprečava istovremena prodaja istog mesta. |
| Evidencija prodaje | Zapis o izvršenoj prodaji karte, koji sadrži podatke o projekciji, mestu, ceni, vremenu i načinu prodaje. |

Važno razgraničenje: Film i projekcija nisu isti pojmovi. Na primer, film „Primer filma“ može biti prikazan tri puta: 10. decembra u 18:00, 10. decembra u 20:00 i 11. decembra u 18:00. U sistemu postoji jedan film i tri različite projekcije. Svaka projekcija ima sopstvenu evidenciju slobodnih i prodatih mesta.

# 2. OPIS PROBLEMA

## 2.1. Trenutni način rada

Za potrebe izrade projekta pretpostavlja se da Centar kulture trenutno koristi osnovni ili delimično automatizovan način prodaje bioskopskih karata.

U takvom načinu rada zaposleni informacije o filmovima, terminima i cenama mogu voditi u papirnim evidencijama, Excel tabelama ili drugim jednostavnim dokumentima.

Posetioci informacije o repertoaru dobijaju putem oglasnih tabli, društvenih mreža, telefona ili neposredno na blagajni.

Prodaja karata se uglavnom obavlja fizički, tako što posetilac dolazi na blagajnu, saopštava željeni termin i broj karata, a operater proverava dostupnost mesta i izdaje karte.

Onlajn prodaja i prodaja na blagajni mogu biti vođene u odvojenim evidencijama.

Ovakav način rada može funkcionisati kada je broj projekcija i posetilaca mali, ali postaje manje efikasan sa povećanjem broja posetilaca i projekcija.

Predloženi informacioni sistem treba da objedini evidenciju i prodaju karata u jednu centralizovanu platformu.

## 2.2. Uočeni problemi i posledice

### Problem 1: Duplo izdavanje istog mesta

**Opis problema:** Ukoliko se prodaja karata na blagajni i onlajn prodaja vode u odvojenim evidencijama, može se dogoditi da dva korisnika istovremeno kupe kartu za isto mesto na istoj projekciji. Na primer, posetilac pokušava da kupi poslednje slobodno mesto putem interneta, dok operater u isto vreme izdaje kartu za to mesto na blagajni.

**Posledice:**

- Dve osobe mogu dobiti kartu za isto mesto.
- Dolazi do neprijatnih situacija prilikom ulaska u bioskopsku salu.
- Zaposleni moraju ručno rešavati nastali problem.
- Smanjuje se poverenje posetilaca u sistem prodaje.

### Problem 2: Ručno brojanje preostalih karata

**Opis problema:** Ukoliko se broj prodatih karata evidentira ručno, zaposleni moraju dodatno proveravati koliko je mesta ostalo slobodno za svaku projekciju. Na primer, ako bioskopska sala ima 60 mesta, a prodato je 43 karte, potrebno je izračunati da je ostalo 17 slobodnih mesta. Ukoliko se prodaja ne evidentira odmah ili se napravi greška prilikom unosa, podaci mogu postati netačni.

**Posledice:**

- Povećava se mogućnost ljudske greške.
- Operater troši dodatno vreme na proveru evidencije.
- Posetioci mogu dobiti netačnu informaciju o dostupnosti karata.
- Organizacija projekcija postaje komplikovanija.

### Problem 3: Gužve na blagajni

**Opis problema:** Ako se prodaja karata obavlja isključivo ili pretežno na fizičkoj blagajni, posetioci moraju dolaziti u Centar kulture kako bi proverili termine, izabrali projekciju i kupili karte. Operater pritom ručno proverava raspoloživost mesta i evidentira prodaju.

**Posledice:**

- Formiraju se redovi na blagajni.
- Produžava se vreme potrebno za kupovinu jedne karte.
- Posetioci nemaju mogućnost kupovine u bilo koje vreme.
- Operateri imaju veće administrativno opterećenje.
- Smanjuje se efikasnost rada blagajne.

# 3. KATEGORIJE KORISNIKA

Sistem predviđa tri osnovne kategorije korisnika: posetioca, operatera i administratora. Svaka kategorija ima različite potrebe, ovlašćenja i nivo pristupa funkcionalnostima sistema.

## 3.1. Posetilac

**Opis uloge:** Posetilac je osoba koja želi da pogleda bioskopski repertoar i kupi jednu ili više karata za određenu projekciju. Posetilac ne mora da poseduje korisnički nalog niti da prolazi kroz proces registracije. Kupovina se obavlja kao gost, uz unos minimalnih podataka potrebnih za realizaciju transakcije i dostavljanje elektronskih karata.

### Mehanizam onlajn kupovine bez naloga

1. Posetilac otvara javnu stranicu sistema.
2. Pregleda dostupne filmove i projekcije.
3. Bira željenu projekciju i konkretna slobodna sedišta prema oznaci reda i broju sedišta.
4. Unosi ime i prezime, kao i adresu elektronske pošte.
5. Sistem prikazuje pregled kupovine i ukupan iznos.
6. Posetilac potvrđuje kupovinu i prelazi na servis za plaćanje.
7. Sistem privremeno zaključava odabrana mesta tokom procesa plaćanja.
8. Nakon uspešne potvrde transakcije, sistem generiše elektronsku kartu za svako kupljeno mesto.
9. Na unetu adresu elektronske pošte šalje se poruka sa kartama u obliku QR kodova i jedinstvenih oznaka.
10. Posetilac može sačuvati elektronsku kartu na telefonu ili je odštampati.

### Potrebe

- Pregled aktuelnog repertoara.
- Pregled datuma i vremena projekcija.
- Informacija o broju preostalih mesta.
- Jednostavna kupovina bez registracije.
- Sigurno elektronsko plaćanje.
- Automatsko dobijanje karata putem elektronske pošte.
- Mogućnost prikazivanja QR koda prilikom ulaska u bioskop.

### Ovlašćenja

- Pregled javno dostupnih filmova i projekcija.
- Pokretanje procesa kupovine.
- Unos podataka potrebnih za kupovinu.
- Plaćanje putem servisa za plaćanje.
- Prijem i čuvanje elektronskih karata.

Posetilac nema mogućnost pristupa administrativnom delu sistema, pregleda podataka drugih posetilaca ili menjanja rasporeda projekcija.

### Očekivano predznanje

Osnovno poznavanje korišćenja interneta, internet pregledača i elektronske pošte. Nije potrebno posebno tehničko znanje.

### Učestalost korišćenja

Povremena upotreba, najčešće prilikom planiranja odlaska u bioskop i kupovine karata.

## 3.2. Operater

**Opis uloge:** Operater je zaposleni u Centru kulture koji je zadužen za rad na fizičkoj blagajni. Za razliku od posetioca, operater mora imati svoj korisnički nalog i prijaviti se u sistem pomoću korisničkog imena i lozinke. Svaka aktivnost operatera koja menja podatke sistema mora biti povezana sa njegovim nalogom. Na taj način omogućava se praćenje odgovornosti i istorije prodaje.

### Potrebe

- Brza prijava i odjava sa sistema.
- Pregled rasporeda projekcija.
- Provera broja slobodnih mesta.
- Prodaja karata na blagajni.
- Evidentiranje broja izdatih karata.
- Pregled osnovnih informacija o izvršenim prodajama.
- Jasna informacija kada određena projekcija nema slobodnih mesta.

### Ovlašćenja

- Prijava i odjava sa sistema.
- Pregled dostupnih filmova i projekcija.
- Pregled slobodnih mesta za određenu projekciju.
- Izdavanje karata na blagajni.
- Evidentiranje izvršene prodaje.
- Pregled evidencije sopstvenih aktivnosti.

Operater nema ovlašćenja da kreira korisničke naloge zaposlenih, menja uloge zaposlenih, deaktivira korisničke naloge, menja administratorska podešavanja niti samostalno kreira ili menja raspored projekcija.

### Očekivano predznanje

Osnovno poznavanje rada na računaru, korišćenja internet pregledača i rada sa jednostavnim poslovnim aplikacijama.

### Učestalost korišćenja

Svakodnevna upotreba tokom radnog vremena blagajne, naročito pre i tokom održavanja projekcija.

## 3.3. Administrator

**Opis uloge:** Administrator je korisnik sa najvišim nivoom ovlašćenja u sistemu. Njegova odgovornost je organizacija rada sistema, upravljanje bioskopskim repertoarom i kontrola pristupa zaposlenih. Administrator se prijavljuje na sistem pomoću svog korisničkog naloga.

### Potrebe

- Kreiranje i uređivanje podataka o filmovima.
- Kreiranje i upravljanje rasporedom projekcija.
- Definisanje datuma, vremena i sale.
- Praćenje dostupnosti projekcija.
- Kreiranje naloga zaposlenih.
- Dodeljivanje korisničkih uloga.
- Deaktiviranje naloga zaposlenih.
- Kontrola pristupa sistemu.
- Pregled evidencije aktivnosti zaposlenih.

### Ovlašćenja

- Prijava i odjava sa sistema.
- Kreiranje novih filmova i izmena postojećih podataka.
- Kreiranje, izmena i otkazivanje projekcija.
- Upravljanje rasporedom bioskopske sale.
- Definisanje osnovnih cena karata.
- Kreiranje naloga operatera i drugih zaposlenih.
- Dodeljivanje i menjanje korisničkih uloga.
- Deaktiviranje i ponovno aktiviranje naloga.
- Pregled evidencije prodaje i aktivnosti zaposlenih.
- Upravljanje administrativnim podešavanjima sistema.

Deaktiviranjem naloga zaposlenog onemogućava se njegova buduća prijava, ali se prethodno evidentirane prodaje i aktivnosti čuvaju.

### Očekivano predznanje

Dobro poznavanje rada na računaru, poslovnih aplikacija i osnovnih principa upravljanja korisničkim nalozima. Poželjno je poznavanje organizacije bioskopskih projekcija.

### Učestalost korišćenja

Redovna, ali ne nužno svakodnevna upotreba. Najčešće prilikom kreiranja repertoara, organizacije rasporeda i upravljanja zaposlenima.

# 4. OPIS PROIZVODA

## 4.1. Glavne celine sistema

1. Javni deo sistema. Omogućava posetiocima pregled filmova, dostupnih projekcija, termina i osnovnih informacija o cenama.
2. Modul za onlajn kupovinu. Omogućava posetiocu kupovinu karata bez registracije, unos potrebnih podataka, pregled ukupne cene i pokretanje plaćanja.
3. Modul za upravljanje mestima. Vodi evidenciju ukupnog broja mesta, prodatih mesta, slobodnih mesta i privremeno zaključanih mesta za svaku projekciju.
4. Modul za rad na blagajni. Omogućava operateru prijavu, pregled projekcija, proveru dostupnosti i izdavanje karata.
5. Administrativni modul. Omogućava administratoru kreiranje filmova, organizaciju rasporeda projekcija, upravljanje nalozima zaposlenih i dodelu uloga.
6. Modul za elektronske karte. Generiše jedinstvenu elektronsku kartu za svako kupljeno ili izdato mesto. Karta sadrži osnovne informacije o projekciji i jedinstveni QR kod.
7. Modul za plaćanje. Komunicira sa spoljnim servisom za plaćanje, proverava rezultat transakcije i omogućava potvrdu ili prekid kupovine.

## 4.2. Funkcionalnosti u obimu prve verzije (IN-SCOPE)

### 1. Upravljanje filmovima, projekcijama i dostupnošću mesta

Evidencija filmova; kreiranje i prikaz rasporeda projekcija; evidencija kapaciteta bioskopske sale; automatsko računanje slobodnih i prodatih mesta.

### 2. Prodaja bioskopskih karata

Onlajn kupovina bez korisničkog naloga; privremeno zaključavanje mesta tokom plaćanja; izdavanje karata na fizičkoj blagajni; generisanje jedinstvenih elektronskih karata sa QR kodovima; dostavljanje karata putem elektronske pošte.

### 3. Upravljanje zaposlenima i pristupom sistemu

Prijava i odjava operatera i administratora; kreiranje i upravljanje nalozima zaposlenih; dodela korisničkih uloga; provera ovlašćenja pri pristupu funkcionalnostima.

## 4.3. Funkcionalnosti van obima prve verzije (OUT-OF-SCOPE)

### 1. Program članstva i sistem nagrađivanja

Sistem neće sadržati korisničke naloge za posetioce, sakupljanje bodova, popuste na osnovu istorije kupovine niti posebne programe lojalnosti.

### 2. Mobilna aplikacija

Neće se razvijati posebna Android ili iOS aplikacija. Posetioci će sistem koristiti putem internet pregledača, preko računara, tableta ili mobilnog telefona.

### 3. Napredni sistem kontrole ulaska i izveštavanja

Prva verzija neće sadržati integraciju sa fizičkim skenerima na ulazu, automatsku validaciju karata putem posebnih uređaja niti napredne finansijske i statističke izveštaje.

## 4.4. Pregled kupovine pre plaćanja – Posetilac

**Opis ekrana**  
Posetilac vidi naziv filma, datum i vreme projekcije, salu, oznake izabranih sedišta, broj karata, cenu jedne karte i ukupan iznos za plaćanje.

**Opis rada**  
Posetilac bira projekciju i na rasporedu sale označava željena slobodna sedišta. Oznake redova i brojevi sedišta omogućavaju mu da pronađe konkretna mesta. Slobodna, privremeno zaključana i prodata mesta jasno se razlikuju. Dostupnost svakog sedišta vodi se zasebno za svaku projekciju.

Posetilac unosi ime, prezime i adresu elektronske pošte, a zatim proverava podatke o kupovini. Broj karata odgovara broju izabranih sedišta.

**Ukupan iznos** = broj karata × cena jedne karte.

Ako posetilac izabere sedišta E4 i E5, a cena jedne karte je 400 RSD, pregled kupovine prikazuje dve karte i ukupan iznos od 800 RSD.

Kada posetilac izabere „NASTAVI NA PLAĆANJE“, ponovo se proverava dostupnost svih izabranih sedišta. Ako su sva slobodna, zaključavaju se na 10 minuta i počinje odbrojavanje. Ako je neko sedište u međuvremenu zauzeto, posetilac dobija poruku „Izabrano mesto više nije dostupno“ i može da promeni izbor.

Onlajn kupovina završava se isključivo elektronskim plaćanjem. Nakon potvrde uspešnog plaćanja izabrana sedišta postaju prodata za tu projekciju. Ako servis odbije plaćanje, sedišta se oslobađaju najkasnije 5 sekundi od prijema potvrde o odbijanju. Ako kupovina ne bude završena u roku od 10 minuta, sedišta se oslobađaju po isteku tog roka.

**Zadatak koji korisnik završava**  
Posetilac proverava izabrana sedišta, kontakt podatke i ukupan iznos, a zatim potvrđuje prelazak na plaćanje.

## 4.5. Izdavanje karata na blagajni – Operater

**Opis ekrana**  
Operater bira projekciju i pregleda raspored numerisanih sedišta. Za izabranu projekciju vidi kapacitet sale, broj prodatih, privremeno zaključanih i slobodnih mesta, kao i oznake izabranih sedišta i ukupan iznos za naplatu.

<img width="1247" height="410" alt="Lav prodaje karte" src="https://github.com/user-attachments/assets/0f986423-1914-4eba-b789-0b465a58d8e3" />

**Opis rada**  
Operater se prijavljuje svojim nalogom i bira film i termin projekcije. Na rasporedu sale proverava koja su sedišta slobodna i u dogovoru sa posetiocem bira konkretna mesta. Privremeno zaključana i prodata sedišta nisu dostupna za izbor.

**Broj slobodnih mesta** = kapacitet sale − broj prodatih mesta − broj privremeno zaključanih mesta.

Ako sala ima 60 mesta, a za izabranu projekciju je prodato 47 mesta i nijedno nije zaključano, preostaje 13 slobodnih mesta.

Kada operater potvrdi izdavanje, ponovo se proverava dostupnost izabranih sedišta. Ako je neko od njih u međuvremenu zaključano ili prodato, izdavanje se odbija i operater dobija poruku „Izabrano mesto više nije dostupno“. Ako nema dovoljno slobodnih mesta za traženi broj karata, operater dobija obaveštenje o nedovoljnom broju mesta.

Nakon uspešnog izdavanja prodaja se evidentira pod nalogom operatera. Izabrana sedišta dobijaju status prodatih mesta samo za tu projekciju, a broj slobodnih mesta se ažurira. Za svako sedište generiše se posebna karta sa oznakom sedišta, jedinstvenom oznakom karte i QR kodom.

**Zadatak koji korisnik završava**  
Operater izdaje karte za sedišta koja je posetilac izabrao i predaje mu karte.

## 4.5. Izdavanje karata na blagajni – Operater

**Opis ekrana:** Ekran je namenjen operaterima koji rade na fizičkoj blagajni. Omogućava izbor projekcije, proveru preostalih mesta, unos broja karata i potvrdu izdavanja.

<img width="1247" height="410" alt="Lav prodaje karte" src="https://github.com/user-attachments/assets/0f986423-1914-4eba-b789-0b465a58d8e3" />

**Opis rada:** Operater se prvo prijavljuje na sistem svojim korisničkim nalogom. Nakon toga bira projekciju za koju posetilac želi da kupi karte. Sistem prikazuje ukupan kapacitet sale, broj već izdatih karata, broj privremeno zaključanih mesta i broj trenutno slobodnih mesta.

Primer: Ukupan kapacitet je 60 mesta, izdate su 43 karte, privremeno je zaključano 0 mesta, pa je broj slobodnih mesta 17.

Slobodna mesta = Ukupan kapacitet − Izdate karte − Privremeno zaključana mesta.

Operater unosi broj karata i potvrđuje izdavanje. Aplikacija ponovo proverava dostupnost u trenutku potvrde. Ako je broj traženih karata veći od broja slobodnih mesta, izdavanje se odbija i prikazuje se odgovarajuća poruka.

Nakon uspešne potvrde, aplikacija evidentira prodaju, povezuje je sa nalogom operatera i generiše jedinstvenu elektronsku kartu za svako mesto.

**Zadatak koji korisnik završava:** Operater završava prodaju karata na fizičkoj blagajni, potvrđuje raspoloživost mesta i evidentira izdavanje karata pod svojim korisničkim nalogom.

# 5. FUNKCIONALNI ZAHTEVI

Funkcionalni zahtevi opisuju radnje posetioca, operatera i administratora, kao i pravila prodaje i izdavanja karata. Svaki zahtev ima jedinstvenu oznaku, opis obaveze, izvor ili razlog, prioritet prema metodi MoSCoW i merljiv kriterijum prihvatanja.

## 5.1. Lista funkcionalnih zahteva FR-01 – FR-30

### FR-01 – Prikaz dostupnih filmova i projekcija

**Opis obaveze**  
Posetilac može da pregleda sve aktivne filmove i njihove dostupne projekcije. Za svaki film vidi naziv, kratak opis i dostupne termine. Uz svaku projekciju prikazuju se datum, vreme, sala i cena karte.

**Izvor/razlog**  
Potreba posetioca da pre kupovine dobije informacije o bioskopskom repertoaru.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Kada administrator unese film i najmanje jednu aktivnu projekciju, posetilac na javnoj stranici može da pronađe taj film, pročita opis i vidi datum, vreme, salu i cenu karte za svaku dostupnu projekciju.

### FR-02 – Prikaz preostalih mesta

**Opis obaveze**  
Uz svaku projekciju automatski se prikazuje broj slobodnih mesta. Broj slobodnih mesta jednak je kapacitetu sale umanjenom za broj izdatih karata i broj privremeno zaključanih mesta.

**Izvor/razlog**  
Potreba za tačnom evidencijom dostupnosti i sprečavanjem prodaje već zauzetih mesta.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Za projekciju u sali sa 60 mesta izdate su 43 karte. Ako nema privremeno zaključanih mesta, prikazani broj slobodnih mesta mora biti 17. Nakon izdavanja još jedne karte taj broj se automatski smanjuje na 16.

### FR-03 – Onlajn kupovina bez korisničkog naloga

**Opis obaveze**  
Posetilac može da kupi karte onlajn bez registracije i prijave. Posetilac bira projekciju, a zatim na rasporedu sale označava slobodna sedišta za željeni broj karata. Za prelazak na plaćanje obavezni su ime, prezime i ispravna adresa elektronske pošte.

**Izvor/razlog**  
Jednostavnija kupovina karata u manje koraka.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Posetilac može da završi kupovinu bez kreiranja naloga i prijavljivanja. Ako izostavi ime ili prezime, ostavi prazno polje za adresu elektronske pošte ili unese neispravnu adresu, ne može da nastavi na plaćanje.

### FR-04 – Privremeno zaključavanje mesta tokom plaćanja

**Opis obaveze**  
Kada posetilac potvrdi prelazak na plaćanje, izabrana mesta se privremeno zaključavaju na 10 minuta. Provera dostupnosti i zaključavanje svih izabranih mesta čine jednu atomsku operaciju. Ako kupovina do isteka tog roka nije uspešno završena, mesta se automatski oslobađaju.

**Izvor/razlog**  
Sprečavanje duplog izdavanja karata prilikom istovremene onlajn prodaje i prodaje na blagajni.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Ako posetilac i operater istovremeno zatraže poslednje slobodno mesto na istoj projekciji, samo jedan od njih može da ga zauzme. Drugi dobija poruku „Izabrano mesto više nije dostupno“. Za isto mesto na istoj projekciji ne smeju biti evidentirane dve karte.

### FR-05 – Oslobađanje mesta nakon neuspešnog ili prekinutog plaćanja

**Opis obaveze**  
Privremeno zaključana mesta se oslobađaju kada servis za plaćanje prijavi neuspešnu transakciju, kada posetilac odustane od kupovine ili kada istekne rok za plaćanje.

**Izvor/razlog**  
Omogućavanje ponovne prodaje mesta koja nisu uspešno plaćena.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Zaključana mesta moraju ponovo biti dostupna najkasnije 5 sekundi od prijema potvrde o neuspešnoj transakciji. Ako posetilac ne završi kupovinu u roku od 10 minuta, mesta se automatski oslobađaju tačno po isteku tog roka.

### FR-06 – Integracija sa servisom za plaćanje

**Opis obaveze**  
Posetilac plaća karte preko spoljnog servisa za plaćanje. Rezultat svake transakcije mora da se proveri. Kupovina se smatra uspešnom tek po prijemu i proveri potvrde servisa o uspešnoj transakciji.

**Izvor/razlog**  
Potreba za bezbednim i pouzdanim obavljanjem onlajn transakcija.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Kada servis potvrdi uspešnu transakciju i potvrda prođe proveru, plaćanje se evidentira i posetilac može da završi kupovinu. Ako transakcija ne uspe ili je servis za plaćanje odbije, karta se ne izdaje.

### FR-07 – Generisanje jedinstvene elektronske karte

**Opis obaveze**  
Nakon uspešne kupovine onlajn ili na blagajni generiše se po jedna elektronska karta za svako kupljeno mesto. Svaka karta je povezana sa konkretnom projekcijom i sadrži jedinstvenu oznaku, QR kod, naziv filma, datum i vreme projekcije i oznaku mesta.

**Izvor/razlog**  
Omogućavanje jasne identifikacije svake karte i sprečavanje duplog korišćenja iste karte.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Za tri kupljena mesta generišu se tačno tri elektronske karte sa tri različite oznake i tri različita QR koda.

### FR-08 – Dostavljanje elektronskih karata posetiocu

**Opis obaveze**  
Nakon uspešne onlajn kupovine sve kupljene elektronske karte šalju se na adresu elektronske pošte koju je posetilac uneo tokom kupovine.

**Izvor/razlog**  
Omogućavanje posetiocu da dobije potvrdu kupovine i sačuva karte bez fizičkog dolaska na blagajnu.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Kada posetilac uspešno kupi dve karte, obe karte se šalju u jednoj poruci na unetu adresu elektronske pošte. Status slanja poruke mora biti evidentiran.

### FR-09 – Izdavanje karata na fizičkoj blagajni

**Opis obaveze**  
Operater na blagajni bira projekciju i konkretna slobodna sedišta za traženi broj karata. Pre potvrde izdavanja ponovo se proverava dostupnost izabranih sedišta. Nakon uspešnog izdavanja karata prodaja se evidentira, a broj slobodnih mesta se ažurira.

**Izvor/razlog**  
Potreba za podrškom prodaji na blagajni i objedinjavanjem svih prodaja u jednu evidenciju.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Ako za projekciju ima 10 slobodnih mesta, operater može da izabere pet slobodnih sedišta i izda pet karata. Nakon potvrde izdavanja ostaje pet slobodnih mesta. U zasebnom pokušaju sa početnih 10 slobodnih mesta, zahtev za 11 karata se odbija, a operater dobija obaveštenje da nema dovoljno slobodnih mesta.

### FR-10 – Prijava zaposlenih

**Opis obaveze**  
Operater i administrator prijavljuju se pomoću korisničkog imena i lozinke. Pri svakoj prijavi proveravaju se uneti podaci i status naloga. Na osnovu korisničke uloge utvrđuju se prava pristupa zaposlenog. Zaposleni sa deaktiviranim nalogom ne može da se prijavi.

**Izvor/razlog**  
Zaštita naloga i ograničavanje pristupa administrativnim funkcijama.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Zaposleni koji unese ispravne podatke za aktivan nalog može da se prijavi i pristupi funkcijama predviđenim za svoju ulogu. Prijava sa pogrešnom lozinkom ili deaktiviranim nalogom mora biti odbijena.

### FR-11 – Odjava zaposlenih

**Opis obaveze**  
Operater i administrator mogu bezbedno da se odjave sa svog naloga. Nakon odjave zaštićene funkcije ostaju nedostupne do ponovne prijave.

**Izvor/razlog**  
Zaštita korisničkih naloga i sprečavanje neovlašćenog korišćenja, naročito na zajedničkim računarima na blagajni.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Kada zaposleni izabere dugme „Odjava“, prikazuje se ekran za prijavu. Ako zatim pokuša da otvori zaštićenu stranicu bez ponovne prijave, ponovo se prikazuje ekran za prijavu.

### FR-12 – Provera korisničkih ovlašćenja

**Opis obaveze**  
Pri svakom pokušaju pristupa zaštićenoj funkciji proverava se uloga prijavljenog korisnika. Administrator može da kreira naloge zaposlenih, menja njihove uloge i deaktivira naloge. Operater nema pristup tim funkcijama.

**Izvor/razlog**  
Zaštita podataka i razdvajanje odgovornosti između operatera i administratora.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Ako prijavljeni operater pokuša da otvori stranicu za kreiranje naloga, pristup se odbija i operater dobija poruku „Nemate ovlašćenje za pristup ovoj funkciji“. Administrator može da otvori istu stranicu. Ovlašćenja se obavezno proveravaju na serverskoj strani i pri direktnom pristupu stranici, čak i kada je odgovarajuća opcija sakrivena u meniju.

### FR-13 – Kreiranje i upravljanje rasporedom projekcija

**Opis obaveze**  
Administrator može da kreira nove projekcije i menja postojeći raspored. Pri unosu nove projekcije administrator bira film, datum, vreme i salu, a zatim određuje cenu karte. Pre čuvanja proverava se da li se termin preklapa sa terminom druge projekcije u istoj sali.

**Izvor/razlog**  
Potreba za centralizovanim upravljanjem bioskopskim repertoarom i sprečavanjem organizacionih grešaka.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Kada administrator unese sve obavezne podatke i izabere slobodan termin, može da sačuva projekciju. Ako se termin preklapa sa drugom projekcijom u istoj sali, kreiranje projekcije se odbija. Nova aktivna projekcija mora biti vidljiva na javnoj stranici.

### FR-14 – Upravljanje nalozima zaposlenih

**Opis obaveze**  
Administrator može da kreira naloge zaposlenih, dodeljuje korisničke uloge, menja podatke i deaktivira postojeće naloge. Svaki nalog mora imati odgovarajuću ulogu. Nakon deaktivacije naloga zaposleni više ne može da se prijavi, a istorija njegovih aktivnosti ostaje sačuvana.

**Izvor/razlog**  
Potreba za kontrolisanim pristupom i jednostavnim upravljanjem nalozima zaposlenih.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Administrator može da kreira novi nalog, dodeli mu ulogu operatera i sačuva podatke. Kada administrator deaktivira taj nalog, operater više ne može da se prijavi. Sve njegove prethodno evidentirane prodaje ostaju sačuvane i povezane sa tim nalogom.

### FR-15 – Upravljanje podacima o filmovima

**Opis obaveze**  
Administrator može da doda film i da izmeni njegov naziv, opis i trajanje. Trajanje filma mora biti pozitivan broj minuta.

**Izvor/razlog**  
Priprema repertoara i provera preklapanja termina.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Administrator može da sačuva film koji traje 120 minuta. Ako unese trajanje od 0 minuta, unos se odbija.

### FR-16 – Pretraga filmova po nazivu

**Opis obaveze**  
Posetilac može da pretražuje aktivne filmove po celom nazivu ili njegovom delu. Pretraga ne razlikuje velika i mala slova.

**Izvor/razlog**  
Brže pronalaženje sadržaja.

**Prioritet**  
Should Have.

**Kriterijum prihvatanja**  
Kada posetilac unese „primer“, rezultati pretrage sadrže film „Primer filma“, dok se film „Drugi film“ ne prikazuje.

### FR-17 – Filtriranje projekcija po datumu

**Opis obaveze**  
Posetilac može da izabere datum i pregleda samo aktivne projekcije za taj dan.

**Izvor/razlog**  
Lakše planiranje posete.

**Prioritet**  
Should Have.

**Kriterijum prihvatanja**  
Kada posetilac izabere 15.12.2026. kao datum projekcije, vidi samo aktivne projekcije tog dana. U rezultatima nema projekcija za 16.12.2026.

### FR-18 – Pregled ukupne cene pre plaćanja

**Opis obaveze**  
Pre potvrde kupovine posetilac vidi naziv filma, termin projekcije, broj karata, cenu jedne karte i ukupan iznos u RSD.

**Izvor/razlog**  
Transparentnost naplate.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Ako posetilac izabere tri karte po 400 RSD, pre prelaska na plaćanje vidi ukupan iznos od 1.200 RSD.

### FR-19 – Označavanje rasprodatih projekcija

**Opis obaveze**  
Projekcija dobija oznaku „Rasprodato“ kada su sva mesta prodata. Kupovina je onemogućena dok nema slobodnih mesta.

**Izvor/razlog**  
Jasna informacija o dostupnosti.

**Prioritet**  
Should Have.

**Kriterijum prihvatanja**  
Kada je prodato svih 60 mesta u sali, uz projekciju se prikazuje oznaka „Rasprodato“, a dugme za kupovinu je onemogućeno.

### FR-20 – Prikaz preostalog vremena za plaćanje

**Opis obaveze**  
Posetilac tokom plaćanja vidi koliko je vremena preostalo do isteka desetominutnog zaključavanja mesta.

**Izvor/razlog**  
Smanjenje neizvesnosti tokom kupovine.

**Prioritet**  
Should Have.

**Kriterijum prihvatanja**  
Na početku plaćanja odbrojavanje kreće od 10:00. Ako posetilac ne završi plaćanje do isteka roka, dobija obaveštenje da je vreme za plaćanje isteklo.

### FR-21 – Preuzimanje elektronske karte

**Opis obaveze**  
Posetilac može odmah nakon potvrđenog plaćanja da preuzme sve kupljene karte u PDF formatu.

**Izvor/razlog**  
Dostupnost karata nezavisno od elektronske pošte.

**Prioritet**  
Should Have.

**Kriterijum prihvatanja**  
Pre potvrde plaćanja posetilac ne može da preuzme karte. Nakon uspešne kupovine dve karte PDF dokument sadrži jedinstvene oznake i QR kodove obe karte.

### FR-22 – Štampanje karata na blagajni

**Opis obaveze**  
Operater može da otvori prikaz za štampu već izdatih karata bez ponovnog evidentiranja prodaje.

**Izvor/razlog**  
Podrška fizičkoj prodaji.

**Prioritet**  
Should Have.

**Kriterijum prihvatanja**  
Kada operater ponovo otvori prikaz za štampu iste karte, broj prodatih mesta i oznaka karte ostaju nepromenjeni.

### FR-23 – Evidencija kanala prodaje

**Opis obaveze**  
Za svaku završenu prodaju beleže se vreme prodaje, projekcija, broj karata, iznos i kanal prodaje. Za prodaju na blagajni beleži se i nalog operatera koji je izdao karte.

**Izvor/razlog**  
Sledljivost prodaje.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Zapisi o jednoj onlajn prodaji i jednoj prodaji na blagajni imaju različite oznake kanala. Zapis o prodaji na blagajni sadrži i identifikator operatera.

### FR-24 – Pregled prodaje po projekciji

**Opis obaveze**  
Administrator može da pregleda broj prodatih karata i ukupan evidentirani iznos za izabranu projekciju.

**Izvor/razlog**  
Kontrola prodaje.

**Prioritet**  
Should Have.

**Kriterijum prihvatanja**  
Ako je za izabranu projekciju prodato pet karata po 400 RSD, administrator u pregledu vidi pet prodatih karata i ukupan iznos od 2.000 RSD.

### FR-25 – Dnevni pregled prodaje

**Opis obaveze**  
Administrator može da izabere datum i pregleda ukupan broj prodatih karata i ukupan iznos prodaje za taj dan. Za svaki kanal prodaje posebno su prikazani broj karata i iznos prodaje.

**Izvor/razlog**  
Jednostavan završetak radnog dana.

**Prioritet**  
Should Have.

**Kriterijum prihvatanja**  
Ako su istog dana dve karte prodate onlajn, a tri na blagajni, administrator vidi ukupno pet prodatih karata. Pregled prikazuje dve karte za onlajn prodaju i tri za blagajnu, sa odgovarajućim iznosima. Zbir iznosa po kanalima jednak je ukupnom dnevnom iznosu.

### FR-26 – Pregled sopstvenih prodaja

**Opis obaveze**  
Operater može da pregleda prodaje evidentirane pod svojim nalogom i da ih filtrira po datumu.

**Izvor/razlog**  
Lakša provera rada blagajne.

**Prioritet**  
Should Have.

**Kriterijum prihvatanja**  
Ako operateri A i B istog dana izdaju po jednu kartu, operater A za taj datum vidi samo svoju prodaju.

### FR-27 – Ponovno slanje elektronskih karata

**Opis obaveze**  
Administrator može ponovo da pošalje postojeće karte na adresu elektronske pošte koju je kupac uneo pri kupovini i da pregleda status slanja.

**Izvor/razlog**  
Rešavanje problema sa dostavom.

**Prioritet**  
Should Have.

**Kriterijum prihvatanja**  
Posle ponovnog slanja oznake karata i broj prodatih mesta ostaju nepromenjeni. Administrator može da proveri status ponovnog slanja.

### FR-28 – Zatvaranje prodaje za započete projekcije

**Opis obaveze**  
Od trenutka početka projekcije posetilac više ne može da započne novu onlajn kupovinu, a operater ne može da izda nove karte za tu projekciju.

**Izvor/razlog**  
Sprečavanje prodaje za neaktuelne termine.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Ako projekcija počinje u 20:00 i ima slobodnih mesta, prodaja je u 19:59 dostupna na oba kanala. Tačno u 20:00 oba kanala odbijaju novu prodaju. Isti pokušaj u 20:01 takođe mora biti odbijen na oba kanala.

### FR-29 – Evidencija administrativnih izmena

**Opis obaveze**  
Za svaku izmenu podataka o filmu, projekciji ili nalogu beleže se nalog korisnika koji je izvršio izmenu, vreme izmene, vrsta izmene i identifikator izmenjenog zapisa. Administrator može da pregleda evidenciju izmena.

**Izvor/razlog**  
Odgovornost i praćenje promena.

**Prioritet**  
Should Have.

**Kriterijum prihvatanja**  
Kada administrator promeni naziv filma, novi zapis u evidenciji sadrži njegov nalog, vreme izmene, podatak da je promenjen naziv filma i identifikator filma.

### FR-30 – Izbor numerisanih sedišta

**Opis obaveze**  
Posetilac prilikom onlajn kupovine i operater prilikom izdavanja karata na blagajni mogu da izaberu konkretna slobodna sedišta za željenu projekciju. Raspored sedišta prikazuje oznake redova i brojeve sedišta. Na njemu se jasno razlikuju slobodna, privremeno zaključana i prodata mesta.

**Izvor/razlog**  
Omogućavanje izbora željenog sedišta i sprečavanje prodaje istog sedišta većem broju posetilaca za istu projekciju.

**Prioritet**  
Must Have.

**Kriterijum prihvatanja**  
Ako su sedišta E4 i E5 slobodna za izabranu projekciju, posetilac može da izabere oba sedišta i nastavi kupovinu. Nakon uspešnog plaćanja oba sedišta dobijaju status prodatih mesta. Za istu projekciju više ih ne mogu izabrati ni drugi posetioci ni operater na blagajni. Dostupnost tih sedišta za druge projekcije ostaje nepromenjena.


# 6. PRETPOSTAVKE I OGRANIČENJA

Ovo poglavlje definiše pretpostavke na kojima se zasniva razvoj sistema, kao i ograničenja koja mogu uticati na njegovu realizaciju. Pošto zvaničan sastanak sa predstavnicima Centra kulture još nije obavljen, navedene pretpostavke predstavljaju početne odluke projektnog tima i biće potvrđene nakon sastanka 11. decembra 2026. godine.

## 6.1. Pretpostavke

- P-01 – Jedinstvena evidencija projekcija: Pretpostavlja se da će sve projekcije, bez obzira na kanal prodaje, biti evidentirane u jednom centralizovanom sistemu. Onlajn prodaja i prodaja na fizičkoj blagajni koristiće istu evidenciju slobodnih, prodatih i privremeno zaključanih mesta.
- P-02 – Numeracija mesta: Projektom je predviđeno da bioskopska sala ima numerisana sedišta. Svako sedište identifikuje se oznakom reda i brojem sedišta (npr. E4, E5). Posetilac prilikom onlajn kupovine i operater prilikom izdavanja karata na blagajni biraju konkretna slobodna sedišta. Dostupnost svakog sedišta evidentira se zasebno za svaku projekciju.
- P-03 – Način naplate: Pretpostavlja se da će se stvarno onlajn plaćanje obavljati preko spoljnog Servisa za plaćanje. Za školski model i testiranje koristiće se simulirani Servis za plaćanje bez stvarnog prenosa novca.
- P-04 – Elektronske karte: Pretpostavlja se da posetilac nakon uspešne onlajn kupovine dobija elektronske karte na unetu adresu elektronske pošte. Svaka karta sadržaće jedinstvenu oznaku i QR kod.
- P-05 – Upravljanje nalozima: Administrator je odgovoran za kreiranje, izmenu, deaktivaciju i ponovno aktiviranje naloga zaposlenih. Operater nema mogućnost samostalnog kreiranja naloga niti menjanja korisničkih uloga.
- P-06 – Rad na blagajni: Pretpostavlja se da Operater koristi računar sa internet pregledačem i pristupom sistemu. Svaka prodaja na blagajni evidentira se pod nalogom prijavljenog Operatera.

## 6.2. Ograničenja

- O-01 – Ograničen obim prve verzije: Prva verzija obuhvata osnovno upravljanje filmovima, projekcijama, mestima, prodajom karata i korisničkim nalozima. Programi lojalnosti i posebna mobilna aplikacija nisu deo prve verzije.
- O-02 – Integracija sa Servisom za plaćanje: U školskom modelu neće se koristiti stvarni bankarski ili platni podaci. Potpuna integracija sa stvarnim servisom zahteva pristupne podatke, tehničku dokumentaciju i odobrenje pružaoca usluge.
- O-03 – Kontrola ulaska: Prva verzija neće biti povezana sa fizičkim skenerima na ulazu. QR kod služi za identifikaciju elektronske karte, ali automatska kontrola posebnim uređajima nije predviđena.
- O-04 – Internet veza: Onlajn kupovina i pristup centralizovanoj evidenciji zahtevaju dostupnu internet vezu. U slučaju prekida veze sistem neće moći pouzdano da izvršava nove onlajn transakcije.
- O-05 – Resursi projektnog tima: Razvoj se obavlja u okviru školskog projekta, uz ograničeno vreme, broj članova tima i dostupnu opremu. Prednost će imati funkcionalnosti prioriteta Must Have.

## 6.3. Otvorena pitanja

Za svako otvoreno pitanje naveden je izvor odgovora i mogući uticaj na obim projekta. Odgovori se prikupljaju na sastanku sa Centrom kulture.

| Oznaka | Otvoreno pitanje | Ko daje odgovor | Uticaj na obim projekta |
| --- | --- | --- | --- |
| OP-01 | Kako su označeni redovi u bioskopskoj sali i koliko sedišta ima svaki red? | Uprava Centra kulture | Odgovor je potreban za tačan prikaz rasporeda sedišta prilikom kupovine karata. |
| OP-02 | Kako se karte proveravaju na ulazu? | Zaposleni na ulazu / blagajni | Određuje da li je dovoljna vizuelna provera QR koda ili je potrebna dodatna funkcionalnost. |
| OP-03 | Koji način plaćanja se koristi ili planira za onlajn kupovinu? | Uprava Centra kulture | Određuje da li se planira stvarna integracija ili je simulacija dovoljna za školsku verziju. |
| OP-04 | Ko određuje cenu karata i postoje li različite kategorije cena? | Uprava / zaposleni na blagajni | Može zahtevati proširenje funkcionalnosti za definisanje cena. |
| OP-05 | Da li je moguće otkazati projekciju nakon početka prodaje? | Uprava Centra kulture | Određuje pravila otkazivanja i postupanje sa već prodatim kartama. |
| OP-06 | Da li su potrebni dnevni izveštaji o prodaji? | Uprava / zaposleni na blagajni | Može zahtevati proširenje evidencije prodaje i izveštavanja. |

# 7. KVALITET I PROVERE

Testiranje ima za cilj da potvrdi da sistem radi u skladu sa funkcionalnim i nefunkcionalnim zahtevima. Posebna pažnja posvećuje se sprečavanju duplog izdavanja karata, tačnosti evidencije slobodnih mesta, korisničkim ovlašćenjima i obradi rezultata plaćanja.

## 7.1. Obim testiranja

- Prikaz filmova i projekcija.
- Prikaz slobodnih, prodatih i privremeno zaključanih mesta.
- Onlajn kupovina bez korisničkog naloga.
- Privremeno zaključavanje i oslobađanje mesta.
- Komunikacija sa simuliranim Servisom za plaćanje.
- Generisanje i dostavljanje elektronskih karata.
- Izdavanje karata na fizičkoj blagajni.
- Prijava, odjava i provera korisničkih ovlašćenja.
- Upravljanje projekcijama i nalozima zaposlenih.

## 7.2. Nivoi provere

Jedinično testiranje (Unit testing): Proveravaju se pojedinačne funkcije i moduli, kao što su izračunavanje slobodnih mesta, obračun cene, generisanje oznake karte, validacija podataka i provera uloge.

Integraciono testiranje (Integration testing): Proverava se komunikacija između modula onlajn kupovine i evidencije mesta, modula plaćanja i Servisa za plaćanje, elektronskih karata i slanja elektronske pošte, kao i blagajne i centralizovane evidencije.

Sistemsko testiranje (System testing): Proverava se kompletan sistem kroz realistične scenarije, od pregleda projekcije do izdavanja karte, uključujući odbijanje neispravnih i nedozvoljenih operacija.

Prihvatno testiranje (Acceptance testing): Proverava se da li sistem ispunjava potrebe Centra kulture i definisane kriterijume prihvatanja. Predstavnici Centra kulture mogu učestvovati u proveri najvažnijih funkcionalnosti.

## 7.3. Odgovornosti tokom testiranja

| Ime i prezime | Odgovornost |
| --- | --- |
| Nemanja Jovanović | Provera funkcionalnih zahteva, testiranje administrativnih funkcionalnosti i korisničkih ovlašćenja. |
| Ognjen Bojković | Priprema i dopuna test slučajeva, testiranje onlajn kupovine, plaćanja i privremenog zaključavanja mesta, evidentiranje rezultata i ažuriranje dokumentacije. |
| Lav Dabić | Testiranje izdavanja karata na blagajni, provera dostupnosti mesta i usklađenosti UML dijagrama sa funkcionalnim zahtevima. |

Svi članovi projektnog tima učestvovaće u završnom testiranju, prijavljivanju uočenih grešaka i ponovnoj proveri nakon izvršenih ispravki.

Za proveru korisničkih ovlašćenja koristiće se test nalozi administratora i operatera. Predstavnik Centra kulture učestvovaće u prihvatnom testiranju i potvrđivanju poslovnih pravila.

## 7.4. Test okruženje

Testiranje će se obavljati u posebnom test okruženju koje ne koristi stvarne podatke posetilaca niti stvarne transakcije. Predviđeni podaci: test film „Primer filma“; projekcija 15.12.2026. u 20:00; sala „Velika sala“; kapacitet 60 mesta; cena karte 400 RSD; test posetilac Marko Marković; adresa marko.test@example.com; test nalozi operater.test i admin.test.

Simulirani Servis za plaćanje vraća unapred definisane rezultate: SUCCESS – transakcija uspešna; DECLINED – transakcija odbijena; TIMEOUT – servis nije odgovorio u predviđenom roku. Svi podaci su izmišljeni i ne vrši se stvarno plaćanje.

## 7.5. Kriterijumi prihvatanja

- Svi zahtevi prioriteta Must Have moraju proći provere; realizovani Should Have zahtevi takođe moraju ispuniti kriterijume prihvatanja.
- Nije moguće izdati dve karte za isto mesto na istoj projekciji.
- Broj slobodnih mesta pravilno se ažurira nakon svake prodaje.
- Neuspešno plaćanje ne dovodi do izdavanja plaćene karte.
- Privremeno zaključana mesta oslobađaju se u skladu sa FR-05.
- Operater ne može pristupiti funkcionalnostima namenjenim Administratoru.
- Svaka uspešno izdata karta ima jedinstvenu oznaku i QR kod.
- Ne postoje kritične greške koje onemogućavaju osnovni rad sistema.

## 7.6. Test slučajevi

TEST-01 – Pregled projekcija i dostupnih mesta

TEST-02 – Uspešna onlajn kupovina bez korisničkog naloga

TEST-03 – Uspešno izdavanje karata na fizičkoj blagajni

TEST-04 – Kreiranje nove projekcije od strane Administratora

TEST-05 – Odbijanje pokušaja Operatera da kreira nalog zaposlenog

TEST-06 – Odbijanje neuspešnog plaćanja

TEST-07 – Poslednje slobodno mesto i istovremena prodaja na dva kanala

TEST-08 – Istek privremenog zaključavanja i ponovno oslobađanje mesta

U nastavku je prikazano osam osnovnih test slučajeva: četiri uspešna, dva neispravna (odbijanja) i dva granična. Svaki test sadrži povezane zahteve, preduslove, ulazne podatke, korake izvršavanja i očekivani rezultat.

### TEST-01 – Pregled projekcija i dostupnih mesta

| Element | Opis |
| --- | --- |
| Povezani zahtev (FR) | FR-01, FR-02, FR-07 |
| Preduslovi | Administrator je kreirao film „Primer filma“ i aktivnu projekciju 15.12.2026. u 20:00. Kapacitet sale je 60 mesta; prodato je 43 karte i nema privremenih zaključavanja. |
| Ulazni podaci | Film: Primer filma; datum: 15.12.2026; vreme: 20:00; kapacitet: 60; prodate karte: 43. |
| Koraci izvršavanja | 1. Posetilac otvara javnu stranicu sistema.<br>2. Otvara listu dostupnih filmova.<br>3. Pronalazi „Primer filma“.<br>4. Otvara detalje projekcije.<br>5. Proverava datum, vreme, salu, cenu i broj slobodnih mesta. |
| Očekivani rezultat | Sistem prikazuje ispravne informacije. Broj slobodnih mesta iznosi 17. Posetilac može nastaviti ka kupovini. |

### TEST-02 – Uspešna onlajn kupovina bez korisničkog naloga

| Element | Opis |
| --- | --- |
| Povezani zahtev (FR) | FR-03, FR-06, FR-07, FR-08 |
| Preduslovi | Projekcija je aktivna i ima najmanje dva slobodna mesta. Simulirani Servis za plaćanje vraća SUCCESS. Posetilac nije prijavljen i nema nalog. |
| Ulazni podaci | Ime i prezime: Marko Marković; e-pošta: marko.test@example.com; broj karata: 2; cena jedne karte: 400 RSD; ukupno: 800 RSD. |
| Koraci izvršavanja | 1. Posetilac otvara javnu stranicu.<br>2. Bira film i projekciju.<br>3. Unosi ime, prezime i adresu e-pošte.<br>4. Bira dve karte.<br>5. Proverava pregled kupovine.<br>6. Potvrđuje nastavak na plaćanje.<br>7. Sistem privremeno zaključava dva mesta.<br>8. Servis za plaćanje vraća SUCCESS.<br>9. Sistem potvrđuje kupovinu i generiše karte.<br>10. Sistem evidentira slanje e-pošte. |
| Očekivani rezultat | Kupovina je završena bez registracije i prijave. Generisane su dve karte sa različitim jedinstvenim oznakama i QR kodovima. Poruka je poslata na test adresu, a broj slobodnih mesta smanjen je za dva. |

### TEST-03 – Uspešno izdavanje karata na fizičkoj blagajni

| Element | Opis |
| --- | --- |
| Povezani zahtev (FR) | FR-09, FR-02, FR-07 |
| Preduslovi | Operater ima aktivan nalog, prijavljen je u sistem i izabrana projekcija ima 10 slobodnih mesta. |
| Ulazni podaci | Korisničko ime: operater.test; projekcija: Primer filma – 15.12.2026. u 20:00; broj karata: 5; početni broj slobodnih mesta: 10. |
| Koraci izvršavanja | 1. Operater se prijavljuje.<br>2. Otvara modul za rad na blagajni.<br>3. Bira željenu projekciju.<br>4. Proverava kapacitet i broj slobodnih mesta.<br>5. Unosi pet karata.<br>6. Potvrđuje izdavanje.<br>7. Sistem ponovo proverava dostupnost.<br>8. Sistem evidentira prodaju i generiše karte. |
| Očekivani rezultat | Izdavanje je uspešno. Generisano je pet jedinstvenih karata. Prodaja je povezana sa nalogom Operatera, a broj slobodnih mesta smanjen je sa 10 na 5. |

### TEST-04 – Kreiranje nove projekcije od strane Administratora

| Element | Opis |
| --- | --- |
| Povezani zahtev (FR) | FR-13, FR-01 |
| Preduslovi | Administrator ima aktivan nalog i prijavljen je. U izabranom terminu ne postoji druga projekcija u istoj sali. |
| Ulazni podaci | Film: Primer filma; datum: 16.12.2026; vreme: 18:00; sala: Velika sala; cena: 400 RSD. |
| Koraci izvršavanja | 1. Administrator otvara administrativni modul.<br>2. Bira kreiranje projekcije.<br>3. Unosi film, datum, vreme i salu.<br>4. Unosi cenu karte.<br>5. Potvrđuje kreiranje.<br>6. Sistem proverava obavezne podatke i vremensko preklapanje.<br>7. Sistem čuva projekciju.<br>8. Posetilac proverava javni repertoar. |
| Očekivani rezultat | Projekcija je kreirana, podaci su sačuvani i aktivna projekcija vidljiva je na javnoj stranici. |

### TEST-05 – Odbijanje pokušaja Operatera da kreira nalog zaposlenog

| Element | Opis |
| --- | --- |
| Povezani zahtev (FR) | FR-12, FR-14 |
| Preduslovi | Operater ima aktivan nalog i prijavljen je. U sistemu postoji evidencija naloga. Operater nema administratorska ovlašćenja. |
| Ulazni podaci | Prijavljeni korisnik: operater.test; pokušaj kreiranja naloga: novi.kolega; tražena uloga: Operater. |
| Koraci izvršavanja | 1. Operater se prijavljuje.<br>2. Pokušava da otvori stranicu za upravljanje nalozima.<br>3. Pokušava direktnim pristupom da otvori kreiranje naloga.<br>4. Sistem proverava ulogu na serverskoj strani.<br>5. Sistem odbija zahtev.<br>6. Proverava se evidencija korisničkih naloga. |
| Očekivani rezultat | Sistem prikazuje „Nemate ovlašćenje za pristup ovoj funkciji“. Novi nalog nije kreiran i spisak naloga ostaje nepromenjen. |

### TEST-06 – Odbijanje neuspešnog plaćanja

| Element | Opis |
| --- | --- |
| Povezani zahtev (FR) | FR-05, FR-06, FR-07 |
| Preduslovi | Projekcija je aktivna i ima najmanje dva slobodna mesta. Simulirani Servis za plaćanje vraća DECLINED. Posetilac je uneo ispravne kontakt podatke. |
| Ulazni podaci | Marko Marković; marko.test@example.com; dve karte; rezultat plaćanja DECLINED. |
| Koraci izvršavanja | 1. Posetilac bira projekciju i dve karte.<br>2. Unosi kontakt podatke.<br>3. Potvrđuje kupovinu.<br>4. Sistem privremeno zaključava mesta.<br>5. Sistem šalje zahtev simuliranom Servisu za plaćanje.<br>6. Servis vraća DECLINED.<br>7. Sistem evidentira neuspešnu transakciju.<br>8. Sistem oslobađa mesta.<br>9. Proverava se evidencija prodatih karata. |
| Očekivani rezultat | Kupovina je odbijena. Ne generišu se plaćene karte i ne evidentira se uspešna prodaja. Mesta se oslobađaju najkasnije pet sekundi nakon prijema potvrde o odbijanju. |

### TEST-07 – Poslednje slobodno mesto i istovremena prodaja na dva kanala

| Element | Opis |
| --- | --- |
| Povezani zahtev (FR) | FR-04, FR-05, FR-06, FR-09 |
| Preduslovi | Projekcija je aktivna i postoji tačno jedno slobodno mesto. Posetilac je uneo ispravne podatke, Operater je prijavljen, a simulirani servis može vratiti DECLINED. |
| Ulazni podaci | Početno slobodno mesto: 1; posetilac kupuje 1 kartu; Operater pokušava da izda 1 kartu; rezultat plaćanja posetioca: DECLINED. |
| Koraci izvršavanja | 1. Posetilac bira projekciju i poslednje slobodno mesto.<br>2. Potvrđuje nastavak na plaćanje.<br>3. Sistem atomski privremeno zaključava mesto za posetioca.<br>4. Dok je mesto zaključano, Operater bira istu projekciju.<br>5. Operater pokušava da izda jednu kartu.<br>6. Sistem ponovo proverava dostupnost i odbija izdavanje na blagajni.<br>7. Sistem prikazuje da mesto više nije dostupno.<br>8. Servis za plaćanje vraća DECLINED.<br>9. Sistem evidentira neuspešno plaćanje.<br>10. Sistem oslobađa privremeno zaključano mesto.<br>11. Proverava se dostupnost na javnoj stranici i blagajni. |
| Očekivani rezultat | Operaterovo izdavanje je odbijeno jer je mesto privremeno zaključano za onlajn kupovinu. Nakon odbijanja plaćanja mesto se oslobađa i ponovo postaje dostupno na oba kanala. Nijedna karta nije izdata, nema duplog izdavanja i broj slobodnih mesta ponovo iznosi jedan. |

### TEST-08 – Istek privremenog zaključavanja i ponovno oslobađanje mesta

| Element | Opis |
| --- | --- |
| Povezani zahtev (FR) | FR-02, FR-04, FR-05, FR-09 |
| Preduslovi | Projekcija je aktivna i ima jedno slobodno mesto. Posetilac je započeo kupovinu. Servis za plaćanje ne potvrđuje transakciju. Trajanje zaključavanja podešeno je na 10 minuta. |
| Ulazni podaci | Broj slobodnih mesta: 1; broj mesta u kupovini: 1; trajanje zaključavanja: 10 minuta; rezultat servisa: TIMEOUT. |
| Koraci izvršavanja | 1. Posetilac bira poslednje slobodno mesto.<br>2. Potvrđuje nastavak na plaćanje.<br>3. Sistem privremeno zaključava mesto.<br>4. Simulirani servis ne vraća odgovor u predviđenom roku.<br>5. Proverava se da mesto nije dostupno drugim kupcima dok traje zaključavanje.<br>6. Po isteku deset minuta sistem automatski oslobađa mesto.<br>7. Operater otvara istu projekciju na blagajni.<br>8. Proverava broj slobodnih mesta i pokušava da izda kartu. |
| Očekivani rezultat | Mesto je nedostupno tokom trajanja zaključavanja. Nakon isteka desetominutnog perioda automatski se oslobađa. Broj slobodnih mesta ponovo iznosi jedan i Operater može uspešno da izda kartu. |

## 7.7. Dopunske provere funkcionalnih zahteva

### TEST-09 – Upravljanje podacima o filmovima

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-15 |
| Preduslovi | Administrator je prijavljen i ima pristup upravljanju filmovima. |
| Ulazni podaci | Naziv filma: Primer filma. Opis: Domaći igrani film. Trajanje: 120 minuta i 0 minuta. |
| Koraci izvršavanja | 1. Administrator otvara stranicu za dodavanje filmova.<br>2. Unosi naziv, opis i trajanje od 120 minuta.<br>3. Čuva podatke i proverava listu filmova.<br>4. Otvara izmenu istog filma.<br>5. Menja trajanje na 0 minuta i pokušava da sačuva izmene. |
| Očekivani rezultat | Film sa trajanjem od 120 minuta uspešno je sačuvan. Aplikacija odbija unos trajanja od 0 minuta, prikazuje obaveštenje o grešci i zadržava prethodno trajanje filma. |

### TEST-10 – Pretraga filmova po nazivu

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-16 |
| Preduslovi | U repertoaru postoje aktivni filmovi „Primer filma“ i „Drugi film“. |
| Ulazni podaci | Tekst pretrage: „primer“ i „PRIMER“. |
| Koraci izvršavanja | 1. Posetilac otvara stranicu sa repertoarom.<br>2. U polje za pretragu unosi „primer“.<br>3. Proverava rezultate pretrage.<br>4. Ponavlja pretragu unosom „PRIMER“.<br>5. Upoređuje dobijene rezultate. |
| Očekivani rezultat | U oba slučaja aplikacija prikazuje film „Primer filma“, dok se film „Drugi film“ ne prikazuje. Pretraga ne zavisi od veličine slova. |

### TEST-11 – Filtriranje projekcija po datumu

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-17 |
| Preduslovi | U testnom okruženju postoje aktivne projekcije za dva različita datuma. |
| Ulazni podaci | Prva projekcija: 15.12.2026. u 18:00. Druga projekcija: 16.12.2026. u 20:00. |
| Koraci izvršavanja | 1. Posetilac otvara repertoar.<br>2. Bira datum 15.12.2026.<br>3. Proverava prikazane projekcije.<br>4. Menja datum na 16.12.2026.<br>5. Ponovo proverava prikazane projekcije. |
| Očekivani rezultat | Aplikacija prikazuje samo projekcije koje odgovaraju izabranom datumu. Projekcije drugih datuma nisu prikazane. |

### TEST-12 – Pregled ukupne cene pre plaćanja

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-18 |
| Preduslovi | Projekcija je dostupna za kupovinu i ima najmanje tri slobodna mesta. |
| Ulazni podaci | Film: Primer filma. Termin: 20:00. Broj karata: 3. Cena jedne karte: 400 RSD. |
| Koraci izvršavanja | 1. Posetilac bira film i termin projekcije.<br>2. Bira tri karte.<br>3. Otvara pregled kupovine.<br>4. Proverava podatke o filmu, terminu, broju karata, pojedinačnoj i ukupnoj ceni. |
| Očekivani rezultat | Pre prelaska na plaćanje aplikacija prikazuje izabrani film, termin, tri karte po ceni od 400 RSD i ukupan iznos od 1.200 RSD. |

### TEST-13 – Označavanje rasprodatih projekcija

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-19 |
| Preduslovi | Projekcija je aktivna i sva mesta u sali su prodata. |
| Ulazni podaci | Kapacitet sale: 60 mesta. Prodata mesta: 60. Slobodna mesta: 0. |
| Koraci izvršavanja | 1. Posetilac otvara repertoar.<br>2. Pronalazi projekciju za koju su sva mesta prodata.<br>3. Proverava oznaku dostupnosti projekcije.<br>4. Pokušava da započne kupovinu karte. |
| Očekivani rezultat | Aplikacija prikazuje oznaku „Rasprodato“ i broj slobodnih mesta 0. Dugme za kupovinu je onemogućeno i nova kupovina nije moguća. |

### TEST-14 – Prikaz preostalog vremena za plaćanje

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-20 |
| Preduslovi | Posetilac je izabrao dostupno mesto i započeo proces plaćanja. |
| Ulazni podaci | Trajanje zaključavanja: 10 minuta. Početak plaćanja: 18:00:00. Rezultat servisa: TIMEOUT. |
| Koraci izvršavanja | 1. Posetilac prelazi na stranicu za plaćanje.<br>2. Proverava početnu vrednost brojača.<br>3. Nakon jednog minuta proverava preostalo vreme.<br>4. Ne završava plaćanje.<br>5. Proverava prikaz nakon isteka deset minuta. |
| Očekivani rezultat | Na početku plaćanja brojač prikazuje 10:00, a nakon jednog minuta 09:00. Kada brojač dostigne 00:00, aplikacija prikazuje obaveštenje o isteku vremena za plaćanje. |

### TEST-15 – Preuzimanje elektronskih karata

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-21 |
| Preduslovi | Projekcija ima najmanje dva slobodna mesta. Simulirani servis za plaćanje je dostupan. |
| Ulazni podaci | Broj karata: 2. Cena karte: 400 RSD. Ukupan iznos: 800 RSD. Rezultat plaćanja: SUCCESS. |
| Koraci izvršavanja | 1. Posetilac bira dve karte.<br>2. Proverava da li je preuzimanje dostupno pre plaćanja.<br>3. Završava plaćanje.<br>4. Nakon potvrde plaćanja bira opciju za preuzimanje karata.<br>5. Otvara preuzeti PDF dokument i proverava njegov sadržaj. |
| Očekivani rezultat | Pre uspešnog plaćanja preuzimanje nije dostupno. Nakon plaćanja posetilac može preuzeti PDF dokument koji sadrži dve karte sa različitim jedinstvenim oznakama i pripadajućim QR kodovima. |

### TEST-16 – Štampanje karata na blagajni

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-22 |
| Preduslovi | Operater je prijavljen i postoji prethodno izdata karta. |
| Ulazni podaci | Oznaka karte: K-001. Broj prodatih mesta: 25. |
| Koraci izvršavanja | 1. Operater otvara evidenciju izdatih karata.<br>2. Pronalazi kartu K-001.<br>3. Otvara prikaz za štampu.<br>4. Zatvara prikaz i ponovo ga otvara za istu kartu.<br>5. Proverava oznaku karte i broj prodatih mesta. |
| Očekivani rezultat | Operater može ponovo otvoriti prikaz za štampu. Oznaka karte ostaje K-001, broj prodatih mesta ostaje 25 i nova prodaja nije evidentirana. |

### TEST-17 – Evidencija kanala prodaje

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-23 |
| Preduslovi | Projekcija je dostupna za prodaju na oba kanala. Operater je prijavljen. |
| Ulazni podaci | Projekcija: P-001. Cena karte: 400 RSD. Nalog operatera: operater01. Broj karata po prodaji: 1. |
| Koraci izvršavanja | 1. Posetilac uspešno kupuje jednu kartu onlajn.<br>2. Operater izdaje drugu kartu na blagajni za istu projekciju.<br>3. Administrator otvara evidenciju prodaje.<br>4. Proverava vreme, projekciju, broj karata, iznose i kanale obe prodaje.<br>5. Proverava identifikator operatera kod blagajničke prodaje. |
| Očekivani rezultat | Evidentirane su dve prodaje od po 400 RSD sa različitim oznakama kanala prodaje. Prodaja na blagajni povezana je sa nalogom operater01. |

### TEST-18 – Pregled prodaje po projekciji

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-24 |
| Preduslovi | Administrator je prijavljen i za izabranu projekciju postoji pet uspešno prodatih karata. |
| Ulazni podaci | Projekcija: P-001. Broj prodatih karata: 5. Cena jedne karte: 400 RSD. |
| Koraci izvršavanja | 1. Administrator otvara pregled prodaje.<br>2. Bira projekciju P-001.<br>3. Proverava broj prodatih karata.<br>4. Upoređuje prikazani iznos sa ručno izračunatom ukupnom cenom. |
| Očekivani rezultat | Aplikacija prikazuje pet prodatih karata i ukupan iznos od 2.000 RSD za izabranu projekciju. |

### TEST-19 – Dnevni pregled prodaje

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-25 |
| Preduslovi | Administrator je prijavljen. Za izabrani datum postoje evidentirane prodaje na oba kanala. |
| Ulazni podaci | Datum: 15.12.2026. Onlajn prodate karte: 2. Karte prodate na blagajni: 3. Cena jedne karte: 400 RSD. |
| Koraci izvršavanja | 1. Administrator otvara dnevni pregled prodaje.<br>2. Bira datum 15.12.2026.<br>3. Proverava broj i iznos onlajn prodatih karata.<br>4. Proverava broj i iznos karata prodatih na blagajni.<br>5. Proverava ukupan broj karata i dnevni iznos. |
| Očekivani rezultat | Aplikacija prikazuje dve onlajn prodate karte u iznosu od 800 RSD i tri karte prodate na blagajni u iznosu od 1.200 RSD. Ukupno je prodato pet karata u iznosu od 2.000 RSD. |

### TEST-20 – Pregled sopstvenih prodaja

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-26 |
| Preduslovi | Postoje dva aktivna naloga operatera sa evidentiranim prodajama. |
| Ulazni podaci | Operater A: operater01, prodaja PR-001. Operater B: operater02, prodaja PR-002. Datum obe prodaje: 15.12.2026. |
| Koraci izvršavanja | 1. Operater A se prijavljuje na svoj nalog.<br>2. Otvara pregled sopstvenih prodaja.<br>3. Bira datum 15.12.2026.<br>4. Proverava da li je prikazana prodaja PR-001.<br>5. Proverava da li je prikazana prodaja PR-002.<br>6. Bira datum za koji nema evidentiranih prodaja. |
| Očekivani rezultat | Operater A vidi svoju prodaju PR-001, dok prodaja PR-002 nije prikazana. Za datum bez evidentiranih prodaja aplikacija prikazuje praznu listu. |

### TEST-21 – Ponovno slanje elektronskih karata

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-27 |
| Preduslovi | Administrator je prijavljen. Postoji uspešna onlajn kupovina za koju su već generisane dve elektronske karte. |
| Ulazni podaci | Oznake karata: K-001 i K-002. Adresa kupca: marko.test@example.com. Broj prodatih mesta: 30. |
| Koraci izvršavanja | 1. Administrator pronalazi postojeću kupovinu.<br>2. Proverava oznake karata i broj prodatih mesta.<br>3. Bira opciju za ponovno slanje karata.<br>4. Proverava status slanja i sadržaj primljene poruke u testnom sandučetu.<br>5. Ponovo proverava oznake karata i broj prodatih mesta. |
| Očekivani rezultat | Karte su ponovo poslate na originalnu adresu kupca. Oznake K-001 i K-002 ostaju nepromenjene, broj prodatih mesta ostaje 30 i nova prodaja nije evidentirana. Administrator može pregledati status slanja. |

### TEST-22 – Granična provera zatvaranja prodaje karata

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-28 |
| Vrsta testa | Granični test |
| Preduslovi | Postoji aktivna projekcija sa dovoljno slobodnih mesta. Operater je prijavljen na blagajni. Servis za plaćanje je dostupan. |
| Ulazni podaci | Početak projekcije: 20:00. Broj slobodnih mesta: 10. Cena karte: 400 RSD. Vremena provere: 19:59, 20:00 i 20:01. |
| Koraci izvršavanja | 1. Posetilac u 19:59 pokušava da kupi jednu kartu onlajn.<br>2. Operater u 19:59 pokušava da izda jednu kartu na blagajni.<br>3. Proverava se uspešnost obe prodaje.<br>4. U 20:00 ponavljaju se pokušaji nove kupovine na oba kanala.<br>5. U 20:01 ponavljaju se isti postupci.<br>6. Proveravaju se evidencija prodaje i broj slobodnih mesta. |
| Očekivani rezultat | U 19:59 aplikacija dozvoljava kupovinu i izdavanje karata. U 20:00 i 20:01 aplikacija odbija nove pokušaje prodaje na oba kanala. Nakon dve uspešne prodaje pre početka projekcije ostaje osam slobodnih mesta. Odbijeni pokušaji ne menjaju evidenciju prodaje. |

### TEST-23 – Evidencija administrativnih izmena

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-29 |
| Vrsta testa | Funkcionalni test |
| Preduslovi | Administrator je prijavljen na aktivan korisnički nalog. U evidenciji postoji film čiji se naziv može izmeniti. |
| Ulazni podaci | Korisničko ime administratora: admin01. Identifikator filma: 15. Postojeći naziv: Primer filma. Novi naziv: Novi naziv filma. |
| Koraci izvršavanja | 1. Administrator otvara pregled filmova.<br>2. Pronalazi film sa identifikatorom 15.<br>3. Bira opciju za izmenu podataka.<br>4. Menja naziv filma iz „Primer filma“ u „Novi naziv filma“.<br>5. Potvrđuje izmenu i beleži vreme potvrde.<br>6. Otvara evidenciju administrativnih izmena.<br>7. Pronalazi zapis o izvršenoj izmeni i proverava njegove podatke. |
| Očekivani rezultat | Novi naziv filma je sačuvan. Evidencija sadrži zapis sa korisničkim imenom admin01, vremenom izvršene izmene, podatkom da je promenjen naziv filma i identifikatorom filma 15. |

### TEST-24 – Prijava zaposlenih

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-10 |
| Preduslovi | Postoje aktivni nalozi operatera i administratora i jedan deaktivirani nalog operatera. |
| Ulazni podaci | Korisnička imena: operater01, admin01, operater02 (deaktiviran). Test lozinka: Test123! |
| Koraci izvršavanja | 1. Korisnik otvara stranicu za prijavu.<br>2. Unosi ispravne podatke aktivnog operatera i potvrđuje prijavu.<br>3. Proverava dostupne funkcionalnosti i odjavljuje se.<br>4. Ponavlja postupak sa nalogom administratora.<br>5. Pokušava prijavu sa pogrešnom lozinkom.<br>6. Pokušava prijavu sa deaktiviranim nalogom. |
| Očekivani rezultat | Operater i administrator dobijaju pristup funkcionalnostima u skladu sa svojim ovlašćenjima. Aplikacija odbija prijavu sa pogrešnom lozinkom ili deaktiviranim nalogom i prikazuje odgovarajuće obaveštenje. |

### TEST-25 – Odjava zaposlenih

| Polje | Opis |
|---|---|
| Povezani zahtev (FR) | FR-11 |
| Preduslovi | Korisnik je uspešno prijavljen kao operater ili administrator. |
| Ulazni podaci | Aktivni test nalozi operater01 i admin01. |
| Koraci izvršavanja | 1. Korisnik otvara stranicu kojoj mogu pristupiti samo prijavljeni zaposleni.<br>2. Korisnik pritiska dugme „Odjava“.<br>3. Proverava da li je vraćen na stranicu za prijavu.<br>4. Pokušava da se vrati na prethodnu stranicu pomoću dugmeta „Nazad“.<br>5. Pokušava direktno da pristupi zaštićenoj stranici putem njene adrese.<br>6. Postupak se ponavlja za drugu korisničku ulogu. |
| Očekivani rezultat | Aplikacija prekida korisničku sesiju i vraća korisnika na stranicu za prijavu. Pristup zaštićenim funkcionalnostima nije moguć bez ponovne prijave. |

### TEST-26 – Granična provera isteka zaključavanja mesta

| Polje | Opis |
|---|---|
| Povezani zahtevi (FR) | FR-02, FR-04, FR-05, FR-09 |
| Vrsta testa | Granični test |
| Preduslovi | Projekcija je aktivna i ima jedno slobodno mesto. Trajanje zaključavanja podešeno je na 10 minuta. Operater je prijavljen na blagajni. |
| Ulazni podaci | Broj slobodnih mesta: 1. Početak zaključavanja: 18:00:00. Rezultat simuliranog servisa za plaćanje: TIMEOUT. |
| Koraci izvršavanja | 1. Posetilac bira poslednje slobodno mesto i prelazi na plaćanje.<br>2. Aplikacija zaključava mesto u 18:00:00.<br>3. Posetilac ne završava plaćanje.<br>4. U 18:09:59 operater proverava dostupnost mesta i pokušava da izda kartu.<br>5. U 18:10:00 operater ponovo proverava dostupnost mesta.<br>6. Operater pokušava da izda kartu za oslobođeno mesto. |
| Očekivani rezultat | Nakon 9 minuta i 59 sekundi mesto je i dalje zaključano, broj slobodnih mesta je 0 i izdavanje karte se odbija. Nakon tačno 10 minuta mesto se automatski oslobađa, broj slobodnih mesta postaje 1 i operater može uspešno da izda kartu. |

# 8. NEFUNKCIONALNI ZAHTEVI

## NFR-01 – Bezbednost korisničkih naloga

**Prioritet**  
Must Have.

**Oblast**  
Bezbednost. Nalozi operatera i administratora moraju biti zaštićeni od neovlašćenog pristupa. Administrativne funkcije dostupne su samo korisnicima sa odgovarajućim ovlašćenjima.

**Merljiv uslov**  
Nijedna lozinka ne sme biti sačuvana kao običan tekst. Pri svakom zahtevu za pristup zaštićenoj funkciji proverava se uloga korisnika. Posle odjave korisnik ne može da otvori zaštićene stranice dok se ponovo ne prijavi.

**Način provere**  
Tester proverava način čuvanja lozinki. Zatim se prijavljuje kao operater i pokušava da pristupi funkcijama namenjenim administratoru. Nakon odjave pokušava da otvori zaštićenu stranicu kojoj je prethodno imao pristup.

## NFR-02 – Brzina odziva

**Prioritet**  
Must Have.

**Oblast**  
Performanse. Posetilac na javnim stranicama treba brzo da dobije podatke o filmovima, projekcijama i slobodnim mestima.

**Merljiv uslov**  
U testnom okruženju najmanje 95% zahteva za prikaz liste filmova i projekcija mora biti obrađeno za najviše 2 sekunde. Nakon svake prodaje broj slobodnih mesta mora se ažurirati u roku od 2 sekunde.

**Način provere**  
Tester šalje najmanje 100 zahteva za prikaz liste filmova i projekcija, meri vreme odziva za svaki zahtev i izračunava procenat zahteva obrađenih u roku od 2 sekunde. Zatim meri koliko vremena prođe od potvrde prodaje do prikaza ažuriranog broja slobodnih mesta.

## NFR-03 – Pouzdanost evidencije i konkurentnost prodaje

**Prioritet**  
Must Have.

**Oblast**  
Pouzdanost. Onlajn prodaja i blagajna koriste zajedničku evidenciju mesta za svaku projekciju. Za isto sedište na istoj projekciji ne smeju biti izdate dve karte.

**Merljiv uslov**  
U svakoj od 100 simulacija u kojima posetilac i operater istovremeno zatraže poslednje slobodno mesto za istu projekciju, najviše jedan zahtev sme biti prihvaćen. Zbir prodatih i privremeno zaključanih mesta ne sme preći kapacitet sale. Ako servis za plaćanje odbije transakciju, zaključana mesta moraju ponovo biti dostupna najkasnije 5 sekundi od prijema potvrde o odbijanju.

**Način provere**  
Automatizovani test istovremeno šalje dva zahteva za poslednje mesto, jedan putem onlajn kupovine i drugi sa blagajne. Posle svake simulacije tester proverava broj prihvaćenih zahteva i stanje u evidenciji. Pri simuliranom odbijanju plaćanja meri vreme od prijema potvrde o odbijanju do ponovne dostupnosti mesta na oba kanala.

## NFR-04 – Upotrebljivost korisničkog interfejsa

**Prioritet**  
Should Have.

**Oblast**  
Upotrebljivost. Korisnički interfejs treba da bude jednostavan i razumljiv posetiocima i zaposlenima.

**Merljiv uslov**  
Najmanje 4 od 5 korisnika moraju samostalno da završe probnu onlajn kupovinu. Operater treba da završi standardni postupak izdavanja karte na blagajni za najviše 60 sekundi. Vreme čekanja na odgovor spoljnog servisa ne uračunava se u tih 60 sekundi.

**Način provere**  
Najmanje pet korisnika pokušava da obavi probnu onlajn kupovinu. Tester beleži koliko korisnika završi kupovinu bez pomoći i na koje poteškoće nailaze. Zatim meri trajanje izdavanja karte na blagajni i od ukupnog vremena oduzima vreme čekanja na odgovor spoljnog servisa.

## NFR-05 – Održavanje i kompatibilnost

**Prioritet**  
Should Have.

**Oblast**  
Održavanje i kompatibilnost. Javni deo i blagajna treba da rade u savremenim internet pregledačima. Za potrebe održavanja potrebno je omogućiti izradu rezervne kopije baze podataka i vraćanje podataka iz te kopije.

**Merljiv uslov**  
Javni deo i blagajna treba da rade u poslednje dve stabilne verzije svakog od pregledača Google Chrome, Mozilla Firefox i Microsoft Edge. Za bazu veličine do 100 MB izrada rezervne kopije i vraćanje podataka iz nje treba da traju ukupno najviše 10 minuta.

**Način provere**  
Tester ručno proverava rad javnog dela i blagajne u obe navedene verzije svakog pregledača. Zatim pravi rezervnu kopiju probne baze veličine do 100 MB, vraća podatke iz kopije i meri ukupno trajanje postupka. Na kraju upoređuje vraćene podatke sa izvornim podacima.

# 9. DODATNA DOKUMENTACIJA

Za pravilno korišćenje, administriranje i održavanje sistema potrebno je pripremiti dokumentaciju za Posetioce, Operatere, Administratore i članove razvojnog tima.

## 9.1. Spisak potrebne dokumentacije

Korisnička uputstva:

- Pregled filmova i projekcija.
- Onlajn kupovina karata bez korisničkog naloga.
- Pregled kupovine i plaćanje.
- Prijem i čuvanje elektronskih karata.
- Prikaz QR koda prilikom dolaska na projekciju.
- Prijava i odjava Operatera.
- Izdavanje karata na fizičkoj blagajni.
- Provera dostupnosti mesta.

Administratorska uputstva:

- Prijava i odjava Administratora.
- Kreiranje i uređivanje filmova.
- Kreiranje i upravljanje projekcijama.
- Definisanje kapaciteta sale i cena karata.
- Kreiranje korisničkih naloga zaposlenih.
- Dodela i promena korisničkih uloga.
- Deaktivacija i ponovno aktiviranje naloga.
- Pregled evidencije prodaje i aktivnosti zaposlenih.
- Pravljenje rezervnih kopija podataka.

Razvojna i tehnička dokumentacija:

- Arhitektura sistema.
- Struktura baze podataka.
- Programski moduli i njihove veze.
- Komunikacija sa Servisom za plaćanje.
- API interfejs, ukoliko se koristi.
- Instalacija i konfiguracija sistema.
- Pokretanje test okruženja.
- Test slučajevi i rezultati testiranja.
- Otklanjanje najčešćih grešaka.
- Pravljenje i vraćanje rezervnih kopija.

## 9.2. Nacrt korisničkog uputstva – Izdavanje karata na fizičkoj blagajni

Ovo uputstvo je namenjeno zaposlenima Centra kulture koji prodaju bioskopske karte na blagajni.

### Korak 1 – Prijava

Operater otvara stranicu za prijavu, unosi korisničko ime i lozinku i bira „Prijava“. Nakon uspešne prijave otvara se početni ekran operatera.

### Korak 2 – Izbor projekcije

Operater otvara modul „Izdavanje karata na blagajni“ i bira projekciju. Sa posetiocem proverava naziv filma, datum, vreme i salu.

### Korak 3 – Provera slobodnih mesta

Operater proverava broj slobodnih mesta i raspored sedišta za izabranu projekciju. Ako nema dovoljno slobodnih mesta, obaveštava posetioca. Privremeno zaključana i prodata sedišta ne mogu se izabrati.

### Korak 4 – Izbor sedišta i potvrda izdavanja

Operater u dogovoru sa posetiocem bira slobodna sedišta prema oznaci reda i broju sedišta. Ako posetilac traži četvrto i peto sedište u redu E, operater bira E4 i E5. Pre potvrde proverava sa posetiocem oznake sedišta, broj karata i ukupan iznos.

Operater potvrđuje izdavanje karata. Tada se ponovo proverava dostupnost svih izabranih sedišta. Ako se pojavi poruka „Izabrano mesto više nije dostupno“, karte se ne izdaju. Operater proverava preostala mesta i sa posetiocem dogovara novi izbor. Ako je u međuvremenu zauzeto i poslednje slobodno mesto, operater obaveštava posetioca da trenutno nema slobodnih mesta.

### Korak 5 – Završetak prodaje

Nakon uspešnog izdavanja prodaja se evidentira pod nalogom prijavljenog operatera. Operater proverava da li oznake sedišta na kartama odgovaraju izboru posetioca i da li svaka karta ima jedinstvenu oznaku i QR kod. Zatim predaje posetiocu potvrdu ili odštampane karte u skladu sa pravilima Centra kulture.

**Važno**  
Operater ne sme deliti korisničko ime i lozinku sa drugim zaposlenima. Po završetku rada odjavljuje se sa svog naloga.

## 9.3. Nacrt uputstva za instalaciju i održavanje sistema

Naziv dokumenta: Tehničko uputstvo za instalaciju i održavanje sistema za rad sa bioskopskim kartama. Namena: Dokument je namenjen članovima razvojnog tima i administratorima odgovornim za instalaciju, konfiguraciju i održavanje sistema.

### 1. Preduslovi za instalaciju

Potrebni su računar ili server, podržano serversko okruženje, instalirana i konfigurisana baza podataka, internet veza, pristupni podaci za administrativni nalog i konfiguracioni podaci za spoljne servise. Konkretne verzije softvera i minimalni hardverski zahtevi biće navedeni u konačnoj tehničkoj dokumentaciji.

### 2. Postupak instalacije

1. Preuzeti instalacione datoteke sistema.
2. Proveriti ispravnost instalacionog paketa.
3. Instalirati potrebne programske zavisnosti.
4. Kreirati bazu podataka.
5. Podesiti vezu između aplikacije i baze podataka.
6. Izvršiti inicijalizaciju baze podataka.
7. Podesiti početni administratorski nalog.
8. Pokrenuti aplikaciju.
9. Proveriti javni deo sistema i administrativni modul.
10. Izvršiti osnovne testove prijave, pregleda projekcija i prodaje karata.

### 3. Redovno održavanje

- Redovno praviti rezervne kopije baze podataka.
- Proveravati dostupnost aplikacije i baze podataka.
- Pratiti greške u sistemskim zapisima.
- Redovno ažurirati programske komponente.
- Proveravati korisničke naloge i ovlašćenja.
- Proveravati komunikaciju sa Servisom za plaćanje.
- Proveravati status slanja elektronskih karata.

### 4. Postupak oporavka

U slučaju kvara ili gubitka podataka potrebno je zaustaviti neispravnu verziju aplikacije, proveriti poslednju ispravnu rezervnu kopiju i izvršiti vraćanje podataka. Nakon vraćanja proveravaju se evidencije filmova, projekcija, karata, prodaja i korisničkih naloga, kao i usklađenost broja slobodnih mesta. Sve intervencije održavanja moraju biti evidentirane.

# 10. PLAN RADA I PRIORITETI

Ovo poglavlje definiše organizaciju projektnog tima, podelu poslova, etape razvoja i prioritete funkcionalnosti. Cilj je da najvažnije funkcionalnosti budu završene i proverene pre završetka projekta.

## 10.1. Organizacija projektnog tima

Projektni tim čine tri člana koji su međusobno podelili obaveze tokom izrade projektne dokumentacije i UML modela.

| Član tima | Ime i prezime | Zaduženja |
| --- | --- | --- |
| Član 1 | Nemanja Jovanović | Izrada prvobitne projektne specifikacije, kreiranje i organizacija GitHub repozitorijuma, dodavanje projektne dokumentacije i izrada tri UML dijagrama. |
| Član 2 | Ognjen Bojković | Izrada tri UML dijagrama, revizija i ispravka celokupne projektne dokumentacije, dopuna funkcionalnih i nefunkcionalnih zahteva, izrada i dopuna test slučajeva, scenarija korišćenja, matrice sledljivosti i zapisa o arhitekturnoj odluci (ADR). |
| Član 3 | Lav Dabić | Izrada tri UML dijagrama i dorada dva UML dijagrama u skladu sa dobijenim povratnim informacijama. |

Svi članovi tima učestvuju u međusobnoj proveri rada i usklađivanju projektne dokumentacije.

## 10.2. Etape realizacije projekta

### Etapa 1 – Analiza i prikupljanje zahteva

**Aktivnosti**

Analiza projektnog zadatka, priprema pitanja za sastanak sa naručiocem, prikupljanje odgovora, provera pretpostavki i definisanje funkcionalnih i nefunkcionalnih zahteva.

**Odgovorni**

Nemanja Jovanović i Ognjen Bojković, uz konsultacije sa Lavom Dabićem.

### Etapa 2 – Projektovanje sistema

**Aktivnosti**

Izrada UML modela, definisanje arhitekture, projektovanje baze podataka, definisanje odnosa između korisničkih uloga, projekcija, mesta i karata, kao i načina komunikacije sa servisom za plaćanje.

**Odgovorni**

Nemanja Jovanović, Ognjen Bojković i Lav Dabić. Svaki član tima zadužen je za izradu tri UML dijagrama.

### Etapa 3 – Razvoj sistema

**Aktivnosti**

Planirana je izrada javnog dela, pregleda filmova i projekcija, onlajn kupovine, upravljanja mestima, blagajne, administrativnog modula, elektronskih karata i povezivanje sa simuliranim servisom za plaćanje.

**Planirana raspodela odgovornosti**

- Nemanja Jovanović – baza podataka, administrativni modul i upravljanje korisničkim nalozima.
- Ognjen Bojković – javni deo, onlajn kupovina, elektronske karte i povezivanje sa servisom za plaćanje.
- Lav Dabić – modul za rad na blagajni, upravljanje sedištima i evidencija prodaje.

### Etapa 4 – Testiranje i ispravke

**Aktivnosti**

Jedinično, integraciono i sistemsko testiranje, izvršavanje test slučajeva od TEST-01 do TEST-26, evidentiranje i otklanjanje grešaka i provera nefunkcionalnih zahteva.

**Odgovorni**

Ognjen Bojković, Nemanja Jovanović i Lav Dabić, prema raspodeli odgovornosti definisanoj u poglavlju 7.3.

### Etapa 5 – Dokumentacija i završna prezentacija

**Aktivnosti**

Izrada korisničkih i administratorskih uputstava, dopuna tehničke dokumentacije, završna provera specifikacije, usklađivanje UML dijagrama, organizacija GitHub repozitorijuma i priprema završne prezentacije.

**Odgovorni**

- Ognjen Bojković – završna revizija i ispravka projektne dokumentacije.
- Nemanja Jovanović – organizacija GitHub repozitorijuma i postavljanje dokumentacije.
- Lav Dabić – provera i dorada UML dijagrama.

Sva tri člana učestvuju u pripremi i realizaciji završne prezentacije.
## 10.2. Etape realizacije projekta

### Etapa 1 – Analiza i prikupljanje zahteva

Aktivnosti: Analiza dokumenta; priprema pitanja za sastanak; prikupljanje odgovora; provera pretpostavki; konačno definisanje funkcionalnih i nefunkcionalnih zahteva.

Odgovorni: Član 1 i svi članovi tima.

### Etapa 2 – Projektovanje sistema

Aktivnosti: Izrada UML modela; definisanje arhitekture; projektovanje baze podataka; definisanje odnosa između korisničkih uloga, projekcija, mesta i karata; definisanje komunikacije sa Servisom za plaćanje.

Odgovorni: Član 1 i Član 2.

### Etapa 3 – Razvoj sistema

Aktivnosti: Izrada javnog dela, pregleda filmova i projekcija, onlajn kupovine, upravljanja mestima, blagajne, administrativnog modula, elektronskih karata i povezivanje sa simuliranim servisom plaćanja.

Odgovorni: Članovi 2, 3 i 4.

### Etapa 4 – Testiranje i ispravke

Aktivnosti: Jedinično, integraciono i sistemsko testiranje; izvršavanje TEST-01 do TEST-26; evidentiranje i otklanjanje grešaka; provera nefunkcionalnih zahteva.

Odgovorni: Član 4 i svi članovi tima.

### Etapa 5 – Dokumentacija i završna prezentacija

Aktivnosti: Korisnička i administratorska uputstva; dopuna tehničke dokumentacije; provera specifikacije; priprema demonstracije i završna prezentacija.

Odgovorni: Član 1 i svi članovi tima.

## 10.3. MoSCoW prioritizacija

MUST HAVE – Obavezne funkcionalnosti. Bez njih prva verzija ne može ispuniti osnovnu namenu:

- FR-01 – Prikaz dostupnih filmova i projekcija.
- FR-02 – Prikaz preostalih mesta.
- FR-03 – Onlajn kupovina bez korisničkog naloga.
- FR-04 – Privremeno zaključavanje mesta tokom plaćanja.
- FR-05 – Oslobađanje mesta nakon neuspešnog ili prekinutog plaćanja.
- FR-06 – Integracija sa Servisom za plaćanje.
- FR-07 – Generisanje jedinstvene elektronske karte.
- FR-08 – Dostavljanje elektronskih karata posetiocu.
- FR-09 – Izdavanje karata na fizičkoj blagajni.
- FR-10 – Prijava zaposlenih.
- FR-11 – Odjava zaposlenih.
- FR-12 – Provera korisničkih ovlašćenja.
- FR-13 – Kreiranje i upravljanje rasporedom projekcija.
- FR-14 – Upravljanje nalozima zaposlenih.
- FR-15 – Upravljanje podacima o filmovima.
- FR-18 – Pregled ukupne cene pre plaćanja.
- FR-23 – Evidencija kanala prodaje.
- FR-28 – Zatvaranje prodaje za započete projekcije.
- FR-30 – Izbor numerisanih sedišta.

SHOULD HAVE – Poželjne funkcionalnosti koje nisu neophodne za osnovni rad, ali unapređuju upotrebljivost:

- FR-16 – Pretraga filmova po nazivu.
- FR-17 – Filtriranje projekcija po datumu.
- FR-19 – Označavanje rasprodatih projekcija.
- FR-20 – Prikaz preostalog vremena za plaćanje.
- FR-21 – Preuzimanje elektronske karte.
- FR-22 – Štampanje karata na blagajni.
- FR-24 – Pregled prodaje po projekciji.
- FR-25 – Dnevni pregled prodaje.
- FR-26 – Pregled sopstvenih prodaja.
- FR-27 – Ponovno slanje elektronskih karata.
- FR-29 – Evidencija administrativnih izmena.

COULD HAVE – Dodatne funkcionalnosti koje se mogu realizovati ako ostane dovoljno vremena i resursa:

- Dodatna vizuelna prilagođavanja korisničkog interfejsa.
- Naprednija pretraga filmova.
- Dodatni prikazi statistike posećenosti.
- Izvoz evidencije prodaje u CSV ili PDF format.

## 10.4. WON’T – Funkcionalnosti koje neće biti deo prve verzije

Sledeće stavke su izričito van obima prve verzije i neće se razvijati u okviru trenutnog projektnog zadatka:

- Onlajn rezervacija sa naknadnim plaćanjem na blagajni nije predviđena. Privremeno zaključavanje važi isključivo tokom onlajn plaćanja.
- Posebna mobilna aplikacija – neće se razvijati posebna Android ili iOS aplikacija; sistem se koristi putem internet pregledača.
- Program članstva i nagrađivanja – neće postojati bodovi, nagrade niti program lojalnosti.
- Automatska kontrola ulaska posebnim skenerima – neće se povezivati fizički uređaji za automatsko očitavanje QR kodova.
- Napredni finansijski izveštaji – neće se razvijati kompleksna finansijska analitika i računovodstveni izveštaji.
- Više Servisa za plaćanje – prva verzija neće podržavati više različitih pružalaca platnih usluga.
- Personalizovane preporuke filmova – neće se analizirati prethodne kupovine radi preporučivanja sadržaja.
- Automatski povraćaj novca – neće se razvijati automatizovana obrada povraćaja novca.
- Sistem popusta i promotivnih kodova – neće postojati kuponi i složena pravila popusta.
- Korisnički nalozi za Posetioce – Posetioci kupuju bez registracije i prijavljivanja.

Navedene funkcionalnosti mogu biti razmotrene u budućim verzijama sistema, ali nisu deo obima prve verzije.

## 10.5. Praćenje realizacije projekta

Za svaki zadatak evidentiraju se naziv zadatka, odgovorni član tima, planirani datum početka i završetka, trenutni status i napomena o problemima. Status može biti: Nije započeto, U toku, Završeno ili Potrebna dorada. Projektni tim redovno proverava napredak i prilagođava raspodelu poslova u slučaju kašnjenja ili promene obima projekta.

# DODATAK A – PRIPREMA ZA SASTANAK SA CENTROM KULTURE

Datum sastanka: 11.12.2026.
Tema: Prikupljanje informacija o trenutnom načinu rada Centra kulture i potvrđivanje poslovnih pravila za sistem za rad sa bioskopskim kartama.
Učesnici: predstavnici uprave Centra kulture, zaposleni na blagajni i predstavnici projektnog tima.

## A.1. Cilj sastanka

Cilj sastanka je da projektni tim dobije precizne informacije o organizaciji bioskopskih projekcija i prodaji karata. Odgovori će se koristiti za potvrđivanje ili izmenu pretpostavki iz poglavlja 6, dopunu zahteva FR-01 do FR-30, preciziranje pravila prodaje i naplate, definisanje provere karata, dopunu test slučajeva i izradu UML modela.

## A.2. Pitanja za zaposlene i upravu Centra kulture

### PITANJE 1 – Trenutni način rada

Kako trenutno funkcionišu organizacija bioskopskih projekcija i prodaja karata? Kako se evidentiraju filmovi, termini, cene i broj prodatih karata? Da li se koristi papirna evidencija, Excel ili postojeći softver?

**Zašto pitamo:** Potrebno je razumeti postojeći proces rada.

### PITANJE 2 – Prodaja karata i dostupnost mesta

Da li se karte prodaju isključivo na fizičkoj blagajni ili postoji i onlajn prodaja? Kako zaposleni proveravaju broj preostalih karata i sprečavaju izdavanje već prodatih karata?

**Zašto pitamo:** Odgovor određuje povezivanje onlajn prodaje i blagajne preko centralizovane evidencije.

### PITANJE 3 – Naplata i onlajn plaćanje

Koji načini plaćanja se koriste na blagajni? Da li Centar kulture planira onlajn plaćanje karticama i postoji li ugovor ili saradnja sa nekim Servisom za plaćanje?

**Zašto pitamo:** Odgovor određuje da li je potrebna stvarna integracija ili je dovoljna simulacija u školskoj verziji.

### PITANJE 4 – Numeracija sedišta

Kako su označeni redovi u bioskopskoj sali i koliko sedišta ima svaki red?

**Zašto pitamo:** Ovi podaci su potrebni kako bi raspored sedišta u aplikaciji odgovarao stvarnom rasporedu u bioskopskoj sali.

### PITANJE 5 – Otkazivanje i promena projekcija

Ko je odgovoran za otkazivanje ili promenu termina? Šta se dešava sa već prodatim kartama ako se projekcija otkaže ili pomeri? Da li se vraća novac ili nudi zamenski termin?

**Zašto pitamo:** Potrebno je definisati pravila za već izdate karte i eventualno proširiti funkcionalnosti Administratora.

### PITANJE 6 – Provera karata na ulazu

Kako zaposleni proveravaju karte prilikom ulaska? Da li se karte pregledaju vizuelno, cepaju ili se koristi drugi način kontrole? Da li bi bila korisna provera QR koda?

**Zašto pitamo:** Odgovor određuje da li je potrebna dodatna funkcionalnost provere validnosti karata.

### PITANJE 7 – Izveštaji i završetak radnog dana

Koje informacije zaposleni i uprava žele na kraju radnog dana? Da li su potrebni ukupan broj prodatih karata, prihod, način naplate, broj posetilaca i prodaja po projekcijama?

**Zašto pitamo:** Odgovor određuje da li treba proširiti evidenciju prodaje i dodati dnevne izveštaje.

## Evidencija izmena zahteva

### IZ-01 – Ukidanje onlajn rezervacije sa plaćanjem na blagajni

| Stavka | Opis |
|---|---|
| Datum izmene | 09.12.2026. |
| Autor izmene | Ognjen Bojković |
| Verzija dokumenta | 1.2 |
| Status | Izmena sprovedena u specifikaciji |
| Zahtev za izmenu | Uklanjanje mogućnosti onlajn rezervacije karata sa naknadnim plaćanjem na blagajni. |
| Razlog izmene | Usklađivanje načina kupovine sa obimom prve verzije projekta. |
| Uticaj na funkcionalne zahteve | FR-03, FR-04, FR-05, FR-06 i FR-09. |
| Uticaj na UML dijagrame | Potrebno je uskladiti dijagrame slučajeva korišćenja, aktivnosti i sekvence. |
| Uticaj na testiranje | Potrebno je proveriti usklađenost TEST-02, TEST-03, TEST-06 i TEST-08. |
| Odluka | Onlajn kupovina završava se isključivo elektronskim plaćanjem, dok se kupovina na blagajni obavlja kao zaseban proces. |
| GitHub commit | [bd3d5c6](https://github.com/nemanjajovanovic2525/Bioskop-Centar-Kulture/commit/bd3d5c6) |

## Korišćeni standardi

Prilikom izrade projektne dokumentacije kao smernice korišćeni su sledeći standardi:
- **ISO/IEC/IEEE 29148** – Definisanje i dokumentovanje funkcionalnih i nefunkcionalnih zahteva.
- **ISO/IEC 25010** – Definisanje karakteristika kvaliteta softverskog proizvoda.
- **ISO/IEC/IEEE 29119** – Planiranje testiranja i dokumentovanje test slučajeva.

## Izjava o korišćenju AI alata

Tokom izrade projekta korišćen je ChatGPT kao pomoć pri
formulisanju teksta i gramatičkoj proveri projektne dokumentacije.
Za konačan sadržaj projekta odgovoran je projektni tim.

