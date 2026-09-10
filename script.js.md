# script.js

`script.js` initialisiert Firebase (Auth + Realtime Database) einmal zentral und macht die benötigten Funktionen/Objekte für alle anderen (klassischen) Scripts verfügbar.

## Zweck

Einmal einbinden, dann stehen `window.auth` und die gebrauchten Firebase-SDK-Funktionen für die ganze Seite bereit — kein eigenes `import` in den anderen Dateien nötig.

## Wichtig: Diese Datei ist ein ES-Modul

Anders als die meisten anderen `.js`-Dateien im Projekt ist `script.js` ein **ES-Modul** (`import`-Syntax). Deshalb braucht das Script-Tag `type="module"`:

```html
<script type="module" src="./script.js"></script>
```

(Pfad anpassen je nach Ordnertiefe der Seite, z. B. `../script.js` innerhalb von `/html/`.)

**Warum ein Modul?** Firebase liefert sein SDK nur im Modul-Format aus — `import { ... } from "..."` funktioniert nur in Modulen, nicht in klassischen Scripts. Der Rest des Projekts bleibt bewusst bei klassischen `<script>`-Dateien (kein Umbau aller Dateien nötig) — `script.js` ist die Brücke zwischen den zwei Welten.

## Was `script.js` bereitstellt

Nach dem Laden stehen diese Werte global für **alle** anderen Scripts der Seite bereit (klassisch nutzbar, kein `import` nötig):

| Name | Was es ist |
|---|---|
| `window.auth` | Die initialisierte Firebase-Auth-Instanz |
| `window.createUserWithEmailAndPassword` | SDK-Funktion für Registrierung — siehe [auth-service.js](auth-service.js) |
| `window.signInWithEmailAndPassword` | SDK-Funktion für Login — siehe [auth-service.js](auth-service.js) |
| `window.signInAnonymously` | SDK-Funktion für Gast-Login — siehe [auth-service.js](auth-service.js) |
| `window.onAuthStateChanged` | SDK-Funktion für den Login-Status — siehe [login-status.js](login-status.js) |
| `window.firebaseUrl` | Basis-URL der Realtime Database, für eigene `fetch()`-Aufrufe — siehe [Datenmodell](Datenmodell) |

## Einbindung auf einer neuen Seite

Kurzfassung hier, komplette Checkliste unter [Neue Seite einrichten](Neue-Seite-einrichten):

```html
<script type="module" src="../script.js"></script>
<script src="../js/auth-service.js" defer></script>
```

**Wichtig:** Alle Scripts, die `window.auth` & Co. benutzen, müssen zwingend `defer` haben — sonst laufen sie noch vor dem Modul. Details dazu in [Stolperfallen](Stolperfallen).

## SDK-Import über die offizielle CDN

`script.js` importiert das Firebase-SDK von Googles CDN (`gstatic.com`), Version fest angegeben:

```js
import { initializeApp } from "https://www.gstatic.com/firebasejs/12.18.0/firebase-app.js";
```

## Neue SDK-Funktion ergänzen

Falls später eine weitere Firebase-Funktion gebraucht wird (z. B. `signOut` fürs Logout), nach demselben Muster in `script.js` ergänzen:

```js
import { signOut } from "https://www.gstatic.com/firebasejs/12.18.0/firebase-auth.js";
// ...
window.signOut = signOut;
```

## Weiter geht's mit

- [Neue Seite einrichten](Neue-Seite-einrichten) — Schritt-für-Schritt-Checkliste
- [Stolperfallen](Stolperfallen) — bekannte Fehlerquellen rund um diese Datei

---
⬆ Zurück nach oben · [Home](Home)
