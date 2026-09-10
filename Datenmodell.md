# Datenmodell

Referenzseite: wie die Daten in der Realtime Database strukturiert sind und wer laut Security Rules was lesen/schreiben darf.

## Struktur

```
/users/{uid}          → { name, email }               (kein Passwort — das verwaltet Firebase Auth separat)
/tasks/{taskId}        → { title, description, status, priority, assignedTo, subtasks, ... }
/contacts/{contactId}  → { name, email, phone, color }
```

- **`/users/{uid}`** ist **individuell** pro Account — jeder registrierte User hat sein eigenes Profil.
- **`/tasks`** und **`/contacts`** sind **team-weit geteilt** — alle User (auch Gäste) sehen dieselben Tasks/Kontakte. Kein privates Adressbuch pro User. Das ist eine DoD-Vorgabe der Checkliste, keine freie Team-Entscheidung.

## Security Rules

```json
{
  "rules": {
    "tasks": { ".read": "auth != null", ".write": "auth != null" },
    "contacts": { ".read": "auth != null", ".write": "auth != null" },
    "users": {
      "$uid": { ".read": "auth.uid === $uid", ".write": "auth.uid === $uid" }
    }
  }
}
```

- **Tasks/Kontakte:** jeder eingeloggte User (inkl. Gast) darf lesen **und** schreiben — bewusst offen, damit Prüfer/Besucher das Projekt ohne Registrierung komplett testen können.
- **`/users/{uid}`:** nur der eigene Account darf sein Profil lesen/schreiben.
- Die Rules sind seit 2026-09-xx für **alle** aktiv (vorher zwischenzeitlich offen, während die Auth-Anbindung noch nicht überall fertig war).

## Wichtig für eigene REST-Aufrufe: Auth-Token nicht vergessen

Die Rules verlangen `auth != null` bzw. `auth.uid === $uid` — das gilt auch für reine `fetch()`-Aufrufe (nicht nur SDK-Funktionen). Ohne Token wird die Anfrage mit `401 Unauthorized`/`"Permission denied"` abgelehnt:

```js
const idToken = await user.getIdToken();
const response = await fetch(`${window.firebaseUrl}users/${user.uid}.json?auth=${idToken}`);
```

Liegt kein `user`-Objekt direkt vor (z. B. in einer eigenen Utility-Funktion, die einfach nur Daten laden will), über `window.auth.currentUser` gehen — siehe [Stolperfallen](Stolperfallen) für die Race-Condition dabei.

`window.firebaseUrl` kommt aus [script.js](script.js).

## Warum kein Passwort in `/users/{uid}`

Firebase Auth verwaltet Passwörter komplett separat und verschlüsselt — sie tauchen in der eigenen Datenbank nirgends auf. Das ist der größte Unterschied zum alten Mock, der Passwörter noch direkt mit den Profildaten zusammen gespeichert hat.

## Weiter geht's mit

- [auth-service.js](auth-service.js) — wo `/users/{uid}` geschrieben (Registrierung) und gelesen (Login) wird
- [login-status.js](login-status.js) — wo `/users/{uid}` beim Seitenaufruf nachgeladen wird

---
⬆ Zurück nach oben · [Home](Home)
