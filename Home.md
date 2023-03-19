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