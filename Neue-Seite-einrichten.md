# Neue Seite einrichten

Praktische Checkliste: welche Script-Tags braucht eine neue Seite, in welcher Reihenfolge — je nachdem, was die Seite tatsächlich braucht.

## Erst entscheiden: was braucht die Seite?

| Situation | Beispiel | Was nötig ist |
|---|---|---|
| Seite braucht Firebase-Funktionen (Login, Registrierung, Datenbank-Zugriff) | Login, Signup | [script.js](script.js) einbinden |
| Seite soll nur für eingeloggte User zugänglich sein | Board, Kontakte, Summary, Greeting | zusätzlich [login-status.js](login-status.js) einbinden |
| Seite ist selbst der Login/die Registrierung | `index.html`, `signup.html` | **kein** Auth-Guard — der würde nicht eingeloggte Besucher sofort wegschicken, genau die Leute, die die Seite erreichen sollen |

## Fall 1: Seite braucht nur Firebase (kein Guard)

```html
<script type="module" src="./script.js"></script>
<script src="./js/auth-service.js" defer></script>
<script src="./js/deine-seite.js" defer></script>
```

## Fall 2: Seite braucht Firebase + Auth-Guard

```html
<script type="module" src="../script.js"></script>
<script src="../js/login-status.js" defer></script>
<script src="../js/deine-seite.js" defer></script>
```

Mehr zum Guard selbst (was er tut, wie man `window.currentUser` in der eigenen Seite nutzt) in [login-status.js](login-status.js).

## Die Regeln, die dabei nie vergessen werden dürfen

1. **`script.js` muss `type="module"` haben, alles andere `defer`.** Reihenfolge im HTML: `script.js` zuerst, danach alles, was davon abhängt.
2. **Jedes Script, das `window.auth`/`window.onAuthStateChanged`/etc. benutzt, braucht `defer`** — ohne `defer` läuft es zu früh. Siehe [Stolperfallen](Stolperfallen).
3. **Pfade anpassen:** Von `/html/*.html` aus ist `script.js` unter `../script.js` erreichbar, von der Root (`index.html`) aus unter `./script.js`.
4. **Eigene `fetch()`-Aufrufe gegen die Realtime Database brauchen einen Auth-Token** (`?auth=idToken`) und müssen warten, bis der Login-Status feststeht (`await window.getCurrentUser()` zuerst) — sonst `401 Unauthorized` bzw. `Cannot read properties of null`. Siehe [Datenmodell](Datenmodell) und [Stolperfallen](Stolperfallen).

## Checkliste zum Abhaken

- [ ] `script.js`-Tag ergänzt, `type="module"`, richtiger relativer Pfad
- [ ] Falls Guard nötig: `login-status.js`-Tag ergänzt, mit `defer`
- [ ] Alle Scripts, die Firebase-Funktionen nutzen, haben `defer`
- [ ] Eigene `fetch()`-Aufrufe gegen die Datenbank haben `?auth=idToken` und warten vorher auf `window.getCurrentUser()`
- [ ] Im Browser getestet: Konsole offen, keine Fehler beim Laden
- [ ] Falls Guard aktiv: einmal eingeloggt und einmal ausgeloggt (Inkognito-Fenster) getestet

## Weiter geht's mit

- [auth-service.js](auth-service.js) — welche Funktionen dir zur Verfügung stehen
- [login-status.js](login-status.js) — Details zum Guard-Mechanismus

---
⬆ Zurück nach oben · [Home](Home)
