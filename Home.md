# Specifikacija softverskih zahtjeva za Softver za praćenje rada obrta za usluge čišćenja

Kolegij: Programsko inženjerstvo
Akademska godina: 2022/2023
Autor: Frane Kružičević
Datum: 20.03.2023

## 1. UVOD
### 1.1 Svrha
Dokument treba biti razumljiv profesorima na kolegiju Programsko inženjerstvo te svima koji bi htjeli znati nešto o temi kako bi se softver napravio. Namjenjen je za specifikaciju softverskih zahtjeva za softver za praćenje rada obrta za uslugu čišćenja.

### 1.2 Opseg
 Trenutačno zaposlenici obrta za usluge čišćenja koriste različite medije kojima izvršavaju komunikaciju međusobno i sa klijentima. Nakon dužeg vremena i rasta obrta, vlasnica želi automatizirati i informatizirati neke dijelove svoga obrta. Cijeli lanac komunikacije obrta se sastoji od poziva sa strane klijenta, excela preko kojeg se određuje vrijeme potrebno za obavljanje usluge, koji je zaposlenik slobodan u to vrijeme te cijeli raspored. Nakon toga mora javljati svakome zaposleniku, na tjednoj bazi, njihov raspored koji je podložan promjenama. Na temelju svih opisanih problema, potreba te očekivanja budućih korisnika predlažem izradu softvera pod nazivom Clean&Done koji bi podjednostavio te uvelike olakšao komunikaciju među zaposlenicima međusobno te i sa klijentima i pomogao bi kod evidencije svih podataka i uvid u količinu obavljenog posla.

### 1.3 Definicije, akronimi i skraćenice

### 1.4 Reference
1.	Korisnički zahtjev moodle - [Link](file:///C:/Users/PC/Downloads/Korisni%C4%8Dki%20zahtjevi%20-%20Model%20pra%C4%87enja%20APP.pdf)
2.	“830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. - [Link](http://www.math.uaa.alaska.edu/~afkjm/cs401/IEEE830.pdf)
3.      INCOSE karakteristike zahtjeva - [Link](https://elf.foi.hr/pluginfile.php/174220/mod_resource/content/2/INCOSE%20karakteristike%20zahtjeva.pdf)

### Struktura dokumenta
U poglavlju 2. opisujemo osnovne funkcije softvera Easy&Done, opisujemo interakcije koje ima sa drugim sustavima, hardverima i ostalim tehnologijama te softverima.
U poglavlju 3. definiraju se funkcionalni zahtjevi kako bi programerima i ostatku tima pomogla da osmisle i implementiraju rješenje te testiraju Clean&Done softver.
U poglavlju 4. navode se nefunkcionalni zahtjevi koji su potrebni kod arhitekture rješenja te odabira tehnologija koje će se koristiti.
U poglavlju 5. vizualno prikazujemo Clean&Done tako da prikažemo grafički interakcije.

## 2.	OPĆENITI OPIS
### 2.1.	Perspektiva proizvoda
Clean&Done je osmišljen da bude softverska zamjena na sadašnji naćin komunikacije u obrtu koji se sastoji od više različitih medija komunikacije koji samo usporavaju cijeli proces te su podložni greškama pa bi Clean&Done ujedinio sve njih, informatizirao te automatizirao. Riješenje bi se trebalo sastojati od aplikacije koja bi se mogla koristiti na više platforma(tableta,mobitela i računala) svih korisnika te bi baza podataka automatski izmjenjivala podatke pošto nije jedinstvena a svi bi u nekim granicama trebali moći joj pristupiti i vidjeti. Aplikacija bi trebala biti u interakciji sa nekim obavještajnim poslužiteljem pošto klijenti neće imati instaliran Clean&Done.

### 2.2.	Funkcije proizvoda
Mogučnosti koje očekuju naručitelji/korisnici Clean&Done softver riješenja su:
1.Odabir usluge koja će se obavljati
2.Svaka usluga da bude definirana
3.Pregled usluga
4.Pregled svih obavljenih usluga
5.Pregled svih zakazanih usluga
6.Uvid u zaposlenike
7.Dodavanje novog zaposlenika
8.Evidencija klijenata
9.Automatski podsjetnik za zakazani termin
10.Izvještaj
11.Različiti profili 

### 2.3.	Karakteristike korisnika
Korisnici koji budu koristili Clean&Done softver su zaposlenici obrta za usluge čišćenja te vlasnica. Neće svi imati istu razinu prava jer nekoriste je svi sa istom razinom ovlasti. Bit će dvije korisničke uloge: Voditeljica(vlasnica) i zaposlenici. Svi imaju dovoljno visoku razinu računalne i tehničke pismenosti potrebne za korištenje softvera.

### 2.4.	Ograničenja
Zbog potrebe zaštite podataka prema GDPR-u potrebno je napraviti da samo ovlaštene osobe mogu pristupiti podacima s time da neki imaju veće ovlasti od drugih. Hardverskih ograničenja nema a nema specifičnih ograničenja od strane naručitelja.

### 2.5.	Pretpostavke i ovisnosti
U vrijeme izrade softverskog rješenja ne očekujem promjene pošto usluge za koje radimo rješenje nije podložna velikim promjenama koje bi mogle izazvati promjene na razini softverskih zahtjeva. Ostalih problema nebi trebalo biti.

### 2.6.	Ostalo
Trenutno nema potrebe za elaboracijom dodatnih aspekata.

## 3.	FUNKCIONALNI ZAHTJEVI
Identifikator |  FZ1
-|-
Zahtjev | Sustav omogućuje odabir usluge
-|-
Obrazloženje | Osnovna svrha sustava je odabir usluge koja će se izvoditi
-|-
Način provjere | Usluge moraju biti zapisane u bazi podataka i dane  za odabir vlasnici.
-|-
Prioritet [1-5]	| 1
-|-
Izvor/Porijeklo	| Zaposlenici obrta za usluge čišćenja

Identifikator |  FZ2
-|-
Zahtjev | Sustav omogućuje pregled svih usluga
-|-
Obrazloženje | Osnovna svrha sustava je pregled svih usluga koje nude
-|-
Način provjere | Zapisane usluge moraju biti vidljive vlasnici a zaposlenici trebaju vidjeti usluge koje su im dane za obavljanje
-|-
Prioritet [1-5]	| 2
-|-
Izvor/Porijeklo	| Zaposlenici obrta za usluge čišćenja

Identifikator |  FZ3
-|-
Zahtjev | Sustav omogućuje pregled svih zakazanih i obavljenih usluga
-|-
Obrazloženje | Osnovna svrha sustava je pregled zakazanih i obavljenih usluga
-|-
Način provjere | Usluge koje su zakazane ili obavljene trebaju biti prikazane
-|-
Prioritet [1-5]	| 1
-|-
Izvor/Porijeklo	| Zaposlenici obrta za usluge čišćenja

Identifikator |  FZ4
-|-
Zahtjev | Sustav omogućuje uvid u zaposlenike i dodavanje 
-|-
Obrazloženje | Svrha sustava je da vlasnica može vidjeti sve zaposlenike te dodati novoga
-|-
Način provjere | Zaposlenici trebaju biti zapisani u bazi podataka te bi se trebao moći dodati novi zaposlenik
-|-
Prioritet [1-5]	| 3
-|-
Izvor/Porijeklo	| Zaposlenici obrta za usluge čišćenja

Identifikator |  FZ5
-|-
Zahtjev | Sustav omogućuje evidenciju klijenata
-|-
Obrazloženje | Svrha sustava je ta da se mogu pregledati svi klijenti
-|-
Način provjere | Vlasnica treba moći pregledati sve klijente koje su imali i njihove podatke koji su zapisani u bazi.
-|-
Prioritet [1-5]	| 2
-|-
Izvor/Porijeklo	| Zaposlenici obrta za usluge čišćenja

Identifikator |  FZ6
-|-
Zahtjev | Sustav omogućuje izradu izvještaja 
-|-
Obrazloženje | Svrha sustava je da može napraviti izvještaj o svim zaposlenicima i uslugama
-|-
Način provjere | Izvještaj mora biti zapisan u bazi podatake i vidljiv vlasnici
-|-
Prioritet [1-5]	| 3
-|-
Izvor/Porijeklo	| Zaposlenici obrta za usluge čišćenja

Identifikator |  FZ7
-|-
Zahtjev | Sustav omogućuje automatsko slanje podsjetnika klijentima
-|-
Obrazloženje | Program bi trebao automatski poslati podsjetnik klijentima kako bi ih se obavijestilo o nadolazećem terminu obavljanja usluge.
-|-
Način provjere | Napraviti ćemo termin za klijenta i provjeriti dali ih je sustav podsjetio.
-|-
Prioritet [1-5]	| 4
-|-
Izvor/Porijeklo	| Zaposlenici obrta za usluge čišćenja

Identifikator |  FZ8
-|-
Zahtjev | Sustav omogućuje pregled napravljenog izvještaja
-|-
Obrazloženje | Sustav mora omogućit pregled svih napravljenih izvještaja
-|-
Način provjere | Napraviti izvještaj te pregledati dali su zapisane u bazi
-|-
Prioritet [1-5]	| 4
-|-
Izvor/Porijeklo	| Zaposlenici obrta za usluge čišćenja

Identifikator |  FZ9
-|-
Zahtjev | Sustav omogućuje Više profila sa različitim ovlastima samo autentificiranim korisnicima
-|-
Obrazloženje | Sustav mora omogućit prijavu u sustav korisnicima te njihove profile
-|-
Način provjere | Upist dobre podatke te krive podatke da provjerimo dali radi samo na pravim korisnicima
-|-
Prioritet [1-5]	| 3
-|-
Izvor/Porijeklo	| Zaposlenici obrta za usluge čišćenja

### 3.1.	Dinamika realizacije zahtjeva (engl. Apportioning of requirements)
U inicijalnoj verziji softvera realizirani budu ovi zahtjevi:
•	FZ1-Sustav omogućuje odabir usluge
•	FZ2-Sustav omogućuje pregled svih usluga
•	FZ3-Sustav omogućuje pregled svih zakazanih i obavljenih usluga
•	FZ4-Sustav omogućuje uvid u zaposlenike i dodavanje 
•	FZ6-Sustav omogućuje izradu izvještaja 
•	FZ9-Sustav omogućuje Više profila sa različitim ovlastima samo autentificiranim korisnicima

U narednim verzijama se planira realizacija ostalih zahtjeva:
•	FZ5-Sustav omogućuje evidenciju klijenata
•	FZ7-Sustav omogućuje automatsko slanje podsjetnika klijentima 
•	FZ8-Sustav omogućuje pregled napravljenog izvještaja 

## 4.	NEFUNKCIONALNI ZAHTJEVI

### 4.1.	 Izgled softvera
NFZ1-Sustav preko grafičkog sučelja ulazi u interakciju s korisnikom
NFZ2-Sustav koristi formalan i korporativan stil

### 4.2.	Upotrebljivost softvera
NFZ3-sustav nudi provjeru ispravnosti

### 4.3.	Performanse softvera
NFZ4-Sustav može koristiti minimalno 5 korisnika istovremeno
NFZ5-sustav je dostupan tijekom cijele godine

### 4.4.	Izvođenje softvera i okruženje
NFZ6-Sustav radi sa računalima s Windows 10 ili novijim OS-om

### 4.5.	Sigurnost i privatnost
NFZ7-sustav radi u skladu sa GDPR-om
NFZ8-Sustav omogućava korištenje sustava samo autenticiranim korisnicima

### 4.6.	Ostalo
Nema identificiranih dodatnih nefunkcionalnih zahtjeva

## 5.	SKICE ZASLONA
### 5.1 Skica prijave u sustav
![image](https://user-images.githubusercontent.com/100692642/226318917-b41fc3fb-2d03-4c96-8ae6-0b9364216590.png)

### 5.2 Skica ekrana vlasnice
![image](https://user-images.githubusercontent.com/100692642/226319344-06f4bb2b-08b9-4eab-9415-ee98bce158c1.png)


### 5.3 Skica ekrana zaposlenika
![image](https://user-images.githubusercontent.com/100692642/226319426-46884fce-1078-4bb9-955f-0faf68815b4a.png)


### 5.4 Skica menija svih zaposlenika
![image](https://user-images.githubusercontent.com/100692642/226319524-d8bba9da-04d2-4c88-a0eb-8f92b9dce6fe.png)

### 5.5 Prototip
https://www.figma.com/file/g0n9OmmMYrIMuw5C9Qej7I/Untitled?t=5yCBNNQmEHPN61Q6-6
https://www.figma.com/file/g0n9OmmMYrIMuw5C9Qej7I/Untitled?t=5yCBNNQmEHPN61Q6-1