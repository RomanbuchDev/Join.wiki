# Stolperfallen

Sammlung bekannter Fehlerquellen aus der praktischen Umsetzung — damit nicht jeder im Team dieselben Bugs einzeln findet.

## 1. Script ohne `defer` läuft vor dem Firebase-Modul

**Symptom:** `Uncaught TypeError: window.auth is not a function` (oder `window.onAuthStateChanged`/`window.signInWithEmailAndPassword` usw.)

**Ursache:** Ein klassisches `<script>` **ohne** `defer`/`async` wird sofort ausgeführt, sobald der Parser darauf trifft — auch wenn `script.js` (das Modul) weiter oben im HTML steht. Module sind immer verzögert, klassische Scripts ohne `defer` nicht.

**Vermeidung:** Jedes Script, das `window.auth` & Co. benutzt, braucht `defer`. Siehe [Neue Seite einrichten](Neue-Seite-einrichten).

## 2. `const`/`let` kollidieren zwischen Dateien

**Symptom:** `Uncaught SyntaxError: Identifier 'xyz' has already been declared`

**Ursache:** `const`/`let` auf oberster Ebene eines klassischen Scripts landen zwar nicht auf `window`, teilen sich aber trotzdem einen gemeinsamen Bereich über **alle klassischen `<script>`-Tags derselben Seite**. Deklarieren zwei Dateien denselben Namen, kracht's.

**Vermeidung:** Werte, die mehrere Dateien brauchen, gehören zentral in `script.js`, explizit an `window` gehängt (z. B. `window.firebaseUrl`) — nicht in mehreren Dateien mit `const` wiederholt. Siehe [script.js](script.js).

## 3. REST-Aufruf ohne Auth-Token

**Symptom:** `401 Unauthorized`, Firebase antwortet mit `"Permission denied"` bzw. die Antwort ist `null`, obwohl Daten vorhanden sein sollten.

**Ursache:** Die Security Rules sind für alle aktiv (nicht mehr offen wie zu Beginn der Umstellung) und verlangen eine authentifizierte Anfrage (siehe [Datenmodell](Datenmodell)). Das SDK authentifiziert automatisch, reine `fetch()`-Aufrufe nicht — ohne `?auth=idToken` gilt die Anfrage als nicht eingeloggt. Betrifft **jede** eigene Seite, sobald sie auf Firebase umgestellt wird, nicht nur Bereich 1.

**Vermeidung, falls ein `user`-Objekt direkt vorliegt** (z. B. im `onAuthStateChanged`-Callback):
```js
const idToken = await user.getIdToken();
fetch(`${window.firebaseUrl}users/${user.uid}.json?auth=${idToken}`);
```

**Vermeidung, falls kein `user`-Objekt zur Hand ist** (z. B. in einer eigenen Utility-Funktion wie beim Kontakte-Bereich, die einfach nur Daten laden/speichern will): über `window.auth.currentUser` gehen — aber erst, nachdem sichergestellt ist, dass der Auth-Status feststeht (siehe Punkt 7 unten):
```js
await window.getCurrentUser();
const idToken = await window.auth.currentUser.getIdToken();
fetch(`${BASE_URL}/contacts.json?auth=${idToken}`);
```

## 4. Gast-User hat kein Profil in der Datenbank

**Symptom:** `Cannot read properties of null (reading 'name')` beim Nachladen des Profils.

**Ursache:** `loginAsGuest()` legt nie ein Profil unter `/users/{uid}` an (nur echte Registrierung tut das) — `fetch()` auf einen nicht existierenden Pfad liefert `null`, kein Fehler.

**Vermeidung:** Vor dem Nachladen des Profils prüfen, ob der User anonym ist (`user.isAnonymous`), und in dem Fall gar nicht erst versuchen, ein Profil zu laden. Siehe [login-status.js](login-status.js).

## 5. Reihenfolge der Prüfungen bei `null`-Checks

**Symptom:** `Cannot read properties of null (reading '...')`, obwohl eigentlich genau dieser Fall (niemand eingeloggt) abgefangen werden sollte.

**Ursache:** Wird `user.irgendwas` geprüft, **bevor** überhaupt getestet wurde, ob `user` `null` ist, crasht genau der Fall, den man abfangen wollte.

**Vermeidung:** `if (!user) { ... }` immer als **erste** Prüfung, alles, was auf Eigenschaften von `user` zugreift, erst danach.

## 6. Auth-Guard blockiert die Login-/Signup-Seite selbst

**Symptom:** Man landet in einer Endlos-Schleife oder kann eine Seite gar nicht erst erreichen.

**Ursache:** Der Auth-Guard leitet nicht eingeloggte Besucher weg — genau die Zielgruppe von `index.html`/`signup.html`.

**Vermeidung:** Guard nur auf Seiten einbinden, die einen bestehenden Login voraussetzen. Siehe [Neue Seite einrichten](Neue-Seite-einrichten).

## 7. `window.currentUser`/`window.auth.currentUser` ist beim Seitenstart noch nicht gesetzt

**Symptom:** Eigener Code liest `window.currentUser.name` und bekommt `Cannot read properties of undefined`. Oder: `window.auth.currentUser.getIdToken()` wird direkt in einer `init()`-Funktion (z. B. bei `window.onload`) aufgerufen und wirft `Cannot read properties of null (reading 'getIdToken')`.

**Ursache:** `onAuthStateChanged` ist asynchron — der Guard braucht einen Moment, bevor `window.currentUser` bzw. `window.auth.currentUser` steht. Läuft eigener Code (z. B. beim Laden von Kontakten/Tasks) zu früh, ist beides noch `null`/`undefined`.

**Vermeidung:** Nicht selbst auf `window.currentUser`/das `authReady`-Event achten müssen — stattdessen `await window.getCurrentUser()` benutzen, das übernimmt das Warten automatisch, bevor irgendein Zugriff auf `window.currentUser` oder `window.auth.currentUser` passiert. Details und Code-Beispiel in [login-status.js](login-status.js).

---
⬆ Zurück nach oben · [Home](Home)
