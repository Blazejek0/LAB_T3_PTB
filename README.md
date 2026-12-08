# Sprawozdanie T3 – Badanie podstawowych elementów toru radiowego

Zespół 53, ćwiczenie wykonane **03.12.2026**.
Termin oddania: 5 dni akademickich, czyli mniej więcej **do czwartku 10.12.2026**.

## Podział pracy

| Kto | Punkty | Folder | Co trzeba zrobić |
|---|---|---|---|
| **Osoba 1** | 1.1, 1.2, 1.3 | `osoba1_mieszacz_analizator/` | Mieszacz na analizatorze widma: tabela wszystkich składowych, izolacja L→X i R→X, nachylenie przemiany, wpływ modulacji 16QAM |
| **Osoba 2** | wstęp + 1.4, 1.5, 2.1, 2.2 | `osoba2_filtr_lustrzany_IQ/` | Cel ćwiczenia i aparatura, filtr 430 MHz, sygnał lustrzany, mieszacz kwadraturowy (obliczenie LO, oscyloskop), widmo I/Q na analizatorze |
| **Osoba 3** | 3.1, 3.2, 3.3 + wnioski + złożenie całości | `osoba3_VNA/` + `wspolne/wnioski.tex` | Pomiary na VNA: dopasowanie i izolacja mieszacza, filtr (pasmo, nachylenie, W60/3, faza, τg, dopasowanie), filtr dupleksowy |

Każdy pisze **tylko w swoim folderze** (`sekcja.tex`, Osoba 2 dodatkowo `wstep.tex`),
więc nie będzie konfliktów przy łączeniu.

## Jak to działa

```
main.tex                 <- składa wszystko w jedno sprawozdanie
preambula.tex            <- wspólne pakiety i komendy (nie ruszać bez uzgodnienia)
podglad_osobaN.tex       <- podgląd tylko swojej części
osoba1_.../sekcja.tex    <- tekst Osoby 1, zrzuty w img/
osoba2_.../wstep.tex     <- wstęp (Osoba 2)
osoba2_.../sekcja.tex    <- tekst Osoby 2, zrzuty w img/
osoba3_.../sekcja.tex    <- tekst Osoby 3, zrzuty w img/
wspolne/                 <- strona tytułowa, wnioski, załącznik z kartą zadań
DANE.md                  <- wszystkie dane z karty zadań i odczyty w jednym miejscu
instrukcja/              <- instrukcja do ćwiczenia (PDF)
```

* Piszesz swoją część → kompilujesz `podglad_osobaN.tex`.
* Na koniec Osoba 3 kompiluje `main.tex` (2 razy, żeby wygenerował się spis treści).
* Działa w Overleaf (wgrać całe repo jako ZIP albo podpiąć GitHub) i lokalnie (`pdflatex`).

## Szkice tekstu

W plikach `sekcja.tex` jest już **szkic tekstu**, tabele z wartościami odczytanymi ze
zrzutów i obliczenia. Można go przerabiać i pisać po swojemu – ma być prosto,
po studencku, bez udziwnień.

Czerwone napisy **[DO UZUPEŁNIENIA: ...]** (komenda `\UZUP{...}`) to rzeczy, które
trzeba sprawdzić albo sobie przypomnieć. **Przed oddaniem nie może zostać żaden.**
Sprawdzenie: `grep -rn UZUP --include=*.tex .`

Zrzuty mają w nazwie numer punktu, co pokazują i oryginalny numer z analizatora
(np. `1_2_IF_200MHz_801.jpg`). Pliki z dopiskiem `_dubel` to powtórzone pomiary –
zapasowe, nie trzeba ich wstawiać.

## Rzeczy do przypomnienia (najważniejsze)

1. **Moc RF na SMBV100A w p. 1.2** – potrzebna Osobie 1 (izolacja R→X, nachylenie przemiany) i Osobie 2 (p. 1.4). Jeśli było 0 dBm, nachylenie wychodzi ok. 7,1 dB.
2. **Co było włączone na zrzutach 829–834** (p. 1.5, Osoba 2).
3. **Czym różnią się zrzuty 826–828** (p. 1.4, Osoba 2).
4. **Jakie zniekształcenie było na oscyloskopie** (QuickPrint3 i 4, zadanie dodatkowe, Osoba 2).
5. **Dokładna częstotliwość LO w p. 2.1** – 942 czy 943 MHz (Osoba 2).
6. Szybkość symbolowa 16QAM w p. 1.3 (Osoba 1).
