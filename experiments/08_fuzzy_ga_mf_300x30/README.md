# 08 - Hranice membership funkcií s pravidlami z experimentu 07 (300 generácií × 30 jedincov)

## Parametre genetického algoritmu

| parameter | hodnota |
|---|---|
| veľkosť populácie | 30 |
| počet generácií | 300 |
| elitní jedinci | 2 (zúčastňujú sa turnaja) |
| noví náhodní jedinci | 5 v generácii, iba ak sa 30+ generácií nenašlo lepšie riešenie |
| selekcia | turnajový výber (2 jedinci) |
| kríženie | jednobodové |
| mutácia | bit-flip, 10 % |
| jedinec | 12 génov × 3 bity (4 body pre green, red, interval) |
| prvá generácia | 30 náhodných jedincov |
| fitness | priemerné zdržanie vozidla |

## Parametre simulácie - Vissim

| parameter | hodnota |
|---|---|
| križovatka | `vissim/Pezinok_fixed.inpx` |
| dĺžka simulácie | 500 s |
| vyhodnotenie od | 120 s |
| SimRes | 5 |
| seed | 42 |
| intenzita dopravy | 900 voz/h |
| rozsah vstupov | 0–35 áut |
| rozsah výstupu | 5–36 s |

## Pravidlá z experimentu 07:

| green \ red | few | normal | a lot | very many |
|---|---|---|---|---|
| **few** | long | very long | short | short |
| **normal** | short | normal | short | short |
| **a lot** | short | short | long | short |
| **very many** | very long | very long | very long | normal |

## Výsledok

**Priemerné zdržanie: 29.98 s**

| premenná | body [p1, p2, p3, p4] |
|---|---|
| green | [5, 10, 17, 18] |
| red | [1, 2, 3, 8] |
| interval | [7, 14, 16, 17] |

Výsledné membership funkcie:

| | few / short | normal | a lot / long | very many / very long |
|---|---|---|---|---|
| green | [0, 0, 5, 10] | [5, 10, 17] | [10, 17, 18] | [17, 18, 35, 35] |
| red | [0, 0, 1, 2] | [1, 2, 3] | [2, 3, 8] | [3, 8, 35, 35] |
| interval | [5, 5, 7, 14] | [7, 14, 16] | [14, 16, 17] | [16, 17, 36, 36] |

### Priebeh fitness
![fitness](fitness.png)

### 3D plocha fuzzy systému
![surface 3D](surface_3d.png)