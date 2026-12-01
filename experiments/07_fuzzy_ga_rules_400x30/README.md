# 07 - Pravidlá s membership funkciami z experimentu 06 (400 generácií × 30 jedincov)


## Parametre genetického algoritmu

| parameter | hodnota |
|---|---|
| veľkosť populácie | 30 |
| počet generácií | 400 |
| elitní jedinci | 2 (zúčastňujú sa turnaja) |
| noví náhodní jedinci | 5 v generácii, iba ak sa 30+ generácií nenašlo lepšie riešenie |
| selekcia | turnajový výber (2 jedinci) |
| kríženie | jednobodové |
| mutácia | bit-flip, 10 % |
| jedinec | 16 génov × 2 bity (výstupy 16 pravidiel) |
| gén pravidla | 2 bity => 0 - short, 1 - normal, 2 - long, 3 - very long |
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

## Pevné membership funkcie (z experimentu 06)

| premenná | body [p1, p2, p3, p4] |
|---|---|
| green | [0, 5, 7, 14] |
| red | [1, 2, 4, 7] |
| interval | [8, 9, 12, 14] |

## Výsledok

**Priemerné zdržanie: 29.60 s**

Výsledné pravidlá (v zátvorke pravidlo z experimentu 04):

| green \ red | few | normal | a lot | very many |
|---|---|---|---|---|
| **few** | long (normal) | very long (short) | short | short |
| **normal** | short (normal) | normal (long) | short | short |
| **a lot** | short | short (normal) | long | short (normal) |
| **very many** | very long | very long | very long | normal |

### Priebeh fitness
![fitness](fitness.png)

### 3D plocha fuzzy systému
![surface 3D](surface_3d.png)
