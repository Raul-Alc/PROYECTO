# Flux de Treball d'una Tasca

Guia operativa del cicle de vida d'una tasca, des que es crea la Issue fins que es fusiona. Les regles generals estan a [`CONTRIBUTING.md`](../../CONTRIBUTING.md).

## Tauler Kanban

Cada Issue és una targeta que avança per les columnes del tauler de GitHub Projects:

```mermaid
flowchart LR
    B["Backlog"] --> T["Todo"]
    T --> P["In Progress"]
    P --> R["Review"]
    R --> D["Done"]
    R -. "canvis sol·licitats" .-> P
```

| Columna | Significat |
|---|---|
| **Backlog** | Tasca identificada, encara sense planificar |
| **Todo** | Issue creada, amb responsable i criteris d'acceptació |
| **In Progress** | S'està treballant en la branca |
| **Review** | Pull Request oberta, a l'espera de revisió d'un company |
| **Done** | PR aprovada i fusionada; Issue tancada |

---

## Els 7 passos

### 1. Assignar la Issue
Obri la Issue, assigna-te-la i mou la targeta de **Todo** a **In Progress**.

### 2. Crear la branca
Parteix sempre de l'última versió de `master`:

```bash
git switch master
git pull origin master
git switch -c docs/14-guia-contribucio-workflow
```

El nom segueix el format `<tipus>/<num>-<descripcio>` (vegeu `CONTRIBUTING.md`).

### 3. Treballar i fer commits atòmics
Fes commits xicotets i descriptius amb el format *Conventional Commits*:

```bash
git add <fitxers>
git commit -m "docs(contributing): afegeix guia de contribucio"
```

Evita `git add .` si no has revisat què inclou. No pugis `out/` ni fitxers de l'IDE.

### 4. Verificar
Abans d'obrir la PR, comprova que el projecte compila i s'executa:

```bash
java src/Main.java
```

Si has tocat documentació, revisa que els enllaços relatius funcionen i que els diagrames Mermaid es renderitzen.

### 5. Pujar la branca i obrir la Pull Request

```bash
git push -u origin docs/14-guia-contribucio-workflow
```

A GitHub obri la PR cap a `master`, escriu `Closes #N` a la descripció (amb el número de la Issue) i mou la targeta a **Review**.

### 6. Revisió i aprovació
Un altre membre de l'equip revisa la PR amb la llista de comprovació de `CONTRIBUTING.md`, deixa comentaris i, si tot és correcte, fa **Approve**. Si demana canvis, torna al pas 3: la PR s'actualitza sola amb cada `push`.

### 7. Fusió
Quan la PR està aprovada, algú que **no siga l'autor** la fusiona (*Merge*). La targeta passa a **Done** i la Issue es tanca. Pots esborrar la branca des de GitHub.

---

## Resoldre un conflicte de fusió

Un conflicte apareix quan dues persones han editat les mateixes línies d'un fitxer i `master` ha avançat mentre treballaves.

### Pas a pas

1. Situa't a la teua branca i porta els últims canvis de `master`:

   ```bash
   git switch docs/14-guia-contribucio-workflow
   git pull origin master
   ```

2. Git indicarà els fitxers en conflicte. Obri'ls i busca les marques:

   ```text
   <<<<<<< HEAD
   (la teua versió)
   =======
   (la versió de master)
   >>>>>>> origin/master
   ```

3. Decideix, **parlant amb la persona que va fer l'altre canvi**, què conservar: una versió, l'altra o una combinació. No esborris treball d'altres sense acord.
4. Elimina les marques `<<<<<<<`, `=======` i `>>>>>>>`. Comprova que no en queda cap:

   ```bash
   git grep -n "<<<<<<<\|>>>>>>>"
   ```

5. Verifica que el projecte compila (`java src/Main.java`).
6. Registra la resolució i puja-la a la PR:

   ```bash
   git add <fitxers-resolts>
   git commit -m "merge: resol conflicte d'integracio amb master"
   git push
   ```

> IntelliJ IDEA ofereix un editor de tres panells (la teua versió, la de `master` i el resultat) des de l'avís **Resolve conflicts**.
