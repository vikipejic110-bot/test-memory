# Memory Wellness 1.3.1

[Preuzmi kompletan plugin ZIP](https://github.com/vikipejic110-bot/test-memory/raw/refs/heads/delivery/memory-wellness-1.3.1-20261128/Memory-Wellness-1.3.1.zip)

- Gostu se prikazuju samo tekući i predstojeći termini. Prošli termini ostaju u administratorskoj istoriji.
- Prije početka: datum i period rezervacije, uz vrijeme do početka.
- Tokom termina: status da je u toku i preostalo vrijeme korišćenja.
- Po isteku termin nestaje sa otvorene stranice, uključujući slučaj privremenog prekida veze.
- Podsjetnik unutar 30 minuta prije početka ostaje dostupan.
- Uklonjene su vertikalne obojene linije i jake statusne pozadine, uz neutralan izgled usklađen s vodičem.

## Nadogradnja

Napravite novu rezervnu kopiju baze i trenutnog plugina. U WordPressu otvorite Plugini → Dodaj novi → Otpremi plugin, odaberite ZIP bez raspakivanja, pa Zamijeni trenutni plugin otpremljenim. Stari plugin nemojte prethodno brisati. Folder i glavni naziv ostaju isti.

Ne treba ponovo unositi podešavanja: email primaoci, tekstovi, vremena, Royal izuzimanje, linkovi, QR kodovi i sve rezervacije ostaju sačuvani. Istorijski zapisi se ne brišu niti im se automatski mijenja status. Odbijeni/otkazani zahtjev prikazuje se samo do kraja odgovarajućeg perioda; važeća ponovna rezervacija istog perioda ima prednost.

Odbrojavanje koristi vrijeme servera u postojećoj WordPress vremenskoj zoni. Ne oslanja se na datum/sat telefona. Provjerite da vremenska zona odgovara objektu; Banja Luka koristi Europe/Sarajevo. Ova nadogradnja ne mijenja postojeću vremensku zonu. Podsjetnici su na otvorenom gostovom linku.

## Provjera

U izolovanoj nadogradnji 1.3.0→1.3.1 sve postojeće tabele, zapisi, šifrovana podešavanja i metapodaci ostali su identični. Nema promjene šeme baze. PHP provjere i Chromium provjere prolaze za aktuelne/prošle termine, privatnost, ponovnu rezervaciju, SR/EN, mobilni i desktop prikaz. Virtuelni sat potvrđuje prelaz prije početka → termin u toku → uklanjanje po isteku, uz netačan sat uređaja i prekid veze.

Izmijenjeno je pet datoteka za prikaz, dokumentaciju i verziju. Kod upisa rezervacija, zaključavanja termina, emaila, administratorskih radnji, postavki, šifrovanja i linkova nije promijenjen. Produkcijski sajt nije mijenjan u pripremi paketa.

SHA-256: `9ceb39d280e129243f350dba90d02bba5a9fcb9535d7e0cbdf181a4efe7f2f76`
