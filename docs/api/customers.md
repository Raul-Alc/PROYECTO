# Gestió de clients

Els clients es guarden en vectors paral·lels. L'identificador d'un client i la seua posició en els vectors són dades diferents. En els mètodes que reben `idx`, cal passar una posició entre `0` i `clientCount - 1`.

| Signatura | Comportament |
| --- | --- |
| `void menuClients()` | Mostra el directori i demana un ID, nom, correu o telèfon. Una entrada buida torna al menú principal. Si troba una coincidència exacta, obri la fitxa. En cas contrari, mostra les coincidències parcials i ofereix donar d'alta un client. |
| `void llistarClients(String filtre)` | Mostra els clients que contenen el filtre en l'ID, el nom, el correu o el telèfon, ignorant les majúscules i minúscules. Un filtre buit mostra tots els clients, inclosos els donats de baixa. |
| `void gestionarClient(int idx)` | Mostra la fitxa del client i invoca `llistarVendes` per al seu ID. En aquesta etapa, l'historial mostra un missatge informatiu. Permet modificar les dades amb `M`, donar de baixa amb `E` o tornar amb Intro. |
| `void modificarClient(int idx)` | Demana el nom, el correu i el telèfon. Una entrada buida conserva el valor actual. El nom nou ha de tindre almenys tres caràcters i el correu ha de contindre `@` i un punt. Un valor de nom o correu invàlid genera un error i conserva el valor anterior. |
| `void eliminarClient(int idx)` | Demana confirmació. Si la resposta comença per `S` o `s`, posa `clientActius[idx]` a `false`. La baixa és lògica i `clientCount` conserva el seu valor. |
| `void donarAltaClient(String nom)` | Utilitza `nom` com a proposta inicial i permet canviar-lo. Comprova la capacitat, la llargària mínima del nom i que el correu continga `@` i un punt. Demana el telèfon i afig el client actiu amb l'identificador `101 + clientCount`. |

La cerca exacta compara el nom i el correu sense distingir entre majúscules i minúscules. Per a l'ID, accepta tant `101` com `#101`.

[Consultar els vectors i els mètodes auxiliars](data.md) · [Tornar a l'índex](README.md)