# Guia de Contribució · TechShop

Aquesta guia explica com col·laborem en l'equip en el projecte **TechShop** (botiga en línia de terminal escrita en Java 25). Cal llegir-la abans de fer la primera contribució.

> Per al detall pas a pas del cicle d'una tasca, consulteu [`docs/development/workflow.md`](docs/development/workflow.md).

---

## 1. Regles d'or de l'equip

1. **Prohibit fer `push` directe a `master`.** Tot canvi arriba mitjançant una *Pull Request*.
2. **Tota tasca parteix d'una *Issue*** amb responsable, etiqueta (`enhancement`, `documentation`, `bug`...), *milestone* i criteris d'acceptació.
3. **Ningú aprova ni fusiona la seua pròpia *Pull Request*.** Sempre la revisa un altre membre de l'equip.
4. **El codi ha de compilar i executar-se** amb `java src/Main.java` abans d'obrir la PR.
5. **La documentació es gestiona igual que el codi:** té la seua Issue, branca, commits i PR.

---

## 2. Restriccions tècniques de `Main.java`

El codi viu en un únic fitxer, `src/Main.java`, i segueix aquestes restriccions didàctiques:

| Restricció | Detall |
|---|---|
| Fitxer únic | Classe declarada implícitament (Java 25), sense `class` |
| Dades | Vectors paral·lels de tipus primitius i `String` (no `ArrayList`, `HashMap`, *streams* ni lambdes) |
| Colors ANSI | Només dins dels mètodes d'interfície (`titol`, `nota`, `ok`, `error`, `avis`, `pregunta`, `opcio`, `dada`, `capcalera`, `mostrarTargetes`, `mostrarTaula`), i en `llistarProductes` i `imprimirTiquet` per a la barra i el tiquet |
| Mètodes | Tots `void`, excepte `cercarIndexClientPerId` i `cercarIndexProductePerId`, que retornen `int` |
| Lectura d'entrada | `pregunta(...)` i `opcio(...)` només imprimeixen; la lectura es fa amb `scanner.nextLine().trim()` |

---

## 3. Nomenclatura de branques

Format: `<tipus>/<num>-<descripcio>` (minúscules, sense accents i amb guions).

| Tipus | Quan s'usa | Exemple |
|---|---|---|
| `feature/` | Funcionalitat nova de codi | `feature/13-persistencia-fitxer` |
| `fix/` | Correcció d'un error | `fix/9-ajusta-vendes-especificacio` |
| `docs/` | Documentació | `docs/14-guia-contribucio-workflow` |
| `refactor/` | Reorganització sense canviar el comportament | `refactor/20-neteja-llistats` |

`<num>` és el número de la Issue associada.

---

## 4. Missatges de commit (*Conventional Commits*)

Format: `<tipus>(<àmbit>): <descripció en imperatiu>`

| Tipus | Ús |
|---|---|
| `feat` | Funcionalitat nova |
| `fix` | Correcció d'un error |
| `docs` | Canvis només de documentació |
| `refactor` | Canvi de codi sense efecte funcional |
| `style` | Format, espais, comentaris |
| `chore` | Tasques de manteniment (`.gitignore`, configuració...) |

Exemples:

```text
feat(products): implementa consulta, cerca i barra d'estoc del cataleg
fix(sales): ajusta el modul de vendes a l'especificacio
docs(contributing): afegeix guia de contribucio, workflow i plantilles
```

Cada commit ha de ser **atòmic**: un únic canvi coherent i una descripció que s'entenga sense obrir el codi.

---

## 5. Revisió d'una *Pull Request*

### Llista de comprovació per al revisor

- [ ] La PR està vinculada a la seua Issue (`Closes #N`).
- [ ] La branca parteix de l'última versió de `master` i no té conflictes.
- [ ] El codi compila i s'executa amb `java src/Main.java`.
- [ ] Es compleixen les restriccions tècniques de l'apartat 2.
- [ ] Els missatges de commit segueixen el format de l'apartat 4.
- [ ] La documentació afectada està actualitzada (taula següent).
- [ ] No s'han inclòs fitxers generats (`out/`, `*.class`) ni de l'IDE.
- [ ] El revisor deixa almenys un comentari i, si tot és correcte, fa **Approve**.

### Quina documentació cal actualitzar

| Si canvies... | Actualitza |
|---|---|
| Mètodes o vectors de `Main.java` | La referència corresponent a `docs/api/` |
| Un flux o una pantalla de l'aplicació | `docs/user-guide.md` i `docs/architecture/diagrams.md` |
| El format de dades o la persistència | `docs/architecture/data-model.md` i `docs/api/data.md` |
| Tecnologies o instal·lació | `docs/architecture/overview.md` i `docs/installation.md` |
| El procés de treball de l'equip | Aquest fitxer i `docs/development/workflow.md` |
