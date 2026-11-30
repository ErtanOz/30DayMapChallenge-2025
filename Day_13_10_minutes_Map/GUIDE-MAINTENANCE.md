# Weihnachtsmarktführer 2026

Die bisherige Mobile-URL und `index.html` liefern den Weihnachtsmarktführer als statisches HTML aus. `karte.html` erhält die bisherige Kartenoberfläche. Alle Seiten lassen sich gemeinsam in ein beliebiges Unterverzeichnis deployen.

## Bearbeiten

- `markets.json`: Ortsdaten, Termine, Öffnungszeiten, Quellen und Recherchezeitpunkt.
- `karte.template.html`: Vorlage der interaktiven Karte.
- `../tools/build_christmas_guide.py`: eigene redaktionelle Texte, Rundgang, HTML- und CSS-Ausgabe.
- Aus dem Repository: `python tools/build_christmas_guide.py`.

Sieben längere Porträts sind für Suchmaschinen freigegeben. Die übrigen kurzen Steckbriefe sowie unbestätigte Vorjahreseinträge tragen `noindex,follow`, bleiben aber für Menschen direkt verlinkt. Eine Quelle im alten Bestand ist keine erneute Verifikation. Der Stand vom 25.11.2026 wird dort bewusst beibehalten.

## Werbeeinbindung

Noch kein Werbenetzwerk wird geladen. Der ausgeblendete Platz `data-ad-position="editorial-between-sections"` ist für eine spätere manuelle Platzierung zwischen redaktionellen Abschnitten vorgesehen. Keine automatischen Anzeigen auf der Karte, kurzen Steckbriefen, Lade- oder Fehleransichten hinzufügen. Erst nach Freigabe und Einwilligungsintegration mit einer echten Anzeigenblock-ID aktivieren. Die Publisher-ID allein ist keine Anzeigenblock-ID. Keine Genehmigungszusage aus dem Umbau ableiten.

## Noch vom Betreiber zu ergänzen

- Vollständige öffentliche Betreiberangaben für das Impressum.
- Datenschutzerklärung für das tatsächliche Hosting, externe Dienste und spätere Werbung fertigstellen. Die vorhandene Informationsseite beschreibt die technischen Funktionen, ersetzt keine vollständige Erklärung für unbekannte Hosting- und Werbekonfigurationen.
- Bildnutzungsrechte für die bereits im Altbestand enthaltenen externen Popup-Bilder prüfen.
- Bei eigener Domain alle Unterseiten und CSS-Dateien ausliefern. Eine Weiterleitung allein auf eine HTML-Datei genügt nicht. Kein CNAME am Repository-Stamm ergänzen, da es auch andere Kartenprojekte enthält.

## Validierung der Überarbeitung

Statische Links und Überschriften aller 54 erzeugten HTML-Seiten sowie JavaScript-Syntax der Kartenansicht geprüft. Die endgültige Live-Prüfung im Browser erfolgt nach dem GitHub-Pages-Deployment.
