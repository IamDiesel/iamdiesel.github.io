# iamdiesel.github.io

Öffentliche Seiten zu [BrainManager](https://github.com/IamDiesel/BrainManager), veröffentlicht über GitHub Pages unter
<https://iamdiesel.github.io/>.

BrainManager selbst läuft privat im Heimnetz und ist aus dem Internet nicht erreichbar. Einige Dienste verlangen bei der
Registrierung einer App trotzdem eine öffentliche Startseite und eine Datenschutzerklärung. Dafür gibt es dieses Repository.

## Seiten

| Datei | Adresse | Inhalt |
|---|---|---|
| `index.html` | <https://iamdiesel.github.io/> | leitet weiter auf die Startseite von BrainManager |
| `brainmanager/index.html` | <https://iamdiesel.github.io/brainmanager/> | Startseite: was BrainManager ist und wofür es ein Google-Konto nutzt |
| `brainmanager/datenschutz.html` | <https://iamdiesel.github.io/brainmanager/datenschutz.html> | Datenschutzerklärung |
| `.nojekyll` | | GitHub Pages liefert die Dateien unverändert aus, ohne Jekyll |

## Wo die Adressen eingetragen sind

- **Google Cloud Console**, OAuth-Zustimmungsbildschirm des BrainManager-Projekts: Startseite und Link zur
  Datenschutzerklärung. Gebraucht für den Zugang zu Google Kalender und Gmail.
- **Splitwise**, Registrierung der App unter <https://secure.splitwise.com/apps>: Startseite als „Homepage URL“.
  Gebraucht für den API-Schlüssel, mit dem BrainManager geteilte Zahlungen als Ausgabe einträgt.

Ändert sich eine Adresse, muss sie dort ebenfalls angepasst werden.

## Ändern

Die Seiten sind reines HTML ohne Build-Schritt. Eine Änderung auf `main` pushen; GitHub Pages veröffentlicht sie nach
etwa einer Minute.

Die Texte beschreiben, welche Daten BrainManager von den verbundenen Diensten liest und schreibt. Kommt ein Dienst
hinzu oder ändert sich, was BrainManager dort tut, gehört das auch in Startseite und Datenschutzerklärung.