# API interna · Mètodes d'interfície

## 1. Introducció

Aquest document descriu els mètodes d'interfície definits en el fitxer `Main.java`.

Aquests mètodes s'encarreguen de mostrar títols, missatges, avisos, errors, targetes informatives i taules per facilitar la interacció amb l'usuari.

## 2. Paleta de colors ANSI

El programa utilitza seqüències ANSI per modificar els colors i l'estil dels textos que apareixen per pantalla.

| Constant | Codi ANSI | Funció |
|---|---|---|
| `RST` | `\u001b[0m` | Restableix el format original. |
| `BLD` | `\u001b[1m` | Activa la negreta. |
| `DIM` | `\u001b[2m` | Mostra el text atenuat. |
| `BCK` | `\u001b[30m` | Color negre del text. |
| `RED` | `\u001b[91m` | Color roig brillant. |
| `GRN` | `\u001b[92m` | Color verd brillant. |
| `YLW` | `\u001b[93m` | Color groc brillant. |
| `BLU` | `\u001b[94m` | Color blau brillant. |
| `PUR` | `\u001b[95m` | Color porpra brillant. |
| `CYN` | `\u001b[96m` | Color cian brillant. |
| `WHT` | `\u001b[97m` | Color blanc brillant. |
| `EMP` | Cadena buida | No aplica cap format. |
| `BRED` | `\u001b[41m` | Fons roig. |
| `BGRN` | `\u001b[42m` | Fons verd. |
| `BYLW` | `\u001b[43m` | Fons groc. |

## 3. Etiquetes d'estat (insígnies)

Les insígnies permeten identificar visualment l'estat dels clients i dels productes.

Es defineixen en el constructor `Main()`.

| Constant | Text mostrat | Funció |
|---|---|---|
| `BADGE_ACTIU` | ACTIU | Indica que un client està actiu. |
| `BADGE_BAIXA` | BAIXA | Indica que un client està donat de baixa. |
| `BADGE_EN_ESTOC` | EN ESTOC | Indica que un producte està disponible. |
| `BADGE_BAIX` | BAIX | Indica un nivell d'estoc baix. |
| `BADGE_ESGOTAT` | ESGOTAT | Indica que un producte no té existències. |

Les insígnies combinen colors de fons, colors de text i negreta.

## 4. Mètodes de text i errors

### `void titol(String text)`

Mostra un títol destacat en color groc i negreta.

### `void nota(String text)`

Mostra una nota informativa en format de text atenuat.

### `void ok(String text)`

Mostra un missatge de confirmació d'una operació realitzada correctament. Utilitza un fons verd i el text ÈXIT.

### `void error(String text)`

Mostra un missatge d'error amb fons roig i el text ERROR.

### `void avis(String text)`

Mostra un avís amb fons groc i el text ATENCIÓ.

### `void pregunta(String text)`

Mostra una pregunta o sol·licitud de dades amb color cian.

Aquest mètode únicament imprimeix el missatge. La resposta es llig posteriorment amb `scanner.nextLine().trim()`.

### `void opcio(String text)`

Mostra un missatge per indicar a l'usuari que ha de seleccionar una opció.

Aquest mètode tampoc llig la resposta de l'usuari.

### `void dada(String etiqueta, String valor)`

Mostra una dada formada per una etiqueta i un valor.

L'etiqueta apareix en color cian i el valor en blanc i negreta.

### `void capcalera(String color, String text)`

Mostra una capçalera delimitada per línies horitzontals i verticals.

Rep dos paràmetres:

- `color`: color ANSI que s'utilitzarà en la capçalera.
- `text`: missatge que apareixerà dins de la capçalera.

La capçalera té una amplada de 77 caràcters i completa l'espai restant amb espais en blanc.

### Exemple visual

Una possible representació dels missatges del programa és:

```text
✦ PANELL DE CONTROL ✦

[✔ ÈXIT] Client registrat correctament.

[⚠ ATENCIÓ] Comprova les dades introduïdes.

[✘ ERROR] No s'ha trobat el client.

▪ Nom complet del client:
```

Els colors i formats reals depenen de les seqüències ANSI utilitzades.

## 5. Mètodes d'estructura visual

### `void mostrarTargetes(String[] titols, String[] valors)`

Mostra informació mitjançant targetes visuals.

Rep dos vectors:

- `titols`: conté els títols de les targetes.
- `valors`: conté els valors informatius que apareixeran en cada targeta.

Utilitza quatre colors diferents: cian, blau, porpra i verd. Si hi ha més de quatre targetes, els colors es repeteixen.

Cada targeta està formada per una part superior, un títol, un valor i una part inferior.

### `void mostrarTaula(String[] capcaleres, int[] amplades, String[][] files, int numFiles)`

Mostra informació organitzada en files i columnes.

Paràmetres:

- `capcaleres`: noms de les columnes.
- `amplades`: amplada assignada a cada columna.
- `files`: matriu amb les dades que es mostraran.
- `numFiles`: nombre de files que s'han de mostrar.

Si no hi ha registres, mostra el missatge `(No hi ha cap registre per mostrar)`.

Les files alternen els colors del text per facilitar la lectura. La primera columna apareix destacada en groc i negreta.

### Càlcul de l'amplada visible

El mètode utilitza aquesta expressió:

```java
files[f][c].replaceAll("\u001b\\[[;\\d]*m", "").length()
```

Aquesta instrucció realitza dues operacions:

1. `replaceAll(...)` elimina les seqüències de colors ANSI del text.
2. `length()` calcula la longitud del text després d'eliminar aquestes seqüències.

Això és necessari perquè els codis ANSI no s'han de comptar com a caràcters visibles.

El resultat permet calcular correctament els espais en blanc necessaris per mantindre les columnes alineades.