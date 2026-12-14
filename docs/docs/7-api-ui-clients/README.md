# Documentació de l'API interna

## 1. Introducció

Aquest directori conté la documentació tècnica de l'API interna del programa de gestió de la Botiga en Línia, desenvolupat en Java.

La documentació descriu els mètodes, les variables i les funcionalitats principals definides en el fitxer `projecte/Main.java`.

## 2. Convencions del codi

- Tots els mètodes retornen `void`, excepte `cercarIndexClientPerId(int id)` i `cercarIndexProductePerId(int id)`, que retornen un valor de tipus `int`.
- Els dos mètodes de cerca retornen `-1` quan no troben l'identificador.
- Els mètodes de la interfície són els únics que utilitzen codis de colors ANSI per donar format als missatges.
- Els mètodes `pregunta(String text)` i `opcio(String text)` únicament mostren missatges per pantalla.
- Les respostes de l'usuari es llegeixen mitjançant `scanner.nextLine().trim()`.
- Els noms dels mètodes segueixen la nomenclatura definida en el codi font.

## 3. Índex de mòduls i mètodes

| Mòdul | Mètodes principals | Documentació |
|---|---|---|
| Interfície | `titol()`, `nota()`, `ok()`, `error()`, `avis()`, `pregunta()`, `opcio()`, `dada()`, `capcalera()`, `mostrarTargetes()`, `mostrarTaula()` | [ui.md](ui.md) |
| Clients | `menuClients()`, `llistarClients()`, `gestionarClient()`, `modificarClient()`, `eliminarClient()`, `donarAltaClient()` | [customers.md](customers.md) |
| Productes | `menuProductes()` | Documentació pendent |
| Vendes | `menuVendes()`, `llistarVendes()` | Documentació pendent |
| Dades | `cercarIndexClientPerId()`, `cercarIndexProductePerId()`, `afegirClient()`, `afegirProducte()`, `afegirVenda()`, `inicialitzarDadesBase()` | [data.md](data.md) |

Els mòduls de productes i vendes es documentaran en les tasques corresponents a les etapes posteriors.

## 4. Bucle principal del programa

### `void main() throws Exception`

És el mètode principal que controla l'execució del programa.

Les seues funcions són:

1. Inicialitzar les dades de demostració mitjançant `inicialitzarDadesBase()`.
2. Carregar les dades del fitxer mitjançant `carregarDadesFitxer()`.
3. Mostrar la capçalera principal.
4. Entrar en un bucle que mostra el resum general i el menú principal.
5. Llegir l'opció seleccionada per l'usuari.
6. Executar l'acció corresponent:
    - Opció 1: gestionar clients.
    - Opció 2: accedir al mòdul de productes.
    - Opció 3: accedir al mòdul de vendes.
    - Opció 4: guardar les dades.
    - Opció 5: finalitzar el programa.

### `void mostrarCapcaleraPrincipal()`

Mostra la capçalera gràfica principal de la Botiga en Línia.

Inclou el logotip del programa, el nom de la plataforma i una descripció de les seues funcionalitats.

### `void mostrarResumGeneral()`

Calcula i mostra un resum general de l'estat del programa.

Mostra quatre targetes informatives:

- Nombre de clients registrats i capacitat màxima.
- Nombre de productes i unitats totals en estoc.
- Nombre de vendes registrades.
- Import total facturat.

Per calcular la facturació, suma els imports de totes les vendes registrades.

### `void mostrarMenuPrincipal()`

Mostra el menú principal amb cinc opcions.

Utilitza el mètode `mostrarTaula()` per presentar les opcions, els seus noms i una breu descripció de cada acció.

## 5. Organització de la documentació

- [Interfície gràfica](ui.md)
- [Gestió de clients](customers.md)
- [Gestió de dades i vectors](data.md)

Els mòduls de productes i vendes queden pendents de documentació en les etapes posteriors.