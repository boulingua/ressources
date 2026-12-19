# Hinweise zur Pflege des Ressourcenkatalogs

Die drei Sprachfassungen der Hinweise stehen unter `content/de/`,
`content/en/` und `content/fr/`. Dort liegen jeweils `imprint.md`,
`privacy.md`, `disclaimer.md` und `about.md`. Hugo erzeugt die
HTML-Seiten unter `public/`. Die Navigation steht in `hugo.toml`.

## Messung

Der Katalog lädt den Plausible-Code von `analytics.hellebo.de`.
Die Kennung und Skriptadresse stehen in `hugo.toml` unter
`params.plausible`. Änderungen dort erfordern einen Abgleich mit
allen drei Datenschutzhinweisen. Im Katalog gibt es keine
VG-WORT-Zählmarken.

## Prüfung

Nach dem [lokalen Build](README.md#lokal-bauen) die Prüfungen
aus dem in `release-pins.json` festgelegten Kit ausführen.
Bei einem Checkout im Nachbarordner `kit` funktioniert das so.

```sh
python ../kit/scripts/verify_analytics.py .
python ../kit/scripts/verify_site_links.py .
```

Der erste Test vergleicht Skripte, Seitenkennung und die drei
veröffentlichten Datenschutzhinweise mit der Konfiguration.
Der zweite prüft die internen Verweise im erzeugten HTML.
