# Meine Rezeptküche
Installierbare Web-App für Android und andere moderne Browser.

## GitHub Pages
1. Öffentliches Repository `rezeptkueche` erstellen.
2. Alle Dateien aus diesem ZIP direkt in das Hauptverzeichnis hochladen (nicht das ZIP selbst).
3. Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save.
4. Nach Veröffentlichung die in Pages angezeigte HTTPS-Adresse öffnen.
5. In Chrome auf Android: Menü ⋮ → App installieren bzw. Zum Startbildschirm hinzufügen.

Die App benötigt beim ersten Aufruf Internet. Danach ist die Offline-Nutzung über den Service Worker vorgesehen. Rezepte und Einkaufslisten werden lokal gespeichert, nicht auf GitHub. Vor einem Geräte- oder Adresswechsel unter Sicherung ein JSON-Backup exportieren und in der neuen App importieren. Keine persönlichen Backup-Dateien in das öffentliche Repository hochladen. Es gibt keine automatische Cloud-Synchronisierung.
