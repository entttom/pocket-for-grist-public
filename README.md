# Pocket for Grist

**Browse, edit, and add Grist records on iPhone and iPad.**

Pocket for Grist connects to Grist Cloud or your own Grist server. Use it to look up a customer on your phone, record an inspection on site, or work through a table on your iPad.

**[Download on the App Store][app-store]** · [Try the demo](#try-the-demo) · [Deutsch](#deutsch)

Requires iOS 26 or iPadOS 26 or later. Available in English and German.

## iPhone

| Browse documents | Find a record | Edit a record |
| :---: | :---: | :---: |
| <img src="docs/screenshots/iphone-documents.webp" width="200" alt="iPhone displaying the Maintenance and Customers demo documents and their tables"> | <img src="docs/screenshots/iphone-records.webp" width="200" alt="iPhone displaying a customer list with locations, categories, and a search field"> | <img src="docs/screenshots/iphone-editor.webp" width="200" alt="iPhone form for editing a customer's name, location, category, revenue, and last contact"> |
| Jump from a document to the table you need. | Search a table and open a matching row. | Update dates, amounts, and other fields in a form. |

## iPad

**Table view.** Scan several columns at once and switch tables from the sidebar.

<img src="docs/screenshots/ipad-table.webp" width="710" alt="Landscape iPad with a document sidebar and a customer table showing names, locations, categories, and revenue">

| Record details | Edit alongside your table |
| :---: | :---: |
| <img src="docs/screenshots/ipad-detail.webp" width="350" alt="Landscape iPad showing the document sidebar, customer list, and selected record side by side"> | <img src="docs/screenshots/ipad-editor.webp" width="350" alt="Landscape iPad with a customer edit form over the list and record detail"> |
| Keep the list in view as you open individual records and explore their links. | Save changes from the editor and return to the same record. |

The screenshots show the built-in demo with the app set to German.

## Try the demo

1. Open the app and tap **Connect to Grist**.
2. Select **Self-Hosted** and enter `demo` in both the **Server Address** and **API Key** fields.
3. Tap **Connect**. You can experiment with the sample records without a Grist account.

## Connect your Grist account

1. Sign in to Grist in your browser. Open your account settings and create an API key in the **Developer** section. [Grist's API key guide][api-guide]
2. In the app, tap **Connect to Grist**, then choose **Grist Cloud** or **Self-Hosted**. Enter the server address if you host Grist yourself.
3. Paste your API key and tap **Connect**. Your existing Grist permissions determine which records you can edit.

The app stores your API key in your device’s Keychain. You can turn on an app lock with Face ID or your device passcode. [Privacy policy][privacy]

## Free and Pro

| | Free | Pro |
| --- | --- | --- |
| Grist connections | One | Multiple |
| Create and edit records | One selected document | Every document you have permission to edit |
| Search, sort, filter, favorites, and CSV export | Included | Included |
| Offline documents | | Pin documents, edit offline, and sync changes when you reconnect |

Pro also adds saved views, bulk editing, photo uploads from the camera, and document, text, QR code, and barcode scanning. Monthly and yearly subscriptions are available in the app. [See the App Store listing][app-store]

## Help and feedback

I welcome bug reports and feature requests. If something goes wrong, include your app version, device model, and the steps to reproduce it. Keep API keys and private data out of public reports. [Open GitHub Issues][issues]

---

## Deutsch

Pocket for Grist bringt deine Grist-Dokumente aufs iPhone und iPad. Du kannst Datensätze suchen, bearbeiten und neu erfassen, in Grist Cloud oder auf deinem eigenen Server. [Im App Store laden][app-store]

- **Demo ausprobieren.** Tippe auf **Mit Grist verbinden** und wähle **Eigener Server**. Gib als Server-Adresse und API-Key jeweils `demo` ein und tippe auf **Verbinden**.
- **Eigene Daten verbinden.** Erstelle in den Grist-Kontoeinstellungen unter **Developer** einen API-Key. Wähle in der App **Grist Cloud** oder **Eigener Server** und füge den Schlüssel ein. Beim eigenen Server gibst du zusätzlich die Adresse ein. [Anleitung von Grist][api-guide]
- **Kostenlos und Pro.** Kostenlos kannst du die Dokumente einer Verbindung durchsuchen und ein ausgewähltes Dokument bearbeiten. Pro schaltet mehrere Verbindungen, Bearbeitung aller Dokumente mit Schreibrechten und Offline-Synchronisierung frei.
- **Hilfe.** Fehlerberichte und Funktionswünsche sind auch auf Deutsch willkommen. [GitHub Issues][issues]

Pocket for Grist is an independent app. Grist is a trademark of Grist Labs, Inc.

[app-store]: https://apps.apple.com/de/app/pocket-for-grist/id6832576469
[api-guide]: https://support.getgrist.com/rest-api/#api-keys
[issues]: https://github.com/entttom/pocket-for-grist-public/issues
[privacy]: https://entner.org/privacy-policy/
