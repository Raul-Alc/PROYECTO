# API interna · Gestió de dades i vectors

## 1. Introducció

Aquest document descriu els mètodes auxiliars encarregats de buscar i afegir informació als vectors del programa.

També explica el procés d'inicialització de les dades de demostració.

## 2. Cerca per identificador

### 2.1. `int cercarIndexClientPerId(int id)`

Busca un client mitjançant el seu identificador.

Rep el paràmetre `id`, que representa l'identificador del client que es vol trobar.

El mètode recorre el vector `clientIds` des de la primera posició fins al nombre de clients registrats (`clientCount`).

Si troba l'identificador, retorna la posició del client dins del vector.

Si no troba cap coincidència, retorna `-1`.

### 2.2. `int cercarIndexProductePerId(int id)`

Busca un producte mitjançant el seu identificador.

Rep el paràmetre `id`, que representa l'identificador del producte que es vol trobar.

El mètode recorre el vector `producteIds` fins al nombre de productes registrats (`producteCount`).

Si troba l'identificador, retorna la posició del producte.

Si no existeix, retorna `-1`.

## 3. Alta de dades mitjançant vectors

Els mètodes següents permeten afegir nous registres als vectors del programa.

Cada mètode guarda les dades en la posició indicada pel comptador corresponent i després incrementa aquest comptador.

### 3.1. `void afegirClient(int id, String nom, String email, String telefon, boolean actiu)`

Afegeix un client nou als vectors de clients.

Paràmetres:

- `id`: identificador del client.
- `nom`: nom complet.
- `email`: correu electrònic.
- `telefon`: telèfon de contacte.
- `actiu`: indica si el client està actiu.

Les dades s'emmagatzemen en els vectors:

- `clientIds`
- `clientNoms`
- `clientEmails`
- `clientTelefons`
- `clientActius`

Finalment, incrementa `clientCount`.

### 3.2. `void afegirProducte(int id, String nom, String categoria, double preu, int estoc)`

Afegeix un producte nou als vectors de productes.

Paràmetres:

- `id`: identificador del producte.
- `nom`: nom del producte.
- `categoria`: categoria a la qual pertany.
- `preu`: preu del producte.
- `estoc`: quantitat d'unitats disponibles.

Les dades s'emmagatzemen en els vectors:

- `producteIds`
- `producteNoms`
- `producteCategories`
- `productePreus`
- `producteEstoc`

Finalment, incrementa `producteCount`.

### 3.3. `void afegirVenda(int id, int clientId, int producteId, int quantitat, double total, String data)`

Afegeix una venda nova als vectors de vendes.

Paràmetres:

- `id`: identificador de la venda.
- `clientId`: identificador del client relacionat amb la venda.
- `producteId`: identificador del producte venut.
- `quantitat`: nombre d'unitats venudes.
- `total`: import total de la venda.
- `data`: data en què s'ha realitzat la venda.

Les dades s'emmagatzemen en els vectors:

- `vendaIds`
- `vendaClientIds`
- `vendaProducteIds`
- `vendaQuantitats`
- `vendaTotals`
- `vendaDates`

Finalment, incrementa `vendaCount`.

## 4. Inicialització de dades de demostració

### `void inicialitzarDadesBase()`

Aquest mètode inicialitza el programa amb dades de demostració.

S'executa quan comença el programa i utilitza els mètodes `afegirClient()`, `afegirProducte()` i `afegirVenda()` per registrar les dades inicials.

Les dades inicials són:

**Clients**

| ID | Nom | Correu electrònic |
|---|---|---|
| 101 | Anna Garcia | anna@correu.cat |
| 102 | Bernat Lopez | bernat@correu.cat |
| 103 | Carla Vidal | carla@correu.cat |
| 104 | David Mas | david@correu.cat |

**Productes**

| ID | Nom | Categoria | Preu |
|---|---|---|---:|
| 1 | Portatil 15 polzades | Ordinadors | 749,99 € |
| 2 | Ratoli sense fils | Accessoris | 19,95 € |
| 3 | Teclat mecanic | Accessoris | 49,50 € |
| 4 | Monitor 24 4K | Monitors | 189,00 € |
| 5 | Auriculars Bluetooth | Audio | 39,90 € |

**Vendes**

| ID | Client | Producte | Quantitat | Total | Data |
|---|---:|---:|---:|---:|---|
| 1001 | 101 | 1 | 1 | 749,99 € | 2026-10-15 |
| 1002 | 103 | 3 | 1 | 49,50 € | 2026-10-20 |

Aquestes dades permeten provar el funcionament del programa sense haver d'introduir manualment tots els registres.

## 5. Nota sobre la persistència de dades

La documentació dels mètodes `guardarDadesFitxer()` i `carregarDadesFitxer()` s'ampliarà durant l'Etapa 4 del projecte.

En aquesta etapa, la gestió de la persistència de dades en fitxers encara no forma part de la documentació desenvolupada.

## 6. Resum dels mètodes

| Mètode | Funció |
|---|---|
| `cercarIndexClientPerId(int id)` | Busca un client pel seu identificador. |
| `cercarIndexProductePerId(int id)` | Busca un producte pel seu identificador. |
| `afegirClient(int id, String nom, String email, String telefon, boolean actiu)` | Afegeix un client als vectors. |
| `afegirProducte(int id, String nom, String categoria, double preu, int estoc)` | Afegeix un producte als vectors. |
| `afegirVenda(int id, int clientId, int producteId, int quantitat, double total, String data)` | Afegeix una venda als vectors. |
| `inicialitzarDadesBase()` | Carrega les dades inicials de demostració. |