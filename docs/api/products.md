# API del mòdul de productes i control d'estoc

Mètodes de consulta, cerca i visualització del catàleg, definits a `src/Main.java`.

## Vectors del mòdul

Les dades del catàleg s'emmagatzemen en vectors paral·lels: la posició `i` de cada vector correspon al mateix article.

| Vector / variable | Tipus | Descripció |
|---|---|---|
| `producteIds` | `int[]` | Identificador numèric de cada article |
| `producteNoms` | `String[]` | Nom de l'article |
| `producteCategories` | `String[]` | Categoria de l'article (p. ex. `Accessoris`) |
| `productePreus` | `double[]` | Preu unitari en euros |
| `producteEstoc` | `int[]` | Unitats disponibles en estoc |
| `producteCount` | `int` | Nombre d'articles actualment al catàleg |

## `void menuProductes()`

Bucle interactiu del catàleg de productes.

- Mostra la capçalera, la taula completa (`llistarProductes("")`) i el total d'articles (`producteCount / maxProductes`).
- Demana a l'usuari un text de cerca. Si l'entrada és buida (INTRO), torna al menú principal.
- Cerca una **coincidència exacta**: pel nom (ignorant majúscules) o per l'identificador, en els formats `1`, `01` o `#1`.
- Si hi ha coincidència exacta, obri la fitxa amb `gestionarProducte(idx)`.
- Si no n'hi ha, mostra les coincidències parcials amb `llistarProductes(entrada)` i pregunta si es vol donar d'alta un article nou amb aquest nom.

## `void llistarProductes(String filtre)`

Mostra en una taula els articles que contenen el text `filtre` en l'ID, el nom o la categoria (sense distingir majúscules). Amb `""` es mostren tots.

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `filtre` | `String` | Text a cercar; `""` mostra tot el catàleg |

Cada fila inclou una **barra visual de nivell d'estoc** de 10 caselles, calculada com `Math.min(10, estoc / 3)` blocs plens (30 unitats o més = barra plena), i una etiqueta de disponibilitat:

| Estoc | Color | Etiqueta |
|---|---|---|
| `> 10` | Verd | `EN ESTOC` |
| `1..10` | Groc | `BAIX` |
| `0` | Roig | `ESGOTAT` |

## `void gestionarProducte(int idx)`

Mostra la fitxa detallada de l'article de la posició `idx` i permet actuar sobre ell.

| Paràmetre | Tipus | Descripció |
|---|---|---|
| `idx` | `int` | Posició de l'article dins dels vectors |

- Mostra ID, nom, categoria, preu i estoc.
- Mostra l'historial de vendes de l'article.
- Demana una acció:

| Entrada | Acció |
|---|---|
| `M` | Modificar dades (`modificarProducte`) |
| `R` | Reposar estoc (`reposarEstoc`) |
| `E` | Eliminar del catàleg (`eliminarProducte`) |
| INTRO | Tornar al catàleg |
| Altra | Avís "Acció no reconeguda" i torna al catàleg |


## Operacions sobre el catàleg (Tasca 6)

### `void modificarProducte(int idx)`
Modifica les dades de l'article en la posició `idx`. Prémer INTRO manté el valor actual.

- **Nom:** mínim 2 caràcters.
- **Categoria:** qualsevol text no buit.
- **Preu:** superior a 0.
- **Estoc:** igual o superior a 0.

Si un valor no és vàlid, es manté l'anterior. Un format numèric incorrecte en el preu cancel·la també la petició de l'estoc.

### `void reposarEstoc(int idx)`
Demana una quantitat i la suma a `producteEstoc[idx]`. La quantitat ha de ser un enter superior a 0.

### `void eliminarProducte(int idx)`
Elimina físicament l'article després de demanar confirmació. Avisa si té vendes registrades, desplaça els productes posteriors cap a l'esquerra en els cinc vectors i decrementa `producteCount`.

### `void donarAltaProducte(String nom)`
Registra un article nou amb el nom proposat (es pot canviar).

- No permet superar `maxProductes`.
- El nom ha de tindre almenys 2 caràcters.
- La categoria per defecte és `General`.
- El preu ha de ser superior a 0 i l'estoc no pot ser negatiu.
- L'ID és el màxim existent + 1.