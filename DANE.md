# Dane do sprawozdania – wszystko w jednym miejscu

## Z karty zadań (03.12.2026, zespół 53)

### Część 1 – analizator widma i generatory (mieszacz ZFM-2000)
| Parametr | Wartość |
|---|---|
| Generator RF | SMBV100A → wejście R |
| Generator LO | ESG-D2000A → wejście L |
| Analizator widma | N9322C ← wyjście X |
| f_RF | **1900 MHz** |
| f_LO | **1700 MHz** |
| Poziom RF | max 10 dBm (**ile dokładnie – do przypomnienia**) |
| Poziom LO | **7 dBm** |
| Liczba harmonicznych RF na ekranie | co najmniej **3** |
| Modulacja w p. 1.3 | **16QAM** |
| Filtr dolnoprzepustowy w p. 1.4 | f3dB = **430 MHz** |
| Trzeci generator (p. 1.5) | HP8348B, przez sumator przed wejściem R |
| Modulacja sygnału lustrzanego | FM, dewiacja **0,19 MHz** |

Obliczone: f_IF = 1900 − 1700 = **200 MHz**, f_sumy = **3600 MHz**,
częstotliwość lustrzana f_L = f_LO − f_IF = **1500 MHz**.

### Część 2 – dwa generatory, oscyloskop, analizator widma (mieszacz kwadraturowy)
| Parametr | Wartość |
|---|---|
| Długość linii opóźniającej | **5,3 cm** |
| Modulacja na SMBV100A | **QPSK** |
| Przepływność | **2 Msym/s** |
| Oscyloskop | MSO2202A |
| Filtr dolnoprzepustowy w p. 2.2 | f3dB = **5 MHz** |

Obliczenie LO (z kartki z zajęć):
λ/4 = 5,3 cm → λ = 0,212 m; v = 2/3·c → f = (2/3 · 299 792 458) / 0,212 ≈ **942,7 MHz** (≈ 942 MHz)

### Część 3 – wektorowy analizator sieci ZND
| Punkt | Parametr | Wartość |
|---|---|---|
| 3.1A | dopasowanie wejścia R, sygnał na L | 7 dBm, **1700 MHz** |
| 3.1B | izolacja R→X, zakres | **10 – 2000 MHz**, L: 7 dBm, 1700 MHz |
| 3.2A | filtr HMC/LMC, zakres | **0,1 – 650 MHz** |
| 3.2A | początek pasma zaporowego | poziom **−60 dB** |
| 3.2A | nachylenie liczyć między | −10 dB a −30 dB |
| 3.3 | filtr dupleksowy, zakres | **1500 – 2200 MHz**, kombinacje TX-ANT, RX-ANT, TX-RX |

## Najważniejsze odczyty ze zrzutów

### 1.2 (bez modulacji) – poziomy składowych
| f [MHz] | pochodzenie | poziom [dBm] | zrzut |
|---|---|---|---|
| 200 | fRF − fLO (IF) | −7,07 | 801 |
| 3600 | fRF + fLO | −18,19 | 802 |
| 1700 | przenikanie LO | −47,82 | 803 |
| 1900 | przenikanie RF | ok. −26 (z siatki, brak markera) | 804 |
| 1500 | 2fLO − fRF | −57,75 | 806 |
| 2100 | 2fRF − fLO | −57,17 | 805 |
| 2300 | 3fRF − 2fLO | −53,69 | 808 |
| 3800 | 2fRF | −66,88 | 807 |
| 5700 | 3fRF | −30,88 | 819 |

Izolacja L→X = 7 − (−47,82) = **54,8 dB**. Izolacja R→X i nachylenie przemiany – zależą od P_RF.

### 1.3 (16QAM)
IF −28,22 dBm (809), 3600: −39,07 (811), LO −47,73 (812, bez modulacji!), RF −46,20 (813),
1500: −76,50 (815), 2100: −78,42 (814), 2300: −80,19 (817), 3800: −83,08 (816), 5700: −56,92 (818).

### 1.4 (filtr 430 MHz)
IF z filtrem −7,89 dBm (825) vs bez filtru −7,07 dBm → filtr ok. 0,8 dB strat.

### 1.5 (sygnał lustrzany 1500 MHz), poziom na 200 MHz
829: widok całości, 830: −25,62, 831: −12,79, 832: −15,79, 833: −25,86, 834: −13,08 dBm.

### 2.1 / 2.2
Symbol na oscyloskopie ≈ 2,5 dz. × 200 ns = 500 ns = 1/(2 Msym/s).
Widmo pasma podstawowego: zera co 2 MHz (marker 2,00 MHz: −72,4 dBm), z filtrem 5 MHz widmo powyżej ok. 6 MHz w szumie.

### 3.1
S11 wejścia R: najlepsze −17,6 dB przy 1,35 GHz, przy 1,7–2 GHz ok. −11 dB, przy 10 MHz ok. −2 dB.
Izolacja R→X: ok. 32,8 dB (0,4–1 GHz), dołek 52,3 dB przy 1,445 GHz, 25,9 dB przy 1,7 GHz.

### 3.2 (filtr)
f3dB = 46,22 MHz; −10 dB: 47,78 MHz; −30 dB: 51,22 MHz; −60 dB: 58,99 MHz
Nachylenie ≈ −5,8 dB/MHz; W60/3 = 58,99 / 46,22 ≈ **1,28**
Grupowy czas przejścia: 48,4 / 51,7 / 57,7 / 70,7 ns (rośnie przy krawędzi pasma)
S11 w paśmie < ok. −16 dB, minima −62,3 dB (8,82 MHz) i −41,3 dB (42,03 MHz)

### 3.3 (duplekser)
| | TX-ANT | RX-ANT | TX-RX |
|---|---|---|---|
| pasmo 3 dB [GHz] | 1,8026 – 1,8874 | 1,7031 – 1,7879 | – |
| środek [GHz] | 1,8445 | 1,7450 | – |
| szerokość [MHz] | 84,8 | 84,9 | – |
| straty [dB] | 1,67 | 1,50 | – |
| izolacja [dB] | – | – | ≥ 54,3 |
