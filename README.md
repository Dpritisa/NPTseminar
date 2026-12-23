# Tečajni analizator

Prijedlog seminarskog rada - Dino Pritišanac

## Opis zadatka

Potrebno je napraviti Python program koji dohvaća i analizira tečajeve valuta
s tečajne liste Hrvatske narodne banke. Podaci se dohvaćaju s javnog HNB
API-ja (<https://api.hnb.hr/>).

GUI će biti podijeljen u dva dijela. Na lijevoj strani korisnik bira valute
(npr. USD, GBP, CHF) i vremensko razdoblje te ima kalkulator za
preračunavanje iznosa iz jedne valute u drugu. Na desnoj strani prikazuju se
tablica tečajeva i graf kretanja tečaja kroz odabrano razdoblje.

Za odabrano razdoblje program će izračunati statistiku: najniži, najviši i
prosječni tečaj, postotnu promjenu i volatilnost. Korisnik će imati
mogućnost spremanja dohvaćenih tečajeva i statistike u CSV, JSON i PDF (PDF
sadrži i graf).

## Grafičko korisničko sučelje

GUI će se izraditi bibliotekom **Tkinter** (s modulom `ttk` za widgete), koja
dolazi uz Python. Graf kretanja tečaja crtat će se bibliotekom
**matplotlib** i bit će ugrađen u Tkinter prozor (`FigureCanvasTkAgg`).

## U zadatku će se:

- **PEP8:** sav kod pisat će se prema PEP8 standardu i provjeravati alatom
  `flake8`.
- **PEP484 i PEP526:** sve funkcije i metode imat će type hintove, a
  varijable i atributi klasa anotacije tipova. Tipovi će se provjeravati
  alatom `mypy`.
- **Dekoratori:** koristit će se za logiranje svih iznimki u programu i
  njihovo spremanje u datoteku `log.txt`, za mjerenje vremena izvođenja
  funkcija (`@timer`) i za ponovni pokušaj neuspjelih mrežnih poziva
  (`@retry`).
- **Closures:** tvornica konvertera valuta (`make_converter("USD", "EUR")`
  vraća funkciju za preračunavanje) i brojač poslanih API zahtjeva.
- **Interfaces, protocols i ABC:** definirat će se apstraktna klasa
  `Exporter` s implementacijama za spremanje podataka u CSV, JSON i PDF te
  protokol `RateSource` za izvor tečajeva, kako bi se HNB API mogao zamijeniti
  drugim izvorom.
- **Concurrency modeli:**
  - `asyncio` i biblioteka `aiohttp` za istovremeno dohvaćanje tečajeva po
    dijelovima razdoblja (po 15 dana),
  - `threading` kako bi GUI ostao responzivan dok se podaci dohvaćaju,
  - `multiprocessing` (`ProcessPoolExecutor`) za paralelni izračun
    statistike po valutama.
- **Doctest i unittest:** doctestovi za funkcije preračunavanja i
  statistike, a unittestovi za exportere i dohvat podataka (s mockanim HNB
  API-jem).
- **Design patterns:** Strategy i Factory za odabir formata izvoza, Observer
  za osvježavanje GUI-ja kad stignu novi podaci te Singleton za postavke
  aplikacije.

## Tehnologije

| | |
| --- | --- |
| Verzija Pythona | **3.12** |
| GUI | Tkinter (`ttk`) |
| Graf | matplotlib |
| Dohvat podataka | asyncio + aiohttp |
| PDF izvještaji | reportlab |
| Provjera koda | flake8, mypy |
| Testovi | unittest, doctest |

Sve vanjske biblioteke bit će navedene u datoteci `requirements.txt`.
