# Memory Wellness 1.3.6

[Preuzmi kompletan WordPress ZIP](https://github.com/vikipejic110-bot/test-memory/raw/refs/heads/delivery/memory-wellness-1.3.6-20261227/Memory-Wellness-1.3.6.zip)

## Broj obavještenja u WordPress meniju

Pored glavne stavke **Uputstva za goste** vidi se ukupan broj neobrađenih stavki čak i kada je podmeni zatvoren. U podmeniju **Wellness** prikazuje zahtjeve na čekanju, a **Upiti recepciji** neodgovorene upite sa važećih linkova. Ako postoje dva zahtjeva i jedan upit, glavni meni prikazuje **3**.

Brojač je vidljiv administratorima odmah po otvaranju stranice. Osvježava se svakih 15 sekundi u aktivnoj kartici i po povratku na nju. Kad recepcija obradi sve stavke, oznaka nestaje. Podešavanja i slanje email poruka ostaju isti.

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

Glavni fajl ostaje `memory-guest-guide/memory-guest-guide.php`. Za nadogradnju sa 1.3.5 nema izmjena u strukturi baze, gostovim linkovima ili načinu rezervisanja.

Za sve goste jednog apartmana izaberite isti apartman u panelu. Za starije linkove bez izbora apartmana dodatak pokušava povezivanje po nazivu ili broju vrata. Ako nema jednoznačnog podudaranja, spaja iste tekstualne oznake. Ako nedostaju i oznaka i odabrani apartman, gost može poslati upit dok recepcija ne poveže link s apartmanom. Provjerite vremensku zonu u **Podešavanja → Opšte**. Za BiH izaberite **Europe/Sarajevo**.

## Provjera

Na lokalnom WordPressu 7.2 uz PHP 8.3 i MariaDB 11.4 provjerena je zamjena aktivne verzije 1.3.5 novim ZIP-om. Poređenje prije i poslije instalacije potvrdilo je da su tabele dodatka, svih 8 probnih linkova, 8 rezervacija, raniji upit s odgovorom, podešavanja i QR kodovi za lični i stalni link ostali neizmijenjeni.

Provjereni su zatvoreni i otvoreni podmeni na stranici za ažuriranja, skupljeni meni i mobilni prikaz. Broj se promijenio sa 2 na 3 nakon upita gosta, zatim na 2, 1 i 0 pri obradi zahtjeva i odgovoru na upit. Nakon nove dvosatne rezervacije na čekanju ponovo se prikazao broj 1.

SHA-256 `b1dfd9883189822928dd68a1d328761814c954b66a10ef44cdf74a76ea39211a`
