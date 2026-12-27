# Memory Wellness 1.3.5

[Preuzmi kompletan WordPress ZIP](https://github.com/vikipejic110-bot/test-memory/raw/refs/heads/delivery/memory-wellness-1.3.5-20261227/Memory-Wellness-1.3.5.zip)

## Dva sata dnevno po apartmanu

Svi lični linkovi istog apartmana dijele 2 sata za izabrani datum. Računaju se zahtjevi na čekanju i potvrđene rezervacije, uključujući one koje su već završene. Odbijeni i otkazani termini oslobađaju sate.

- Poslije termina 08:00–09:00 ostaje još 1 sat. Gost vidi samo jednosatne termine.
- Poslije 2 sata, odjednom ili u dva navrata, gost za taj datum može samo poslati upit recepciji.
- Svaki drugi datum i svaki drugi apartman imaju svoj obračun.

## Kako recepcija odgovara

Gost izabere datum, otvori **Pošalji upit recepciji za dodatno vrijeme** i napiše kada želi doći. Za isti datum i isti link može imati jedan neodgovoreni upit.

Recepcija dobija obavještenje na podešene Wellness email adrese. U WordPressu otvara **Uputstva za goste → Upiti recepciji**, provjerava raspored i šalje odgovor. Gost ga vidi na istom privatnom linku dok link važi. Upit i odgovor ne zauzimaju vrijeme. Odobreno produženje recepcija posebno upisuje u Wellness raspored.

## Nadogradnja

Napravite rezervnu kopiju baze i dodatka. Otvorite **Dodaci → Dodaj novi → Otpremi dodatak**, odaberite ZIP bez raspakivanja i potvrdite zamjenu postojeće verzije. Nemojte prethodno brisati dodatak. Očistite keš sajta i CDN-a. Sačuvajte WordPress sigurnosne ključeve i izuzetke za privatne vodiče.

Glavni fajl ostaje `memory-guest-guide/memory-guest-guide.php`. Dodatak automatski dodaje zasebnu InnoDB tabelu za upite sa šifrovanim sadržajem poruka. Ranije rezervacije zadržavaju puno trajanje.

Za sve goste jednog apartmana izaberite isti apartman u panelu. Za starije linkove bez izbora apartmana dodatak pokušava povezivanje po nazivu ili broju vrata. Ako nema jednoznačnog podudaranja, spaja iste tekstualne oznake. Ako nedostaju i oznaka i odabrani apartman, gost može poslati upit dok recepcija ne poveže link s apartmanom. Provjerite vremensku zonu u **Podešavanja → Opšte**. Za BiH izaberite **Europe/Sarajevo**.

## Provjera

Testirana je zamjena aktivne verzije 1.3.4 na lokalnom WordPressu 7.2 uz PHP 8.3 i MariaDB 11.4, sa podacima iz verzija 1.3.2 i 1.3.4. Provjereno je da je svih 19 probnih linkova i 15 rezervacija, uključujući termine od 3 i 4 sata, ostalo neizmijenjeno. Provjereni su podešavanja, identičnost ličnog i stalnog QR koda prije i poslije nadogradnje, izuzetak za Royal Spa Memory i odobravanje iz starog emaila.

Testirani su završeni termini, zahtjevi na čekanju, istovremeni zahtjevi sa više linkova, odbijanja, otkazivanja, promjene termina, privatnost upita i odgovora, srpski i engleski prikaz na telefonu i računaru. Slanje email poruka provjereno je lokalno preko `wp_mail` bez isporuke na stvarne adrese.

SHA-256 `ad8cd7af4050427700114bab85dcb35044fc9cad7c74cab7fb68115b1a811da9`
