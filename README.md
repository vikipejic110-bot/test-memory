# Memory Wellness 1.3.2 – potvrda rezervacije iz emaila

[Preuzmi kompletan plugin ZIP](https://github.com/vikipejic110-bot/test-memory/raw/refs/heads/delivery/memory-wellness-1.3.2-20261201/Memory-Wellness-1.3.2.zip)

Ispravljen je tok otvaranja dugmadi Odobri/Odbij/Otkaži iz emaila. Potvrda se otvara na zasebnoj zaštićenoj stranici, bez oslanjanja na dostupnost stranice u administratorskom meniju. Ako prijava nije aktivna, WordPress vodi na prijavu i vraća na isti zahtjev i radnju. Za pogrešan nalog prikazuje se poruka i mogućnost prijave administratorskim nalogom.

Već poslani emailovi sa starim admin.php linkovima preusmjeravaju se na istu novu potvrdu. Ne treba ponovo kreirati rezervacije ili slati nova obavještenja. Otvaranje emaila/linka ne mijenja termin. Potvrda radnje zahtijeva manage_options, POST i nonce. Email primaoci ne dobijaju WordPress prava samim prijemom poruke.

## Nadogradnja

1. Napravite novu rezervnu kopiju baze i trenutnog plugina.
2. WordPress → Plugini → Dodaj novi → Otpremi plugin → izaberite ovaj ZIP bez raspakivanja.
3. Instaliraj sada → Zamijeni trenutni plugin otpremljenim. Stari plugin nemojte prethodno brisati.
4. Ponovo otvorite isto dugme iz emaila i na stranici provjerite podatke, pa kliknite Potvrdi odobrenje/odbijanje/otkazivanje.

Podaci, linkovi, QR kodovi, email primaoci, postavke, istorija, Royal izuzimanje, podsjetnici i izgled gostovog vodiča ostaju sačuvani. Nema promjene šeme niti prepisivanja podataka. Folder i glavni naziv plugina ostaju isti.

Ako email aplikacija otvara zaseban preglednik, u njemu mora postojati WordPress administratorska prijava; može se izabrati Otvori u Chromeu/Safariju. Ova ispravka ne zaobilazi ograničenja korisničkog naloga niti pravila hostinga/login dodataka.

## Provjera

Lokalna nadogradnja aktivnog 1.3.1 na 1.3.2 sačuvala je sve postojeće tabele, šifrovane postavke i metapodatke neizmijenjene. Provjereni su stari i novi email linkovi, povratak poslije prijave, već prijavljen administrator sa simuliranim blokiranim menijem, zasebna mobilna potvrda, POST odobrenje/odbijanje/otkazivanje, GET/HEAD bez izmjena, nedostajuća/istekla prijava, pogrešan nalog i promjena naloga, nonce, istekao termin, neispravni parametri i zaštita od spoljnog preusmjeravanja.

Pravila i transakcijski kod rezervacija, šifrovanje, podaci, korisnička prava i postavke nisu promijenjeni. Nisu pristupani stvarna rezervacija sa korisnikovih slika, produkcijski WordPress nalog, privatni linkovi niti stvarna prijemna sandučad. Hosting/login konfiguracija produkcije nije testirana.

SHA-256: `40840273b7a61c2ae4335e21b794942c642c81e30cad0f218305e8c9e6f639ef`
