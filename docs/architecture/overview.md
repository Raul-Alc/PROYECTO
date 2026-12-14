# Visió general de l'arquitectura

## 1. Visió general de l'arquitectura

Tota l'aplicació resideix en un únic fitxer: `projecte/Main.java`.

S'utilitza el model de classes declarades implícitament (*Implicitly Declared Classes and Instance Main Methods*) introduït amb Java 25 mitjançant la JEP 512. Això permet escriure el programa sense declarar explícitament una classe `Main`.

L'aplicació segueix una arquitectura procedural, organitzada en mètodes i blocs funcionals per facilitar la lectura i el manteniment del codi.

## 2. Estructura interna de Main.java

El fitxer està dividit en nou blocs:

| Núm. | Bloc | Contingut |
|---|---|---|
| 1 | Capçalera i importacions | `Files`, `Path`, `Scanner`, `Random` i `static java.lang.IO.*`. |
| 2 | Paleta de colors ANSI | Constants de colors (`RST`, `BLD`, `DIM`, `BCK`, `RED`, `GRN`, `YLW`, `BLU`, `PUR`, `CYN`, `WHT`, `BRED`, `BGRN`, `BYLW`) i badges d'estat. |
| 3 | Estructures de dades | Vectors paral·lels per a clients, productes i vendes, amb capacitat de 50 registres cadascun. |
| 4 | Mètode principal | `main`, `mostrarCapcaleraPrincipal`, `mostrarResumGeneral` i `mostrarMenuPrincipal`. |
| 5 | Mètodes d'interfície | `titol`, `nota`, `ok`, `error`, `avis`, `pregunta`, `opcio`, `dada`, `capcalera`, `mostrarTargetes` i `mostrarTaula`. |
| 6 | Mòdul de clients | `menuClients`, `llistarClients`, `gestionarClient`, `modificarClient`, `eliminarClient` i `donarAltaClient`. |
| 7 | Mòdul de productes i estoc | `menuProductes`, `llistarProductes`, `gestionarProducte`, `modificarProducte`, `reposarEstoc`, `eliminarProducte` i `donarAltaProducte`. |
| 8 | Mòdul de vendes | `menuVendes`, `mostrarEstadistiquesVendes`, `llistarVendes`, `cercarVendes`, `registrarVenda` i `imprimirTiquet`. |
| 9 | Cerca, altes i persistència | Mètodes `cercarIndex...`, `afegir...`, `guardarDadesFitxer`, `carregarDadesFitxer` i `inicialitzarDadesBase`. |

### Diagrama general

```mermaid
flowchart TD
    A["Main.java"] --> B["Menú principal"]
    B --> C["Clients"]
    B --> D["Productes i estoc"]
    B --> E["Vendes"]
    C --> F["Vectors en memòria"]
    D --> F
    E --> F
    F --> G["Persistència en fitxers"]
    F --> H["Dades demo"]
  ```  
## 3. Decisions de disseny clau
### 3.1. Aïllament dels colors ANSI
Els codis ANSI (\u001B[...]) s'utilitzen principalment als mètodes d'interfície.

Les excepcions són imprimirTiquet i llistarProductes, que també poden utilitzar colors per a la presentació.

Això evita que els codis de color interfereixin en la resta del codi i provoquin desquadraments.

### 3.2. Amplada visible de les taules
El mètode mostrarTaula elimina els codis ANSI abans de calcular la longitud visible del text:


java
.replaceAll("\u001B\\[[;\\d]*m", "").length()
Així, els codis de color no es compten com a caràcters visibles i les columnes mantenen una alineació correcta.

### 3.3. Lectura d'entrada
Els mètodes pregunta(text) i opcio(text) només mostren missatges al terminal.

La lectura es fa directament en cada mètode mitjançant:


java
scanner.nextLine().trim()
Això separa la presentació dels missatges de la lectura de dades.

## 4. Tecnologies utilitzades

Tecnologia	Utilització
Java 25 LTS	Llenguatge principal i classes implícites (JEP 512).
java.lang.IO	Entrada i sortida simplificada.
java.util.Scanner	Lectura de dades de l'usuari.
java.nio.file.Files i Path	Gestió de fitxers i persistència.
java.lang.Math	Operacions matemàtiques.
java.util.Random	Generació de dades aleatòries.
ANSI + Unicode	Colors, símbols i disseny de la interfície.
Git + GitHub	Control de versions i allotjament del projecte.
Markdown + Mermaid	Documentació i diagrames.
## 5. Restriccions didàctiques
El projecte segueix unes restriccions per treballar els fonaments de la programació amb Java.

Elements permesos i prohibits


| Element | Estat |
|---|---|
|Variables i tipus primitius|	✅ Permès|
|Cadenes String|	✅ Permès|
|Vectors|	✅ Permès|
|Mètodes	|✅ Permès|
|Condicionals if / else|	✅ Permès|
|switch	|✅ Permès|
|Bucles for i while	|✅ Permès|
|Scanner, Files i Path	|✅ Permès|
|Math i Random	|✅ Permès|
|Classes declarades implícitament de Java 25	|✅ Permès|
|Crear classes pròpies amb class	|❌ Prohibit|
|ArrayList	|❌ Prohibit|
|HashMap	|❌ Prohibit|
|Streams	|❌ Prohibit|
|Lambdes	|❌ Prohibit|


Conseqüències d'aquestes restriccions
Les dades s'emmagatzemen en vectors paral·lels de capacitat fixa 50.
Les cerques es fan mitjançant bucles i mètodes propis.
Les operacions s'organitzen en mètodes, sense crear classes pròpies.
No s'utilitzen col·leccions dinàmiques, streams ni lambdes.
## 6. Estat actual de la implementació
L'aplicació es desenvolupa per etapes:


Funcionalitat	Estat
Estructura principal i menú	Implementat
Interfície amb colors i taules	Implementat
Gestió de clients	Parcialment implementat
Gestió de productes i estoc	Pendent
Gestió de vendes i facturació	Pendent
Persistència en fitxers	Pendent
Dades de demostració	Implementat
La persistència, els productes i les vendes es completaran en les etapes posteriors del projecte.

## 7. Resum
L'arquitectura es basa en un únic fitxer Java 25, organitzat en nou blocs funcionals. Utilitza vectors paral·lels, mètodes per separar responsabilitats i una interfície de terminal amb colors ANSI i Unicode.

El disseny respecta les restriccions didàctiques i permet desenvolupar l'aplicació progressivament sense utilitzar classes pròpies ni estructures de dades avançades.