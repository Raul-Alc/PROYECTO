# Instal·lació i execució

## 1. Requisits del sistema

Per executar correctament l'aplicació, és necessari disposar dels requisits següents:

- **Java JDK 25 o superior:** imprescindible perquè les classes declarades implícitament i `java.lang.IO` són estàndard i no necessiten l'opció `--enable-preview`.
- **Terminal compatible amb UTF-8:** necessària per mostrar correctament els caràcters especials, símbols i emojis.
- **Suport ANSI:** necessari per visualitzar els colors de la interfície.
- **Amplària mínima de 95 columnes:** recomanada per mostrar correctament les taules i els menús.

## 2. Comprovació i instal·lació de Java 25

### 2.1. Comprovar la versió de Java

Obri una terminal i executa:

```bash
java --version
```

Instruccions amb SDKMAN! (Linux/macOS):

```bash
sdk install <candidat> [versió]
```
Instruccions amb winget (Windows):
```bash
winget install EclipseAdoptium.Temurin.25.JDK
```
Instruccions amb Homebrew  (macOS):
```bash
brew install --cask temurin@25
```

## 3. Descàrrega i execució (sempre des de l'arrel intermodular/):

```bash
git clone <URL_DEL_REPOSITORI>
cd intermodular
java projecte/Main.java
```