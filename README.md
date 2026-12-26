# Memory Wellness 1.3.3

[Preuzmi kompletan WordPress ZIP](https://github.com/vikipejic110-bot/test-memory/raw/refs/heads/delivery/memory-wellness-1.3.3-20261226/Memory-Wellness-1.3.3.zip)

## Rezervacije preko gostovog linka

Gost bira datum, slobodno vrijeme početka i trajanje od 1 ili 2 sata. Obrazac prikazuje završetak i preostalo vrijeme za izabrani datum na srpskom i engleskom jeziku. Dva sata mogu se izabrati samo ako su oba uzastopna sata slobodna i ako su oba još na raspolaganju u dnevnom limitu.

Preko istog linka gost može rezervisati jedan termin od 2 sata ili dva odvojena termina po 1 sat. Server u istoj transakciji sabira zahtjeve na čekanju i potvrđene rezervacije za izabrani dan u WordPress vremenskoj zoni. Računaju se i sati koji su tog dana već prošli. Odbijanje ili otkazivanje oslobađa sate.

Za dodatno vrijeme gost se obraća recepciji. Ovlašćeni administrator i dalje može promijeniti trajanje i premjestiti termin. Ranije duže rezervacije ostaju u punom trajanju. Ako zbir dostigne ili pređe 2 sata, za taj datum nije moguće poslati novi zahtjev preko tog linka.

## Nadogradnja sa 1.3.2

1. Napravite rezervnu kopiju baze i trenutnog dodatka.
2. U WordPressu otvorite **Dodaci → Dodaj novi → Otpremi dodatak** i izaberite preuzeti ZIP bez raspakivanja.
3. Izaberite **Instaliraj sada → Zamijeni trenutni dodatak otpremljenim**. Nemojte prethodno brisati dodatak.
4. Očistite keš sajta i CDN-a. Zadržite postojeće izuzetke za privatne vodiče i iste WordPress sigurnosne ključeve.

Folder i glavni fajl ostaju `memory-guest-guide/memory-guest-guide.php`. Struktura baze se ne mijenja. Postojeći linkovi, QR kodovi, podešavanja, izuzimanje Royal Spa Memory, email obavještenja i ranije rezervacije ostaju sačuvani.

## Provjera paketa

Na lokalnoj instalaciji WordPressa 7.2 uz PHP 8.3 i MariaDB 11.4 provjerena je zamjena aktivne verzije 1.3.2 sa 8 probnih linkova i 19 rezervacija. Sadržaj tabela dodatka, postavke, metapodaci apartmana i probni QR kodovi bili su identični prije i nakon zamjene.

Provjereni su oba jezika, mobilni i desktop prikaz, rezervacije 2 sata i 1 + 1 sat, istovremeni zahtjevi, ponovljeno slanje, odbijanje, otkazivanje, promjena termina, istek linka, izuzeti apartmani i raniji termini od 3 i 4 sata. Testirani su stari email linkovi i potvrda ranijeg zahtjeva iz emaila. Poruke su provjerene lokalno kroz WordPress funkciju `wp_mail`. Isporuka preko produkcijskog SMTP servera nije testirana.

SHA-256 `5a65aaba8beec7fe0ec4b6561fa7d49c2730171e4e94a56e4bb6d0d4bcd6137b`
