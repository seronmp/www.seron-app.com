# Seron: Website- und App-Uebersicht

Diese Datei beschreibt die Seiten und Apps, die von der Seron-Website verlinkt werden, sowie die Orte, an denen sie gepflegt werden.

## Website

Die Website ist mit Astro gebaut. Die Seiten liegen in `src/pages/`; gemeinsame Elemente und Layouts liegen in `src/components/` und `src/layouts/`.

- `/` ist die italienische Startseite.
- `/index-de` ist die deutsche Startseite.
- Der gemeinsame Seitenrahmen mit Seron-Header und Footer kommt aus `src/layouts/Layout.astro`.
- Statische Dateien wie Logos, Bilder und HTML-Präsentationen liegen unter `public/`.

## Apps und Produktseiten

### Salon

Die Startseite verlinkt den Salon-Terminservice extern auf `https://whatsapp-salon-api.emergent.host`. Die Website beschreibt Terminverwaltung und WhatsApp-Unterstützung. Die Präsentation liegt unter `public/slideshows/Salon.html`.

### Tableator

- Produktseiten: `/tableator` (Italienisch) und `/tableator-de` (Deutsch).
- Beschriebene Funktionen: Tischplan und Reservierungen, WhatsApp-Assistent, WhataPizza-Bestellungen sowie Chats und Schnellantworten.
- `public/tableator/app.html` bindet die eigentliche App in einem iFrame von `https://restabook.dns-ecd.workers.dev` ein. Der App-Code liegt nicht in diesem Website-Repository.
- Die Präsentation liegt unter `public/slideshows/tableator.html`.

### WhataPizza

- Produktseite: `/whatapizza?lang=de` (Deutsch) oder `/whatapizza?lang=it` (Italienisch).
- Die Seite erklärt QR-Code-Bestellungen per WhatsApp, Abholbestätigungen, Einrichtung und Preise. Das Anmeldeformular öffnet eine E-Mail an Seron.
- Die Texte erwähnen optionale digitale Stempelkarten und Reminder. Ob diese Funktionen in der extern betriebenen App bereits freigeschaltet sind, lässt sich aus diesem Repository nicht feststellen.
- Das Logo liegt unter `public/WhataPizza_logo.png`; Dashboard-Bilder liegen unter `public/slideshows/tableator-images/`.

### Seron Express Ritiri

Diese App wird separat im Repository [seronmp/seronexpress-ritiri](https://github.com/seronmp/seronexpress-ritiri) gepflegt und auf Vercel betrieben. Sie verwendet den Next.js-Basispfad `/seronexpress`; die Bedienseite ist `/seronexpress/ritiro`, die Kunden-/Kartenansicht `/seronexpress/card`.

Der Cloudflare Worker liegt im App-Repository unter `cloudflare/worker.js`. Er leitet die Kurzpfade `/seronexpress/ritiri` auf `/seronexpress/ritiro` um. Die Worker-Routen und Redirect-Regeln werden im Cloudflare-Dashboard verwaltet, nicht in diesem Astro-Projekt.

### Weitere externe Tools

- Autopark: `https://autopark-bz.vercel.app/`
- Raumakustikrechner: `https://seronmp.github.io/RaumAkustikRechner/`

## Rechtliche Seiten

Die Website enthält außerdem Datenschutz-/Privacy-, AGB-/Termini- und Impressum-Seiten. Die italienischen und deutschen Dateien liegen separat in `src/pages/`.

## Entwicklung und Veröffentlichung

Im Projektverzeichnis:

- `npm run dev` startet die lokale Astro-Vorschau.
- `npm run build` erstellt die statische Website in `dist/`.
- Ein Push auf `main` startet `.github/workflows/deploy.yml`; der Workflow veröffentlicht `dist/` über GitHub Pages.

Externe Apps, Vercel-Deployments und Cloudflare-Routen werden außerhalb dieses Repositories konfiguriert.
