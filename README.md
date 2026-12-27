# Memory Wellness 1.3.4

[Preuzmi kompletan WordPress ZIP](https://github.com/vikipejic110-bot/test-memory/raw/refs/heads/delivery/memory-wellness-1.3.4-20261227/Memory-Wellness-1.3.4.zip)

## Kako gost rezerviše Wellness

1. Izaberite datum i trajanje od 1 ili 2 sata.
2. Kliknite na cijeli termin s oznakom **Slobodno**. Za dva sata prikazuju se samo slobodni termini od dva uzastopna sata. Ako izaberete 16:00–18:00, kvačica i oznaka **Izabrano** pojavljuju se na toj jednoj kartici.
3. Provjerite datum, vrijeme, trajanje i ime. Po želji otvorite **Dodaj napomenu**.
4. Kliknite na **Pošalji zahtjev za rezervaciju**. Rezervaciju potvrđuje domaćin.

Ako je preostao jedan sat, obrazac prikazuje jednosatne termine. Kada je dnevni limit iskorišćen, gost može pregledati svoje zahtjeve i izabrati drugi datum. Za dodatno vrijeme može se obratiti recepciji.

## Nadogradnja sa 1.3.3

Napravite rezervnu kopiju baze i dodatka. Otvorite **Dodaci → Dodaj novi → Otpremi dodatak**, odaberite ZIP bez raspakivanja i potvrdite zamjenu postojeće verzije. Nemojte prethodno brisati dodatak. Očistite keš sajta i CDN-a. Zadržite iste WordPress sigurnosne ključeve i izuzetke za privatne vodiče.

Glavni fajl ostaje `memory-guest-guide/memory-guest-guide.php`. Nema promjena strukture baze. Serverski limit od 2 sata dnevno po linku i dalje sabira zahtjeve na čekanju i potvrđene rezervacije. Ranije duže rezervacije zadržavaju puno trajanje.

## Provjera

Provjerena je zamjena aktivne verzije 1.3.3 na lokalnom WordPressu 7.2 uz PHP 8.3 i MariaDB 11.4. Upoređene su tabele dodatka, podešavanja i metapodaci prije i poslije nadogradnje. Svih 8 probnih linkova i 9 rezervacija, uključujući termine od 3 i 4 sata, ostali su neizmijenjeni. QR kodovi za lični i stalni link ostali su identični.

Testirani su srpski i engleski prikaz na telefonu i računaru, izbor 16:00–17:00 i 16:00–18:00, prekidi u rasporedu, automatsko osvježavanje, odvojene i istovremene rezervacije, izuzetak za Royal Spa Memory i odobravanje iz starog emaila. Email poruke su provjerene lokalno kroz `wp_mail`. Produkcijski SMTP nije korišćen.

SHA-256 `d65d4acedff35040950b7695940186ab2dc777cbdede5b76eda80d84f1979eb4`
