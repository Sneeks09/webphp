# Projekt: webphp

## Setup & Workflow (vom Nutzer festgehalten)

- **Lokale Entwicklung:** Auf dem **Mac**, Terminal ist **Warp Terminal** (warp.dev).
- **Sync-Drehscheibe:** Immer **GitHub** – kein Gerät spricht direkt mit einem
  anderen. Mac, ggf. iPhone und Claude-Cloud-Sessions hängen alle am selben
  GitHub-Repo (`sneeks09/webphp`).
- **iPhone:** Soll evtl. später eingebunden werden (z. B. Claude-App zum Steuern
  oder Working Copy als iOS-Git-Client). Noch offen.
- Auf dem Mac existiert bereits ein eigenes „Konzept zur Verteilung".

## Aktuelles Vorhaben: Bots vom Bilder-Scannen aussperren

- **Webserver:** **Nginx**
- **Schutzgrad:** **Maximal** – Bilder nur über ein **PHP-Skript mit
  Token/Session** ausliefern, direkter Zugriff auf die Bilddateien komplett
  gesperrt. Zusätzlich robots.txt, `X-Robots-Tag: noimageindex`,
  Hotlink-/Referer-Schutz, Sperren bekannter Scraper-User-Agents, Rate-Limiting.
- Hinweis: 100%-Schutz ist unmöglich (sichtbare Bilder sind ladbar) – Ziel ist
  deutliche Erschwernis.

## Status

- Implementierung des Bilder-Schutzes noch **nicht begonnen** (auf Wunsch des
  Nutzers vorerst nur Kontext festhalten).
