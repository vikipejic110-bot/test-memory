# Memory – uputstva za goste i Wellness 1.3.0

[Preuzmi kompletan WordPress plugin ZIP](https://github.com/vikipejic110-bot/test-memory/raw/refs/heads/delivery/memory-wellness-1.3.0-20261128/Memory-Wellness-1.3.0.zip)

Nadogradnja postojećeg plugina. Folder i glavni naziv ostaju `memory-guest-guide/memory-guest-guide.php`.

- Email za nove zahtjeve, podesivi primaoci i probni email.
- Detalji zahtjeva i dnevni pregled slobodnih/zauzetih termina u emailu.
- Odobri/Odbij/Otkaži iz emaila uz administratorsku prijavu i potvrdu.
- Uredivi SR/EN nazivi prijave, odjave, Wellness oznake i naslova rezervacije.
- Royal Spa Memory bez novih rezervacija zajedničkog Wellnessa; ostali apartmani nastavljaju kao do sada. Vodič i postojeći link ostaju važeći.
- Jasan pregled vlastitih rezervacija gosta iznad Wellness kartice, sa statusima i datumom/vremenom.
- Podsjetnik 30 minuta prije potvrđenog termina i pregled slobodnih perioda danas na otvorenom gostovom linku.

## Instalacija i očuvanje podataka

1. Napravite novu rezervnu kopiju baze i trenutnog plugina.
2. WordPress → Plugini → Dodaj novi → Otpremi plugin → izaberite ZIP bez raspakivanja.
3. Kliknite Instaliraj sada, pa Zamijeni trenutni plugin otpremljenim.
4. Ne brišite prethodno stari plugin i ne mijenjajte WordPress sigurnosne ključeve.
5. Provjerite postojeći gostov link i Wellness panel.

Ako hosting blokira zamjenu sa 403, kroz hosting File Manager zamjenjuju se samo datoteke direktorija `wp-content/plugins/memory-guest-guide/`, uz prethodnu rezervnu kopiju. Baza se ne uvozi i postojeći zapisi se ne brišu.

## Podešavanje novih funkcija

**Email:** Uputstva za goste → Wellness → Radno vrijeme i podešavanja → Email adrese primalaca. Unesite adrese, sačuvajte i kliknite Pošalji probni email. Slanje koristi WordPress/SMTP; provjerite stvarni prijem poruke. Prazno polje isključuje email obavještenja.

**Nazivi:** Uputstva za goste → Zajedničko uputstvo → Srpski/English. Mijenjaju se nazivi prijave/odjave i Wellness oznaka/naslov. Isto se može podesiti za pojedinačni apartman; prazno nasljeđuje zajedničku vrijednost.

**Royal:** Prepoznaje se po postojećem apartmanu/nazivu. Ako ga u vodiču vodite pod brojem ili drugim nazivom, označite i taj zapis u Wellness podešavanjima u listi apartmana bez zajedničkih rezervacija. Stari zahtjevi ostaju sačuvani i mogu se ručno riješiti.

**Podsjetnik:** Gostov link prikazuje vlastite statuse, datum i vrijeme. Podaci se osvježavaju svakih 15 sekundi i pri povratku na stranicu. Podsjetnik radi dok je važeći link otvoren; gostu se ne šalju email/SMS/push poruke kada je stranica zatvorena. Koristi se postojeća WordPress vremenska zona.

## Provjera

Lokalna nadogradnja sa 1.2.3 na 1.3.0 sačuvala je sve postojeće linkove/tokene, QR zapise, šifrovana podešavanja, apartmanske podatke, obavještenja i Wellness rezervacije/zaključane sate neizmijenjene. Nema nove migracije baze. Provjereni su administratorski obrazac i zaštite, tokovi odobravanja i otkazivanja iz emaila, SR/EN nazivi, Royal zaštita, mobilni prikaz, osvježavanje statusa, podsjetnik i konkurentni zahtjevi. Šest zahtjeva za isti termin dalo je jednu rezervaciju. Ponovljeni zahtjev ne šalje duple emailove, a neuspjela predaja emaila ne gubi rezervaciju.

Provjere su izvršene na WordPressu 7.1.5 / PHP 8.4.28 / MariaDB 11 / Chromiumu, uz presretanje emaila i bez pristupa produkcijskim gostima ili stvarnog slanja primaocima. U ZIP-u nisu testovi, baze, pristupni podaci ni testni korisnici. Produkcijski sajt nije mijenjan.

SHA-256: `48bdca1d47166bf3ddd7991c7864774a820186bcf78a90cf26fe593b9dedc595`
