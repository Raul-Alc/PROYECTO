# Interfície de consola

Els mètodes d'interfície mostren menús, taules i missatges al terminal amb codis ANSI i caràcters Unicode.

## Pantalla principal

| Signatura | Comportament |
| --- | --- |
| `void mostrarCapcaleraPrincipal()` | Mostra la capçalera d'inici del programa. |
| `void mostrarResumGeneral()` | Mostra quatre targetes amb el nombre de clients, els articles i les unitats en estoc, el nombre de vendes i l'import total facturat. |
| `void mostrarMenuPrincipal()` | Mostra les cinc opcions del menú principal. La lectura i l'execució de l'opció es fan en `main()`. |

## Mètodes de presentació

| Signatura | Comportament |
| --- | --- |
| `void titol(String text)` | Mostra un títol de secció. |
| `void nota(String text)` | Mostra una nota amb estil atenuat. |
| `void ok(String text)` | Mostra un missatge d'èxit en verd. |
| `void error(String text)` | Mostra un missatge d'error en roig. |
| `void avis(String text)` | Mostra un avís en groc. |
| `void pregunta(String text)` | Mostra una pregunta i deixa el cursor en la mateixa línia. |
| `void opcio(String text)` | Mostra una indicació per a triar una opció i deixa el cursor en la mateixa línia. |
| `void dada(String etiqueta, String valor)` | Mostra una etiqueta alineada i el valor associat. |
| `void capcalera(String color, String text)` | Mostra el text dins d'un requadre amb el color ANSI indicat. |
| `void mostrarTargetes(String[] titols, String[] valors)` | Mostra una targeta per cada títol. `titols[i]` i `valors[i]` corresponen a la mateixa targeta. Cal proporcionar un valor per cada títol i els títols poden tindre fins a 19 caràcters segons `String.length()`. |
| `void mostrarTaula(String[] capcaleres, int[] amplades, String[][] files, int numFiles)` | Mostra les primeres `numFiles` files. Cada columna necessita una capçalera i una amplada suficient per a la capçalera i el seu espai inicial. Les files que es mostren han de contindre un valor per columna. Si `numFiles` és `0`, es mostra un missatge sense registres. |

`pregunta` i `opcio` escriuen el text al terminal. El mètode que les invoca llig la resposta amb `scanner`.

## Camps de format

- Estils i reinici: `RST`, `BLD` i `DIM`.
- Colors de text: `BCK`, `RED`, `GRN`, `YLW`, `BLU`, `PUR`, `CYN` i `WHT`.
- Colors de fons: `BRED`, `BGRN` i `BYLW`.
- Cadena buida per a l'alineació: `EMP`.
- Etiquetes d'estat de clients: `BADGE_ACTIU` i `BADGE_BAIXA`.
- Etiquetes d'estat d'estoc: `BADGE_EN_ESTOC`, `BADGE_BAIX` i `BADGE_ESGOTAT`.

[Tornar a l'índex](README.md)