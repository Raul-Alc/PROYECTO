# API interna · Mòdul de clients

## 1. Introducció

Aquest document descriu el mòdul de gestió de clients del programa de la Botiga en Línia.

Aquest mòdul permet consultar, buscar, modificar, donar de baixa i registrar clients nous.

Les dades dels clients s'emmagatzemen mitjançant vectors paral·lels.

## 2. Vectors de clients

El programa utilitza els vectors següents per guardar la informació dels clients:

| Variable | Tipus | Funció |
|---|---|---|
| `clientIds` | `int[]` | Guarda els identificadors dels clients. |
| `clientNoms` | `String[]` | Guarda els noms dels clients. |
| `clientEmails` | `String[]` | Guarda els correus electrònics. |
| `clientTelefons` | `String[]` | Guarda els telèfons de contacte. |
| `clientActius` | `boolean[]` | Indica si cada client està actiu o donat de baixa. |
| `clientCount` | `int` | Indica el nombre de clients registrats. |
| `maxClients` | `int` | Estableix la capacitat màxima de clients. |

La capacitat màxima inicial és de 50 clients.

Tots els vectors utilitzen la mateixa posició per representar les dades d'un mateix client.

Per exemple, la posició `0` dels diferents vectors correspon al primer client registrat.

## 3. Mètodes del mòdul de clients

### 3.1. `void menuClients()`

És el mètode principal del mòdul de clients.

Les seues funcions són:

1. Mostrar la capçalera del mòdul.
2. Mostrar el llistat de clients.
3. Indicar el nombre de clients registrats.
4. Demanar una cerca per ID, nom, correu electrònic o telèfon.
5. Permetre tornar al menú principal prement INTRO.

La cerca exacta accepta:

- L'identificador numèric del client.
- L'identificador precedit de `#`.
- El nom complet.
- El correu electrònic.
- El telèfon.

Les comparacions del nom i del correu electrònic no distingeixen entre majúscules i minúscules.

Si troba una coincidència exacta, crida a `gestionarClient(int idx)`.

Si no troba cap coincidència exacta:

- Mostra les coincidències parcials mitjançant `llistarClients(entrada)`.
- Mostra un avís.
- Pregunta si l'usuari vol donar d'alta un client nou.

Si la resposta comença per S, executa `donarAltaClient(entrada)`.

### 3.2. `void llistarClients(String filtre)`

Mostra una taula amb els clients que coincideixen amb el filtre indicat.

El paràmetre `filtre` permet buscar coincidències parcials en el text format per l'identificador, el nom, el correu electrònic i el telèfon.

Si el filtre és una cadena buida, mostra tots els clients registrats.

La taula conté les columnes següents:

- ID.
- Nom del client.
- Correu electrònic.
- Telèfon.
- Estat.

L'estat es mostra mitjançant les insígnies `BADGE_ACTIU` i `BADGE_BAIXA`.

### 3.3. `void gestionarClient(int idx)`

Mostra la fitxa completa del client seleccionat.

El paràmetre `idx` indica la posició del client dins dels vectors.

Mostra:

- Identificador.
- Nom.
- Correu electrònic.
- Telèfon.
- Estat.

També crida a `llistarVendes()` per mostrar l'historial de compres del client.

Finalment, ofereix tres opcions:

- `M`: modificar les dades del client.
- `E`: donar de baixa el client.
- INTRO: tornar a la llista de clients.

Segons l'opció seleccionada, executa `modificarClient(idx)` o `eliminarClient(idx)`.

### 3.4. `void modificarClient(int idx)`

Permet modificar les dades d'un client existent.

El paràmetre `idx` indica la posició del client dins dels vectors.

El mètode demana tres dades:

1. Nou nom.
2. Nou correu electrònic.
3. Nou telèfon.

Validacions:

- El nom ha de tindre almenys 3 caràcters.
- El correu electrònic ha de contindre els caràcters `@` i `.`.
- El telèfon es modifica si s'introdueix un valor diferent de buit.

Si l'usuari prem INTRO sense escriure res, es conserva el valor anterior.

Si les dades no compleixen les validacions, mostra un missatge d'error i manté el valor anterior.

Quan finalitza, mostra un missatge de confirmació.

### 3.5. `void eliminarClient(int idx)`

Permet donar de baixa un client.

Abans de realitzar l'operació, demana confirmació a l'usuari.

Si la resposta comença per S, modifica el valor corresponent del vector:

```java
clientActius[idx] = false;
```

Aquesta operació és una baixa lògica.

Això significa que el client no s'elimina físicament dels vectors, sinó que es marca com a inactiu.

Si l'usuari no confirma l'operació, no es realitza cap canvi.

### 3.6. `void donarAltaClient(String nom)`

Permet registrar un client nou.

Rep el nom inicial del client com a paràmetre.

El procés és el següent:

1. Comprova que no s'haja superat la capacitat màxima de clients.
2. Demana el nom complet del client.
3. Comprova que el nom tinga almenys 3 caràcters.
4. Demana el correu electrònic.
5. Comprova que el correu continga `@` i `.`.
6. Demana el telèfon de contacte.
7. Registra el client mitjançant `afegirClient()`.

L'identificador es genera automàticament amb aquesta expressió:

```java
101 + this.clientCount
```

El nou client es registra amb l'estat actiu (`true`).

Quan l'operació finalitza correctament, mostra un missatge amb l'identificador assignat.

## 4. Resum del mòdul

| Mètode | Funció principal |
|---|---|
| `menuClients()` | Gestiona el menú i les cerques de clients. |
| `llistarClients(String filtre)` | Mostra els clients segons un filtre. |
| `gestionarClient(int idx)` | Mostra la fitxa i les opcions d'un client. |
| `modificarClient(int idx)` | Modifica les dades d'un client. |
| `eliminarClient(int idx)` | Realitza la baixa lògica. |
| `donarAltaClient(String nom)` | Registra un client nou. |

Tots els mètodes d'aquest mòdul retornen `void`.