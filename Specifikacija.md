# CENTAR KULTURE – SISTEM ZA RAD SA BIOSKOPSKIM KARTAMA

**Projektna specifikacija softverskog proizvoda**

* **Predmet:** Razvoj softverskih proizvoda
* **Članovi projektnog tima:**
  1. Nemanja Jovanović
  2. \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
  3. \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
  4. \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
* **Odeljenje / grupa:** III/4 A02
* **Verzija dokumenta:** 1.0
* **Datum izrade:** 04.12.2026.

---

## SADRŽAJ

* [KRATKA ISTORIJA IZMENA](#kratka-istorija-izmena)
* [1. UVOD](#1-uvod)
  * [1.1. Svrha sistema](#11-svrha-sistema)
  * [1.2. Namenjenost specifikacije](#12-namenjenost-specifikacije)
  * [1.3. Obim sistema](#13-obim-sistema)
  * [1.4. Izvori informacija](#14-izvori-informacija)
  * [1.5. Rečnik pojmova](#15-rečnik-pojmova)
* [2. OPIS PROBLEMA](#2-opis-problema)
  * [2.1. Trenutni način rada](#21-trenutni-način-rada)
  * [2.2. Uočeni problemi i posledice](#22-uočeni-problemi-i-posledice)
* [3. KATEGORIJE KORISNIKA](#3-kategorije-korisnika)
  * [3.1. Posetilac](#31-posetilac)
  * [3.2. Operater](#32-operater)
  * [3.3. Administrator](#33-administrator)
* [4. OPIS PROIZVODA](#4-opis-proizvoda)
  * [4.1. Glavne celine sistema](#41-glavne-celine-sistema)
  * [4.2. Funkcionalnosti u obimu prve verzije](#42-funkcionalnosti-u-obimu-prve-verzije-in-scope)
  * [4.3. Funkcionalnosti van obima prve verzije](#43-funkcionalnosti-van-obima-prve-verzije-out-of-scope)
  * [4.4. Pregled kupovine pre plaćanja – Posetilac](#44-pregled-kupovine-pre-plaćanja--posetilac)
  * [4.5. Izdavanje karata na blagajni – Operater](#45-izdavanje-karata-na-blagajni--operater)
* [5. FUNKCIONALNI ZAHTEVI](#5-funkcionalni-zahtevi)
  * [5.1. Lista funkcionalnih zahteva FR-01 – FR-14](#51-lista-funkcionalnih-zahteva-fr-01--fr-14)

---

## KRATKA ISTORIJA IZMENA

| Verzija | Datum | Autor | Opis izmene |
| :--- | :--- | :--- | :--- |
| 1.0 | 04.12.2026 | Projektni tim | Izrada početnog nacrta specifikacije, definisanje osnovnog obima sistema, korisničkih uloga i funkcionalnih zahteva. |

---

## 1. UVOD

### 1.1. Svrha sistema

Svrha projekta je razvoj informacionog sistema za rad sa bioskopskim kartama u okviru Centra kulture.

Predloženi sistem treba da omogući jednostavno, pouzdano i efikasno upravljanje bioskopskim projekcijama, prodajom karata i evidencijom slobodnih mesta.

Sistem će omogućiti posetiocima da putem interneta pregledaju dostupne projekcije i kupe elektronske karte bez obaveznog kreiranja korisničkog naloga. Pored onlajn kupovine, biće omogućena i prodaja karata na fizičkoj blagajni putem naloga operatera.

Administrator će imati mogućnost upravljanja rasporedom projekcija, korisničkim nalozima zaposlenih i njihovim ovlašćenjima.

Poseban značaj sistema ogleda se u sprečavanju izdavanja dve karte za isto mesto na istoj projekciji, automatskom ažuriranju broja slobodnih mesta i smanjenju administrativnog opterećenja zaposlenih.

### 1.2. Namenjenost specifikacije

Ova specifikacija namenjena je:
* Članovima projektnog tima koji učestvuju u analizi, projektovanju, razvoju i testiranju sistema.
* Nastavniku predmeta Razvoj softverskih proizvoda.
* Predstavnicima Centra kulture koji učestvuju u definisanju poslovnih potreba.
* Budućim administratorima i operaterima sistema.
* Osobama koje će vršiti proveru ispunjenosti definisanih zahteva.

Dokument predstavlja osnovu za dogovor o funkcionalnostima sistema i služi kao referenca tokom njegovog razvoja i testiranja.

### 1.3. Obim sistema

Sistem predviđa tri osnovne kategorije korisnika:
* **Posetilac** – pregled dostupnih filmova i projekcija, izbor mesta i kupovina karata putem interneta bez kreiranja naloga.
* **Operater** – prijava na sistem, prodaja karata na blagajni i pregled dostupnosti mesta.
* **Administrator** – upravljanje projekcijama, rasporedom i nalozima zaposlenih, kao i dodela korisničkih uloga.

Sistem će koristiti centralizovanu evidenciju projekcija i prodatih karata. Sve promene broja slobodnih mesta biće automatski evidentirane.

Za realizaciju onlajn kupovine predviđena je integracija sa spoljnim servisom za plaćanje. Nakon uspešno izvršenog plaćanja, sistem generiše elektronske karte sa jedinstvenim oznakama i QR kodovima.

### 1.4. Izvori informacija

Pošto u ovoj fazi projekta nije obavljen zvaničan sastanak sa predstavnicima Centra kulture, specifikacija je izrađena na osnovu sledećih pretpostavljenih izvora:
* Opšte prakse rada bioskopskih blagajni.
* Analize potreba posetilaca koji kupuju karte putem interneta.
* Uobičajenih načina upravljanja bioskopskim projekcijama.
* Pretpostavki projektnog tima o organizaciji rada Centra kulture.

### 1.5. Rečnik pojmova

| Pojam | Definicija |
| :--- | :--- |
| **Film** | Audiovizuelni sadržaj koji se prikazuje u bioskopu. Film predstavlja sadržaj, nezavisno od datuma i vremena prikazivanja. |
| **Projekcija** | Konkretno prikazivanje određenog filma u određenoj bioskopskoj sali, na određen datum i u određeno vreme. Jedan film može imati više projekcija. |
| **Karta** | Elektronska ili fizički odštampana potvrda koja posetiocu omogućava pristup određenoj projekciji i rezervisanom mestu. |
| **Posetilac** | Osoba koja pregledava ponudu i kupuje bioskopsku kartu, bez obaveze kreiranja korisničkog naloga. |
| **Operater** | Zaposleni koji se prijavljuje na sistem i obavlja prodaju karata na fizičkoj blagajni. |
| **Administrator** | Zaposleni sa najvišim nivoom ovlašćenja za upravljanje sistemom, projekcijama i nalozima zaposlenih. |
| **Servis za plaćanje** | Spoljni elektronski servis koji obrađuje i potvrđuje transakcije prilikom onlajn kupovine. |
| **QR kod** | Dvodimenzionalni kod koji sadrži jedinstvenu oznaku elektronske karte i omogućava njenu proveru. |
| **Slobodno mesto** | Mesto u bioskopskoj sali koje nije prodato niti privremeno zaključano za drugu kupovinu. |
| **Privremeno zaključavanje** | Vremenski ograničeno zauzimanje mesta tokom procesa plaćanja, kojim se sprečava istovremena prodaja istog mesta. |
| **Evidencija prodaje** | Zapis o izvršenoj prodaji karte, koji sadrži podatke o projekciji, mestu, ceni, vremenu i načinu prodaje. |

> **Važno razgraničenje:** Film i projekcija nisu isti pojmovi. Na primer, film „Primer filma“ može biti prikazan tri puta: 10. decembra u 18:00, 10. decembra u 20:00 i 11. decembra u 18:00. U sistemu postoji jedan film i tri različite projekcije. Svaka projekcija ima sopstvenu evidenciju slobodnih i prodatih mesta.

---

## 2. OPIS PROBLEMA

### 2.1. Trenutni način rada

Za potrebe izrade projekta pretpostavlja se da Centar kulture trenutno koristi osnovni ili delimično automatizovan način prodaje bioskopskih karata.

U takvom načinu rada zaposleni informacije o filmovima, terminima i cenama mogu voditi u papirnim evidencijama, Excel tabelama ili drugim jednostavnim dokumentima. Posetioci informacije o repertoaru dobijaju putem oglasnih tabli, društvenih mreža, telefona ili neposredno na blagajni.

Prodaja karata se uglavnom obavlja fizički, tako što posetilac dolazi na blagajnu, saopštava željeni termin i broj karata, a operater proverava dostupnost mesta i izdaje karte. Ukoliko postoji onlajn rezervacija, ona može biti vođena odvojeno od evidencije fizičke prodaje.

Ovakav način rada može funkcionisati kada je broj projekcija i posetilaca mali, ali postaje manje efikasan sa povećanjem broja posetilaca i projekcija. Predloženi informacioni sistem treba da objedini evidenciju i prodaju karata u jednu centralizovanu platformu.

### 2.2. Uočeni problemi i posledice

#### Problem 1: Duplo izdavanje istog mesta
* **Opis problema:** Ukoliko se prodaja karata na blagajni i onlajn prodaja vode u odvojenim evidencijama, može se dogoditi da dva korisnika istovremeno kupe kartu za isto mesto na istoj projekciji. Na primer, posetilac pokušava da kupi poslednje slobodno mesto putem interneta, dok operater u isto vreme izdaje kartu za to mesto na blagajni.
* **Posledice:**
  * Dve osobe mogu dobiti kartu za isto mesto.
  * Dolazi do neprijatnih situacija prilikom ulaska u bioskopsku salu.
  * Zaposleni moraju ručno rešavati nastali problem.
  * Smanjuje se poverenje posetilaca u sistem prodaje.

#### Problem 2: Ručno brojanje preostalih karata
* **Opis problema:** Ukoliko se broj prodatih karata evidentira ručno, zaposleni moraju dodatno proveravati koliko je mesta ostalo slobodno za svaku projekciju. Na primer, ako bioskopska sala ima 60 mesta, a prodato je 43 karte, potrebno je izračunati da je ostalo 17 slobodnih mesta. Ukoliko se prodaja ne evidentira odmah ili se napravi greška prilikom unosa, podaci mogu postati netačni.
* **Posledice:**
  * Povećava se mogućnost ljudske greške.
  * Operater troši dodatno vreme na proveru evidencije.
  * Posetioci mogu dobiti netačnu informaciju o dostupnosti karata.
  * Organizacija projekcija postaje komplikovanija.

#### Problem 3: Gužve na blagajni
* **Opis problema:** Ako se prodaja karata obavlja isključivo ili pretežno na fizičkoj blagajni, posetioci moraju dolaziti u Centar kulture kako bi proverili termine, izabrali projekciju i kupili karte. Operater pritom ručno proverava raspoloživost mesta i evidentira prodaju.
* **Posledice:**
  * Formiraju se redovi na blagajni.
  * Produžava se vreme potrebno za kupovinu jedne karte.
  * Posetioci nemaju mogućnost kupovine u bilo koje vreme.
  * Operateri imaju veće administrativno opterećenje.
  * Smanjuje se efikasnost rada blagajne.

---

## 3. KATEGORIJE KORISNIKA

Sistem predviđa tri osnovne kategorije korisnika: posetioca, operatera i administratora. Svaka kategorija ima različite potrebe, ovlašćenja i nivo pristupa funkcionalnostima sistema.

### 3.1. Posetilac

* **Opis uloge:** Posetilac je osoba koja želi da pogleda bioskopski repertoar i kupi jednu ili više karata za određenu projekciju. Posetilac ne mora da poseduje korisnički nalog niti da prolazi kroz proces registracije. Kupovina se obavlja kao gost, uz unos minimalnih podataka potrebnih za realizaciju transakcije i dostavljanje elektronskih karata.

**Mehanizam onlajn kupovine bez naloga:**
1. Posetilac otvara javnu stranicu sistema.
2. Pregleda dostupne filmove i projekcije.
3. Bira željenu projekciju i broj karata.
4. Unosi ime i prezime, kao i adresu elektronske pošte.
5. Sistem prikazuje pregled kupovine i ukupan iznos.
6. Posetilac potvrđuje kupovinu i prelazi na servis za plaćanje.
7. Sistem privremeno zaključava odabrana mesta tokom procesa plaćanja.
8. Nakon uspešne potvrde transakcije, sistem generiše elektronsku kartu za svako kupljeno mesto.
9. Na unetu adresu elektronske pošte šalje se poruka sa kartama u obliku QR kodova i jedinstvenih oznaka.
10. Posetilac može sačuvati elektronsku kartu na telefonu ili je odštampati.

* **Potrebe:**
  * Pregled aktuelnog repertoara.
  * Pregled datuma i vremena projekcija.
  * Informacija o broju preostalih mesta.
  * Jednostavna kupovina bez registracije.
  * Sigurno elektronsko plaćanje.
  * Automatsko dobijanje karata putem elektronske pošte.
  * Mogućnost prikazivanja QR koda prilikom ulaska u bioskop.
* **Ovlašćenja:**
  * Pregled javno dostupnih filmova i projekcija.
  * Pokretanje procesa kupovine.
  * Unos podataka potrebnih za kupovinu.
  * Plaćanje putem servisa za plaćanje.
  * Prijem i čuvanje elektronskih karata.
  * *Ograničenje:* Posetilac nema mogućnost pristupa administrativnom delu sistema, pregleda podataka drugih posetilaca ili menjanja rasporeda projekcija.
* **Očekivano predznanje:** Osnovno poznavanje korišćenja interneta, internet pregledača i elektronske pošte. Nije potrebno posebno tehničko znanje.
* **Učestalost korišćenja:** Povremena upotreba, najčešće prilikom planiranja odlaska u bioskop i kupovine karata.

### 3.2. Operater

* **Opis uloge:** Operater je zaposleni u Centru kulture koji je zadužen za rad na fizičkoj blagajni. Za razliku od posetioca, operater mora imati svoj korisnički nalog i prijaviti se u sistem pomoću korisničkog imena i lozinke. Svaka aktivnost operatera koja menja podatke sistema mora biti povezana sa njegovim nalogom. Na taj način omogućava se praćenje odgovornosti i istorije prodaje.
* **Potrebe:**
  * Brza prijava i odjava sa sistema.
  * Pregled rasporeda projekcija.
  * Provera broja slobodnih mesta.
  * Prodaja karata na blagajni.
  * Evidentiranje broja izdatih karata.
  * Pregled osnovnih informacija o izvršenim prodajama.
  * Jasna informacija kada određena projekcija nema slobodnih mesta.
* **Ovlašćenja:**
  * Prijava i odjava sa sistema.
  * Pregled dostupnih filmova i projekcija.
  * Pregled slobodnih mesta za određenu projekciju.
  * Izdavanje karata na blagajni.
  * Evidentiranje izvršene prodaje.
  * Pregled evidencije sopstvenih aktivnosti.
  * *Ograničenje:* Operater nema ovlašćenja da kreira korisničke naloge zaposlenih, menja uloge zaposlenih, deaktivira korisničke naloge, menja administratorska podešavanja niti samostalno kreira ili menja raspored projekcija.
* **Očekivano predznanje:** Osnovno poznavanje rada na računaru, korišćenja internet pregledača i rada sa jednostavnim poslovnim aplikacijama.
* **Učestalost korišćenja:** Svakodnevna upotreba tokom radnog vremena blagajne, naročito pre i tokom održavanja projekcija.

### 3.3. Administrator

* **Opis uloge:** Administrator je korisnik sa najvišim nivoom ovlašćenja u sistemu. Njegova odgovornost je organizacija rada sistema, upravljanje bioskopskim repertoarom i kontrola pristupa zaposlenih. Administrator se prijavljuje na sistem pomoću svog korisničkog naloga.
* **Potrebe:**
  * Kreiranje i uređivanje podataka o filmovima.
  * Kreiranje i upravljanje rasporedom projekcija.
  * Definisanje datuma, vremena i sale.
  * Praćenje dostupnosti projekcija.
  * Kreiranje naloga zaposlenih.
  * Dodeljivanje korisničkih uloga.
  * Deaktiviranje naloga zaposlenih.
  * Kontrola pristupa sistemu.
  * Pregled evidencije aktivnosti zaposlenih.
* **Ovlašćenja:**
  * Prijava i odjava sa sistema.
  * Kreiranje novih filmova i izmena postojećih podataka.
  * Kreiranje, izmena i otkazivanje projekcija.
  * Upravljanje rasporedom bioskopske sale.
  * Definisanje osnovnih cena karata.
  * Kreiranje naloga operatera i drugih zaposlenih.
  * Dodeljivanje i menjanje korisničkih uloga.
  * Deaktiviranje i ponovno aktiviranje naloga.
  * Pregled evidencije prodaje i aktivnosti zaposlenih.
  * Upravljanje administrativnim podešavanjima sistema.
  * *Napomena:* Deaktiviranjem naloga zaposlenog onemogućava se njegova buduća prijava, ali se prethodno evidentirane prodaje i aktivnosti čuvaju.
* **Očekivano predznanje:** Dobro poznavanje rada na računaru, poslovnih aplikacija i osnovnih principa upravljanja korisničkim nalozima. Poželjno je poznavanje organizacije bioskopskih projekcija.
* **Učestalost korišćenja:** Redovna, ali ne nužno svakodnevna upotreba. Najčešće prilikom kreiranja repertoara, organizacije rasporeda i upravljanja zaposlenima.

---

## 4. OPIS PROIZVODA

### 4.1. Glavne celine sistema

1. **Javni deo sistema.** Omogućava posetiocima pregled filmova, dostupnih projekcija, termina i osnovnih informacija o cenama.
2. **Modul za onlajn kupovinu.** Omogućava posetiocu kupovinu karata bez registracije, unos potrebnih podataka, pregled ukupne cene i pokretanje plaćanja.
3. **Modul za upravljanje mestima.** Vodi evidenciju ukupnog broja mesta, prodatih mesta, slobodnih mesta i privremeno zaključanih mesta za svaku projekciju.
4. **Modul za rad na blagajni.** Omogućava operateru prijavu, pregled projekcija, proveru dostupnosti i izdavanje karata.
5. **Administrativni modul.** Omogućava administratoru kreiranje filmova, organizaciju rasporeda projekcija, upravljanje nalozima zaposlenih i dodelu uloga.
6. **Modul za elektronske karte.** Generiše jedinstvenu elektronsku kartu za svako kupljeno ili izdato mesto. Karta sadrži osnovne informacije o projekciji i jedinstveni QR kod.
7. **Modul za plaćanje.** Komunicira sa spoljnim servisom za plaćanje, proverava rezultat transakcije i omogućava potvrdu ili prekid kupovine.

### 4.2. Funkcionalnosti u obimu prve verzije (IN-SCOPE)

1. **Upravljanje filmovima, projekcijama i dostupnošću mesta**
   * Evidencija filmova; kreiranje i prikaz rasporeda projekcija; evidencija kapaciteta bioskopske sale; automatsko računanje slobodnih i prodatih mesta.
2. **Prodaja bioskopskih karata**
   * Onlajn kupovina bez korisničkog naloga; privremeno zaključavanje mesta tokom plaćanja; izdavanje karata na fizičkoj blagajni; generisanje jedinstvenih elektronskih karata sa QR kodovima; dostavljanje karata putem elektronske pošte.
3. **Upravljanje zaposlenima i pristupom sistemu**
   * Prijava i odjava operatera i administratora; kreiranje i upravljanje nalozima zaposlenih; dodela korisničkih uloga; provera ovlašćenja pri pristupu funkcionalnostima.

### 4.3. Funkcionalnosti van obima prve verzije (OUT-OF-SCOPE)

1. **Program članstva i sistem nagrađivanja**
   * Sistem neće sadržati korisničke naloge za posetioce, sakupljanje bodova, popuste na osnovu istorije kupovine niti posebne programe lojalnosti.
2. **Mobilna aplikacija**
   * Neće se razvijati posebna Android ili iOS aplikacija. Posetioci će sistem koristiti putem internet pregledača, preko računara, tableta ili mobilnog telefona.
3. **Napredni sistem kontrole ulaska i izveštavanja**
   * Prva verzija neće sadržati integraciju sa fizičkim skenerima na ulazu, automatsku validaciju karata putem posebnih uređaja niti napredne finansijske i statističke izveštaje.

### 4.4. Pregled kupovine pre plaćanja – Posetilac

* **Opis ekrana:** Ovaj ekran prikazuje sve važne informacije o kupovini pre nego što posetilac pređe na servis za plaćanje. Posetilac treba jasno da vidi koji film gleda, koju projekciju je izabrao, koliko karata kupuje, cenu jedne karte i ukupan iznos koji treba da plati. *(U originalnom dokumentu ovde se nalazi ilustracija ekrana „Pregled kupovine“ za film „Primer filma“, 15. decembar 2026. u 20:00, Velika sala, 2 karte × 400 RSD = 800 RSD).*<img width="1500" height="900" alt="prikaz_kupovine_posetilac" src="https://github.com/user-attachments/assets/2a732c92-ac58-4fa4-aa1d-d77fb7c5553f" />




* **Opis rada:** Podaci prikazani na ekranu automatski se preuzimaju iz prethodno izvršenog izbora posetioca. Ukupan iznos se računa na osnovu broja karata i pojedinačne cene.
  * **Formula:** $\text{Ukupan iznos} = \text{Broj karata} \times \text{Cena pojedinačne karte}$
  * **Primer:** $2 \times 400\text{ RSD} = 800\text{ RSD}$.
  * Nakon pritiska na dugme „NASTAVI NA PLAĆANJE“, sistem proverava dostupnost mesta i privremeno ih zaključava dok traje proces plaćanja. Ako mesta više nisu dostupna, posetilac dobija odgovarajuće obaveštenje i ne može nastaviti kupovinu za nedostupna mesta.
* **Zadatak koji korisnik završava:** Posetilac završava proveru podataka o izabranoj kupovini, unosi kontakt podatke i potvrđuje nameru da plati odabrane bioskopske karte.

### 4.5. Izdavanje karata na blagajni – Operater

* **Opis ekrana:** Ekran je namenjen operaterima koji rade na fizičkoj blagajni. Omogućava izbor projekcije, proveru preostalih mesta, unos broja karata i potvrdu izdavanja. *(U originalnom dokumentu ovde se nalazi ilustracija ekrana „Izdavanje karata na blagajni“ za operatera J. Petrović: kapacitet sale 60, izdate karte 43, slobodna mesta 17, broj karata za izdavanje 2).*

<img width="1500" height="900" alt="prikaz_blagajna_operater" src="https://github.com/user-attachments/assets/d526f7aa-1fa3-4a85-b701-9fd88ba940d9" />

* **Opis rada:** Operater se prvo prijavljuje na sistem svojim korisničkim nalogom. Nakon toga bira projekciju za koju posetilac želi da kupi karte. Sistem prikazuje ukupan kapacitet sale, broj već izdatih karata, broj privremeno zaključanih mesta i broj trenutno slobodnih mesta.
  * **Formula:** $\text{Slobodna mesta} = \text{Ukupan kapacitet} - \text{Izdate karte} - \text{Privremeno zaključana mesta}$
  * **Primer:** Ukupan kapacitet je $60$ mesta, izdate su $43$ karte, privremeno je zaključano $0$ mesta, pa je broj slobodnih mesta $17$.
  * Operater unosi broj karata i potvrđuje izdavanje. Sistem ponovo proverava dostupnost u trenutku potvrde. Ako je broj traženih karata veći od broja slobodnih mesta, izdavanje se odbija i prikazuje se odgovarajuća poruka. Nakon uspešne potvrde, sistem evidentira prodaju, povezuje je sa nalogom operatera i generiše jedinstvenu elektronsku kartu za svako mesto.
* **Zadatak koji korisnik završava:** Operater završava prodaju karata na fizičkoj blagajni, potvrđuje raspoloživost mesta i evidentira izdavanje karata pod svojim korisničkim nalogom.

---

## 5. FUNKCIONALNI ZAHTEVI

Funkcionalni zahtevi predstavljaju konkretne obaveze koje sistem mora da ispuni. Svaki zahtev ima jedinstvenu oznaku, opis obaveze, izvor ili razlog, prioritet prema MoSCoW metodi i merljiv kriterijum prihvatanja.

### 5.1. Lista funkcionalnih zahteva FR-01 – FR-14

#### FR-01 – Prikaz dostupnih filmova i projekcija
* **Opis obaveze:** Sistem mora omogućiti posetiocu pregled svih aktivnih filmova i njihovih dostupnih projekcija. Za svaki film potrebno je prikazati naziv, osnovni opis i dostupne termine. Za svaku projekciju moraju biti prikazani datum, vreme, sala i cena karte.
* **Izvor/razlog:** Potreba posetioca da pre kupovine dobije informacije o bioskopskom repertoaru.
* **Prioritet:** Must Have.
* **Kriterijum prihvatanja:** Kada administrator unese film i najmanje jednu aktivnu projekciju, posetilac mora moći da pronađe taj film na javnoj stranici i vidi datum, vreme i cenu projekcije.

#### FR-02 – Prikaz preostalih mesta
* **Opis obaveze:** Sistem mora automatski prikazivati broj slobodnih mesta za svaku projekciju. Broj slobodnih mesta računa se oduzimanjem izdatih i privremeno zaključanih mesta od ukupnog kapaciteta sale.
* **Izvor/razlog:** Potreba za tačnom evidencijom dostupnosti i sprečavanjem prodaje već zauzetih mesta.
* **Prioritet:** Must Have.
* **Kriterijum prihvatanja:** Za projekciju sa 60 mesta, 43 izdate karte i 0 privremeno zaključanih mesta, sistem mora prikazati tačno 17 slobodnih mesta. Kada se izda još jedna karta, broj slobodnih mesta mora se smanjiti na 16.

#### FR-03 – Onlajn kupovina bez korisničkog naloga
* **Opis obaveze:** Sistem mora omogućiti posetiocu kupovinu karata bez registracije i prijavljivanja. Posetilac mora uneti ime i prezime i ispravnu adresu elektronske pošte, izabrati projekciju i broj karata i nastaviti ka plaćanju.
* **Izvor/razlog:** Smanjenje broja koraka potrebnih za kupovinu i olakšavanje korišćenja posetiocima.
* **Prioritet:** Must Have.
* **Kriterijum prihvatanja:** Posetilac mora moći da izvrši kompletnu kupovinu bez kreiranja naloga i bez prijavljivanja. Sistem mora odbiti nastavak kupovine ako obavezna kontakt polja nisu ispravno popunjena.

#### FR-04 – Privremeno zaključavanje mesta tokom plaćanja
* **Opis obaveze:** Sistem mora privremeno zaključati odabrana mesta kada posetilac započne proces plaćanja. Zaključavanje mora biti izvršeno kao jedna atomska operacija, tako da dva korisnika ne mogu istovremeno dobiti isto poslednje slobodno mesto. Predviđeno trajanje zaključavanja je 10 minuta. Nakon isteka tog vremena, mesta se automatski oslobađaju ako kupovina nije uspešno završena.
* **Izvor/razlog:** Sprečavanje duplog izdavanja karata prilikom istovremene onlajn i fizičke prodaje.
* **Prioritet:** Must Have.
* **Kriterijum prihvatanja:** Ako za projekciju postoji samo jedno slobodno mesto, a posetilac i operater ga istovremeno zatraže, sistem mora dozvoliti uspešno zauzimanje mesta samo jednom korisniku. Drugom korisniku mora prikazati poruku „Izabrano mesto više nije dostupno“. Sistem ne sme evidentirati dve karte za isto mesto na istoj projekciji.

#### FR-05 – Oslobađanje mesta nakon neuspešnog ili prekinutog plaćanja
* **Opis obaveze:** Sistem mora osloboditi privremeno zaključana mesta kada servis za plaćanje vrati neuspešan rezultat, kada posetilac odustane od kupovine ili kada istekne predviđeno vreme zaključavanja.
* **Izvor/razlog:** Omogućavanje ponovne prodaje mesta koja nisu uspešno plaćena.
* **Prioritet:** Must Have.
* **Kriterijum prihvatanja:** Kada servis za plaćanje potvrdi neuspešnu transakciju, zaključana mesta moraju biti oslobođena najkasnije u roku od 5 sekundi od prijema potvrde. U slučaju isteka desetominutnog zaključavanja, mesta moraju automatski postati dostupna za novu kupovinu.

#### FR-06 – Integracija sa servisom za plaćanje
* **Opis obaveze:** Sistem mora omogućiti povezivanje sa spoljnim servisom za plaćanje. Mora se proveravati rezultat transakcije, a kupovina se može označiti kao uspešna samo nakon pouzdane potvrde servisa za plaćanje.
* **Izvor/razlog:** Potreba za bezbednim i pouzdanim obavljanjem onlajn transakcija.
* **Prioritet:** Must Have.
* **Kriterijum prihvatanja:** U slučaju uspešne potvrde transakcije, sistem mora evidentirati plaćanje i omogućiti završetak kupovine. U slučaju neuspešne ili odbijene transakcije, sistem ne sme izdati kartu kao plaćenu.

#### FR-07 – Generisanje jedinstvene elektronske karte
* **Opis obaveze:** Sistem mora generisati posebnu elektronsku kartu za svako uspešno kupljeno ili izdato mesto. Svaka karta mora sadržati jedinstvenu oznaku, QR kod, naziv filma, datum i vreme projekcije i oznaku mesta. Karta mora biti povezana sa konkretnom projekcijom.
* **Izvor/razlog:** Omogućavanje jasne identifikacije svake karte i sprečavanje duplog korišćenja iste karte.
* **Prioritet:** Must Have.
* **Kriterijum prihvatanja:** Za kupovinu od tri karte sistem mora generisati tačno tri različite elektronske karte sa tri jedinstvene oznake i tri QR koda. Nijedna od generisanih oznaka ne sme biti jednaka drugoj.

#### FR-08 – Dostavljanje elektronskih karata posetiocu
* **Opis obaveze:** Nakon uspešne onlajn kupovine sistem mora poslati elektronske karte na adresu elektronske pošte koju je posetilac uneo tokom kupovine.
* **Izvor/razlog:** Omogućavanje posetiocu da dobije potvrdu kupovine i sačuva karte bez fizičkog dolaska na blagajnu.
* **Prioritet:** Must Have.
* **Kriterijum prihvatanja:** Nakon uspešne kupovine dve karte, sistem mora pripremiti i poslati poruku sa obe elektronske karte na unetu adresu elektronske pošte. Status slanja mora biti evidentiran.

#### FR-09 – Izdavanje karata na fizičkoj blagajni
* **Opis obaveze:** Sistem mora omogućiti operateru izdavanje karata na blagajni izborom projekcije i unosom željenog broja karata. Pre potvrde izdavanja sistem mora proveriti dostupnost slobodnih mesta. Nakon uspešnog izdavanja, mora evidentirati prodaju i ažurirati broj slobodnih mesta.
* **Izvor/razlog:** Potreba za podrškom fizičkoj prodaji i objedinjavanjem svih prodaja u jednu evidenciju.
* **Prioritet:** Must Have.
* **Kriterijum prihvatanja:** Ako projekcija ima 10 slobodnih mesta, operater mora moći da izda pet karata. Nakon potvrde izdavanja, broj slobodnih mesta mora biti smanjen na pet. Ako pokuša da izda 11 karata, sistem mora odbiti izdavanje i prikazati obaveštenje o nedovoljnom broju slobodnih mesta.

#### FR-10 – Prijava zaposlenih
* **Opis obaveze:** Sistem mora omogućiti prijavu operatera i administratora pomoću korisničkog imena i lozinke. Prilikom prijave sistem mora proveriti podatke i utvrditi korisničku ulogu. Deaktivirani nalozi ne smeju imati mogućnost prijave.
* **Izvor/razlog:** Zaštita i ograničavanje pristupa administrativnim funkcijama.
* **Prioritet:** Must Have.
* **Kriterijum prihvatanja:** Korisnik sa ispravnim podacima i aktivnim nalogom mora moći da se prijavi i dobije odgovarajući nivo pristupa. Korisnik sa neispravnom lozinkom ili deaktiviranim nalogom ne sme dobiti pristup.

#### FR-11 – Odjava zaposlenih
* **Opis obaveze:** Sistem mora omogućiti operateru i administratoru bezbednu odjavu sa korisničkog naloga. Nakon odjave pristup funkcionalnostima koje zahtevaju prijavu mora biti onemogućen.
* **Izvor/razlog:** Zaštita korisničkih naloga i sprečavanje neovlašćenog korišćenja, naročito na zajedničkim računarima na blagajni.
* **Prioritet:** Must Have.
* **Kriterijum prihvatanja:** Nakon pritiska na dugme „Odjava“, korisnik mora biti vraćen na ekran za prijavu. Pokušaj pristupa zaštićenim stranicama nakon odjave mora rezultirati preusmeravanjem na ekran za prijavu.

#### FR-12 – Provera korisničkih ovlašćenja
* **Opis obaveze:** Sistem mora proveravati korisničku ulogu prilikom pristupa svakoj funkcionalnosti koja zahteva posebna ovlašćenja. Operater ne sme imati pristup funkcijama za kreiranje naloga zaposlenih, promenu uloga ili deaktivaciju naloga. Administrator ima pravo pristupa tim funkcijama.
* **Izvor/razlog:** Zaštita podataka i razdvajanje odgovornosti između operatera i administratora.
* **Prioritet:** Must Have.
* **Kriterijum prihvatanja:** Kada je operater prijavljen, pokušaj pristupa stranici za kreiranje korisničkog naloga mora biti odbijen. Sistem mora prikazati poruku „Nemate ovlašćenje za pristup ovoj funkciji“. Administrator sa odgovarajućim ovlašćenjima mora moći da otvori istu stranicu. Provera ovlašćenja mora se izvršavati i na serverskoj strani, a ne samo sakrivanjem elemenata interfejsa.

#### FR-13 – Kreiranje i upravljanje rasporedom projekcija
* **Opis obaveze:** Sistem mora omogućiti administratoru kreiranje novih projekcija i upravljanje postojećim rasporedom. Prilikom kreiranja projekcije administrator mora izabrati film, datum, vreme, salu i cenu karte. Sistem mora proveriti da li postoji vremensko preklapanje projekcija u istoj sali.
* **Izvor/razlog:** Potreba za centralizovanim upravljanjem bioskopskim repertoarom i sprečavanjem organizacionih grešaka.
* **Prioritet:** Must Have.
* **Kriterijum prihvatanja:** Administrator mora moći da kreira projekciju unosom svih obaveznih podataka. Sistem mora odbiti kreiranje projekcije ako se njen termin preklapa sa drugom projekcijom u istoj sali. Novokreirana aktivna projekcija mora postati vidljiva na javnoj stranici.

#### FR-14 – Upravljanje nalozima zaposlenih
* **Opis obaveze:** Sistem mora omogućiti administratoru kreiranje novih naloga zaposlenih, dodelu korisničkih uloga, izmenu podataka i deaktivaciju postojećih naloga. Svaki nalog mora biti povezan sa odgovarajućom ulogom. Deaktivacijom naloga zaposlenom se onemogućava buduća prijava, dok se istorija njegovih prethodnih aktivnosti čuva.
* **Izvor/razlog:** Potreba za kontrolisanim pristupom i jednostavnim upravljanjem zaposlenima.
* **Prioritet:** Must Have.
* **Kriterijum prihvatanja:** Administrator mora moći da kreira novi nalog operatera, dodeli mu odgovarajuću ulogu i sačuva podatke. Nakon deaktivacije tog naloga, operater ne sme moći da se prijavi. Prethodno evidentirane prodaje tog operatera moraju ostati sačuvane i povezane sa njegovim nalogom.
