# login-status.js

## Zweck
Schützt Seiten, die nur für eingeloggte User zugänglich sein sollen (Summary, Board, Contacts, Add-Task, Greeting). Prüft beim Laden der Seite automatisch, ob ein User eingeloggt ist — falls nicht, wird sofort zur Login-Seite (`index.html`) umgeleitet.

## Einbindung
Nur den Script-Tag im `<head>` der jeweiligen Seite ergänzen — keine weitere Anpassung nötig:
Kein defer nötig, da die Funktion nichts vom DOM braucht, nur localStorage

​```html
<script src="../js/login-status.js"></script>
​```

## Wie es funktioniert
Liest den Eintrag currentUser aus localStorage aus (wird von login.js beim erfolgreichen Login dort gespeichert)
Ist kein User gespeichert → sofortiger Redirect zu ../index.html
Ist ein User gespeichert → Seite lädt normal weiter
## Pfad-Hinweis
../index.html funktioniert für alle Seiten in html/, weil index.html eine Ebene höher im Projekt-Root liegt. Nicht auf einen absoluten Pfad (/index.html) umstellen — würde auf GitHub Pages brechen, weil die Live-Demo unter einem Unterpfad läuft (romanbuchdev.github.io/Join/), nicht auf der Domain-Wurzel.

## Voraussetzung
Setzt voraus, dass die Seite (oder ein zuvor geladenes Script) currentUser bereits korrekt in localStorage gespeichert hat — passiert aktuell in login.js nach erfolgreichem Login/Gast-Login.
