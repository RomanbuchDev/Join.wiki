# auth-service.js

Setzt voraus, dass [script.js](script.js) auf der Seite eingebunden ist. Diese Seite dokumentiert die Funktionen aus `js/auth-service.js` — die zentrale Anlaufstelle für Login, Gast-Login und Registrierung.

## `loginWithEmail(email, password)`

Prüft Email + Passwort gegen Firebase Auth, lädt danach das Profil aus der Datenbank.

```js
const user = await loginWithEmail("test@join.de", "geheim123");
// user = { uid, name, email }
```

- **Wirft** bei falschen Zugangsdaten einen Firebase-Fehler (z. B. `auth/invalid-credential`) — mit `try/catch` abfangen.
- **Braucht** ein bestehendes Profil unter `/users/{uid}` (siehe [Datenmodell](Datenmodell)), sonst schlägt das Nachladen des Namens fehl.

## `loginAsGuest()`

Meldet einen anonymen Gast-User über Firebase Anonymous Authentication an — kein Profil in der Datenbank nötig.

```js
const user = await loginAsGuest();
// user = { name: "Guest", uid, isGuest: true }
```

## `registerWithEmail(name, email, password)`

Legt einen neuen Firebase-Auth-Account an und speichert das Profil (**ohne Passwort**) in der Datenbank unter `/users/{uid}`.

```js
const user = await registerWithEmail("Max Mustermann", "max@join.de", "geheim123");
// user = { uid, name, email }
```

- **Wirft** `auth/email-already-in-use`, wenn die Email schon vergeben ist — Firebase prüft das automatisch, kein eigener Duplikat-Check nötig.

## Gemeinsamkeiten

Alle drei Funktionen sind `async` (geben ein Promise zurück) und greifen intern auf die von [script.js](script.js) bereitgestellten `window.*`-Funktionen zu (`window.signInWithEmailAndPassword` usw.) — deshalb muss `script.js` auf der Seite eingebunden sein, bevor `auth-service.js` läuft. Sie kümmern sich intern auch selbst um den Auth-Token für Datenbank-Zugriffe (`?auth=idToken`, siehe [Datenmodell](Datenmodell)) — beim Aufrufen muss man sich darum nicht kümmern.

## Warum kein `window.currentUser` hier gesetzt wird

`auth-service.js` gibt nur das User-Objekt zurück, speichert aber nichts global. Das automatische Erkennen "wer ist gerade eingeloggt" auf **jeder** Seite läuft separat über den Auth-Guard — siehe [login-status.js](login-status.js).

## Weiter geht's mit

- [login-status.js](login-status.js) — wie der Login-Status seitenübergreifend erkannt wird
- [Datenmodell](Datenmodell) — wie `/users/{uid}` aufgebaut ist

---
⬆ Zurück nach oben · [Home](Home)
