# Vectors i dades de demostració

Cada entitat ocupa la mateixa posició en tots els vectors del seu grup. Els comptadors indiquen quantes posicions s'han ocupat i comencen en `0`. La capacitat inicial és de 50 registres per grup.

| Grup | Capacitat i comptador | Vectors |
| --- | --- | --- |
| Clients | `maxClients`, `clientCount` | `int[] clientIds`, `String[] clientNoms`, `String[] clientEmails`, `String[] clientTelefons`, `boolean[] clientActius` |
| Productes i estoc | `maxProductes`, `producteCount` | `int[] producteIds`, `String[] producteNoms`, `String[] producteCategories`, `double[] productePreus`, `int[] producteEstoc` |
| Vendes | `maxVendes`, `vendaCount` | `int[] vendaIds`, `int[] vendaClientIds`, `int[] vendaProducteIds`, `int[] vendaQuantitats`, `double[] vendaTotals`, `String[] vendaDates` |

`vendaClientIds` i `vendaProducteIds` guarden els identificadors del client i del producte associats a cada venda.

## Cerca per identificador

| Signatura | Retorn |
| --- | --- |
| `int cercarIndexClientPerId(int id)` | Índex del primer client amb l'ID indicat, o `-1` si no existeix. També pot trobar clients donats de baixa. |
| `int cercarIndexProductePerId(int id)` | Índex del primer producte amb l'ID indicat, o `-1` si no existeix. |

## Alta en els vectors

| Signatura | Efecte |
| --- | --- |
| `void afegirClient(int id, String nom, String email, String telefon, boolean actiu)` | Escriu el client en la posició `clientCount` i incrementa el comptador. |
| `void afegirProducte(int id, String nom, String categoria, double preu, int estoc)` | Escriu el producte en la posició `producteCount` i incrementa el comptador. |
| `void afegirVenda(int id, int clientId, int producteId, int quantitat, double total, String data)` | Escriu la venda en la posició `vendaCount` i incrementa el comptador. |

El codi que invoca aquests mètodes ha d'assegurar-se que queda espai en els vectors.

## Dades de demostració

`void inicialitzarDadesBase()` afig quatre clients actius (IDs `101` a `104`), cinc productes (IDs `1` a `5`) i dues vendes (IDs `1001` i `1002`). `main()` l'invoca a l'inici de l'execució.

La documentació de `guardarDadesFitxer` i `carregarDadesFitxer` s'ampliarà en l'etapa 4.

[Tornar a l'índex](README.md)