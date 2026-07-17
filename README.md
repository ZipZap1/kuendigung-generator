# Kündigungsschreiben-Generator

Self-contained Single-File-HTML (kein Build, keine Abhängigkeiten). Erzeugt clientseitig ein rechtssicheres Muster-Kündigungsschreiben (DIN-5008-nah) für 8 Vertragsarten, mit PDF-Ausgabe (über den Druckdialog) und „Text kopieren". Monetarisierung über als „Anzeige" gekennzeichnete Wechsel-/Vergleichslinks (Strom/Gas, DSL, Kfz, Mobilfunk).

Teil des closelyst-Portfolios. Die hier gebaute **PDF-/Brief-Engine** ist der wiederverwendbare Baustein für weitere Generatoren (Einspruch, Widerspruch, Angebot …).

## Funktionen

- 8 Vertragsarten mit eigener Frist-Info, Sonderkündigungs-Gründen und Zusatzfeldern (Rufnummer/Portierung, Kennzeichen, Zählernummer …).
- Ordentliche Kündigung („zum nächstmöglichen Zeitpunkt, hilfsweise …") **oder** Sonderkündigung (Umzug, Preis-/Beitragserhöhung, Sportunfähigkeit …).
- Live-Vorschau, PDF über `window.print()` (A4, `@page`-CSS), „Text kopieren" für E-Mail.
- Deeplink-Vorwahl per URL-Parameter: `?kategorie=mobilfunk` wählt die Vertragsart vor (für Landing-Unterseiten).
- Privacy-first: Eingaben bleiben im Browser, keine Server-Übertragung, keine Cookies, keine externen Requests.
- Impressum + Datenschutz (closelyst), SEO-Gerüst (WebApplication + HowTo + FAQPage-Schema), FAQ.

## Aufbau (als Template)

| Block | Wo | Zweck |
|---|---|---|
| `VERTRAGSARTEN` | `<script>` oben | **8 Kategorien** als Config (Label, Frist, Sonderkündigung, Zusatzfelder, Affiliate-Slot) |
| `AFFILIATE` | `<script>` | Wechsel-CTAs je Slot – echte Links hier eintragen (`url:''` ⇒ Platzhalter) |
| `buildLetter()` | `<script>` | Die **Brief-Engine**: baut Vorschau-HTML + Reintext für „Kopieren" |
| Druck-CSS | `<style>` `@media print` | Nur `#brief` kommt aufs A4-Papier |

## Nächster Schritt: Landing-Unterseiten (der eigentliche SEO-Hebel)

Der Hub rankt auf „kündigungsschreiben generator". Das Volumen liegt aber bei vertragsspezifischen Keywords („handyvertrag kündigen vorlage" …). Muster:
`/kuendigung/mobilfunk`, `/kuendigung/dsl`, `/kuendigung/kfz-versicherung`, `/kuendigung/strom-gas`, `/kuendigung/fitnessstudio` …
Jede Unterseite: eigener H1, Intro + Frist-Box (aus `VERTRAGSARTEN`), HowTo, FAQ, und Primär-CTA per Deeplink `index.html?kategorie=<key>` (der Generator ist damit vorbelegt).

## Affiliate-Links eintragen

Im `AFFILIATE`-Objekt (oben im `<script>`) je Slot `url` setzen. Passende Programme: CHECK24 Partnerprogramm, Verivox, Tarifcheck.de, financeAds. Höchster Payout: DSL (45–72 €/Sale) und Kfz (35–80 €/Sale); Strom/Gas als stornofreies Lead-Modell (~16–20 €). Button wird automatisch als `rel="sponsored nofollow"` gerendert und ist mit „Anzeige" gekennzeichnet (§ 5a UWG).

## Hosten / Deploy

Statische Dateien – lokal `python3 -m http.server 8771`, oder deployen:
```bash
cd ~/Downloads/kuendigung-generator
npx vercel --prod                      # oder
git push  &  GitHub Pages aktivieren   # (Repo bereits per gh angelegt)
```
Nach Deploy: `example.com` in `index.html` (canonical/og) durch die echte URL ersetzen; Search-Console-Property + Sitemap für die neue URL anlegen.

## Wichtig

Unverbindliches Musterschreiben, **keine Rechtsberatung**. Miet- und Arbeitsverträge sind bewusst **nicht** im Startset (Schriftform-Pflicht). Zugangsnachweis (Einwurf-Einschreiben) und Kündigungsbestätigung sind Sache des Nutzers – im Disclaimer erklärt.
