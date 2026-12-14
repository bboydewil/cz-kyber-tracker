# Kybernetické útoky v Česku

Veřejný a srozumitelný přehled kybernetických útoků a úniků dat, které zasáhly české firmy, úřady, nemocnice, školy a jejich zákazníky. Sleduje incidenty oznámené od 1. listopadu 2026.

**Web:** https://kyber.pavelchmelar.cz

![Náhled](og-image.png)

## Co stránka ukazuje

U každého incidentu najdete:

- **kdo byl zasažen** a v jakém odvětví,
- **co se stalo** a jestli služby fungují, mají omezení, nebo nejedou vůbec,
- **co mohlo uniknout** a koho se to týká,
- **jak moc je to jisté**: potvrzeno organizací, podezření na útok, nebo jen tvrzení útočníků,
- **co dělat**, pokud jste zákazníkem dané organizace,
- **zdroje** s odkazy na původní zprávy.

Tvrzení zločineckých skupin z jejich webů pro zveřejňování ukradených dat se vždy označují jen jako tvrzení, nikoli jako potvrzený fakt.

## Jak se data aktualizují

Přehled se aktualizuje automaticky každé 3 hodiny mezi 6:00 a půlnocí pražského času. Při každé aktualizaci se projdou:

- [ransomware.live](https://www.ransomware.live/country/CZE): oběti ransomwaru v Česku,
- zpravodajství z Lupa.cz, ČTK, ČT24, iROZHLASu, Seznam Zpráv, Novinek, iDNES, Aktuálně.cz, Deníku N a dalších médií,
- úřady: NÚKIB, ÚOOÚ, Policie ČR, DIA, CSIRT.CZ.

Všechna data a časy jsou v pražském čase.

## Struktura repozitáře

| Soubor | Účel |
|---|---|
| `index.html` | Celá stránka: vzhled, skript a data incidentů v bloku `<script id="data" type="application/json">` |
| `og-image.png` | Náhledový obrázek pro sdílení odkazu (1200×630) |
| `CNAME` | Vlastní doména pro GitHub Pages |
| `.nojekyll` | Vypíná zpracování přes Jekyll |

Stránka běží na GitHub Pages z větve `main`. Automatické aktualizace mění jen datový blok v `index.html`.

## Upozornění

Přehled slouží k informování veřejnosti a vychází z veřejně dostupných zdrojů. Nejde o oficiální stanovisko dotčených organizací ani úřadů. Pokud jste zasaženi, řiďte se pokyny dané organizace.

## Autor

Pavel Chmelar · Kyberbezpečnost
Tip na incident můžete poslat formulářem přímo na webu.
