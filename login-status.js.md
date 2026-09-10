# login-status.js

Schützt Seiten, die nur für eingeloggte User zugänglich sein sollen (Summary, Board, Contacts, Add-Task, Greeting). Prüft beim Laden der Seite automatisch über Firebase Auth, ob ein User eingeloggt ist — falls nicht, wird sofort zur Login-Seite (`index.html`) umgeleitet.

## Zweck

Schützt Seiten, die nur für eingeloggte User zugänglich sein sollen. Stellt außerdem `window.currentUser`/`window.getCurrentUser()` bereit, damit andere Seiten uid, Name und Email des eingeloggten Users für die eigene GUI nutzen können.

## Einbindung

Zusätzlich zu [script.js](script.js) (als Modul, initialisiert Firebase) einbinden — mit `defer`, da die Funktion auf `window.auth`/`window.onAuthStateChanged` zugreift, die erst durch `script.js` gesetzt werden:

```html
<script type="module" src="../script.js"></script>
<script src="../js/login-status.js" defer></script>
```

## Wie es funktioniert

Ruft `onAuthStateChanged()` auf, das auf Änderungen des Firebase-Login-Status reagiert:

1. **Niemand eingeloggt** → sofortiger Redirect zu `../index.html`
2. **Gast eingeloggt** (Anonymous Auth) → `window.currentUser = { uid, name: "Guest", isGuest: true }` wird direkt gesetzt, ohne Datenbank-Abruf, da Gäste kein Profil in der Datenbank haben
3. **Registrierter User eingeloggt** → Profil (Name) wird per authentifiziertem Request aus `/users/{uid}.json` der Realtime Database nachgeladen, dann `window.currentUser = { uid, name, email }`

Kein Aufruf einer Funktion nötig — die Datei erledigt das selbstständig beim Laden.

## Den eingeloggten User in der eigenen GUI anzeigen

Das ist der Fall, den die meisten Seiten brauchen: Name im Header anzeigen, Avatar-Initialen setzen, `uid` für eigene Datenbank-Abfragen verwenden, usw.

Da der Login-Check asynchron ist, steht `window.currentUser` beim Laden einer Seite **nicht sofort** zur Verfügung (siehe [Stolperfallen](Stolperfallen)). Andere Scripts sollten deshalb nicht direkt auf `window.currentUser` zugreifen, sondern die fertige Hilfsfunktion `window.getCurrentUser()` benutzen — die wartet automatisch, bis der Status feststeht:

```js
async function initMeineSeite() {
  const user = await window.getCurrentUser();
  document.getElementById("userName").innerText = user.name;
}
```

`user` ist dabei `{ uid, name, email }` (registrierter User) oder `{ uid, name: "Guest", isGuest: true }` (Gast) — mit `user.isGuest` unterscheiden, falls nötig, siehe `greeting-page.js` als Beispiel:

```js
function greetingUser(user) {
  if (user.isGuest) {
    // Gast-Fall
  } else {
    // registrierter User, user.name verfügbar
  }
}
```

## Eigene `fetch()`-Aufrufe gegen die Datenbank

Braucht die eigene Seite selbst Daten aus der Realtime Database (nicht nur den User), gilt dieselbe Regel: erst `window.getCurrentUser()` abwarten, dann den Auth-Token holen:

```js
await window.getCurrentUser();
const idToken = await window.auth.currentUser.getIdToken();
const response = await fetch(`${BASE_URL}/contacts.json?auth=${idToken}`);
```

Details und Hintergrund dazu in [Stolperfallen](Stolperfallen).

## Pfad-Hinweis

`../index.html` funktioniert für alle Seiten in `html/`, weil `index.html` eine Ebene höher im Projekt-Root liegt. Nicht auf einen absoluten Pfad (`/index.html`) umstellen — würde auf GitHub Pages brechen, weil die Live-Demo unter einem Unterpfad läuft (`romanbuchdev.github.io/Join/`), nicht auf der Domain-Wurzel.

## Voraussetzung

[script.js](script.js) muss vorher als `type="module"` eingebunden sein (initialisiert Firebase, setzt `window.auth`, `window.onAuthStateChanged`, `window.firebaseUrl`).

## Wo diese Datei **nicht** hingehört

`index.html` (Login) und `signup.html` (Registrierung) bekommen **keinen** Guard — der würde genau die Besucher wegschicken, die diese Seiten erreichen sollen (nicht eingeloggte User). Nur auf Seiten einbinden, die wirklich einen bestehenden Login voraussetzen (Board, Kontakte, Summary, Greeting).

## Weiter geht's mit

- [Neue Seite einrichten](Neue-Seite-einrichten) — komplette Einbindungs-Checkliste
- [Datenmodell](Datenmodell) — woher `profile.name` in `/users/{uid}` kommt
- [Stolperfallen](Stolperfallen) — die Race-Condition und wie `getCurrentUser()` sie löst

---
⬆ Zurück nach oben · [Home](Home)
