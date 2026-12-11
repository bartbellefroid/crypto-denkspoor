# Crypto-denkspoor

Interactieve lijnenkaart van de begrippen uit bitcoin en crypto die in de Nederlandse podcast [Satoshi Radio](https://bitcoinalpha.nl) langskomen, besproken door Bart Mol, Bert Slagter en Peter Slagter. Zusje van [AI-denkspoor](https://github.com/bartbellefroid/AI-denkspoor).

Elk begrip is een station op een van vijf lijnen:

- **Geld & macro**: Gresham's Law, Dollar Smile, Cantillon-effect, fiscale dominantie, Nothing stops this train
- **Protocol & techniek**: halving, 21 miljoen, OP_RETURN, soft en hard forks, Lightning, Ark, selfish mining, quantumrisico
- **Markt & cycli**: vierjaarscyclus, realized price, MVRV, capitulatie, funding en liquidaties, mNAV
- **Veiligheid & bewaring**: not your keys, tegenpartijrisico, multisig en Shamir, supply chain attacks, helpdeskfraude
- **Regels & geopolitiek**: MiCA, Strategic Bitcoin Reserve, stablecoins, box 3, digitale euro, prediction markets

Per station: de kern, een beeld, hoe het in de podcast langskwam (aflevering, tijdstip waar bekend, spreker waar bekend) en een denkvraag.

## Gebruik

Zelfde werking als AI-denkspoor: stations lezen, Denkspoor Radio (voorlezen met de browserstem), voortgang en notities per station, en een export voor NotebookLM ([`satoshi-radio-crypto-denkspoor.md`](satoshi-radio-crypto-denkspoor.md)). De afleveringknoppen zoeken de aflevering op YouTube; spring daar zelf naar het tijdstip.

## Bestanden

| Bestand | Inhoud |
|---|---|
| `index.html` | De pagina. Werkt los (GitHub Pages) en als Claude-artifact. |
| `data/theories.json` | Alle 56 stations. |
| `bronnen.html` | Kijk-, luister- en leeswerk uit de laatste drie afleveringen: nieuw naar oud, per aflevering video, audio, tekst. |
| `data/bronnen.json` | De bronnen, met wie het aanraadde, tijdstip en waarom. |
| `data/meta.json` | Laatst verwerkte aflevering en geciteerde afleveringen. |
| `satoshi-radio-crypto-denkspoor.md` | Alle stations als bron voor NotebookLM. |

## Bron en status

Opgebouwd per concept: elk begrip is opgezocht in alle uitgeschreven Satoshi Radio-afleveringen (t/m #445) via de Bitcoin Alpha-connector. Stations met `"geverifieerd": true` zijn gecontroleerd tegen de shownotes van de aflevering; bij `false` komt de context uit zoekfragmenten van het transcript en is die nog niet nagelezen.

Persoonlijk leerproject, geen officiële uitgave van Bitcoin Alpha of Satoshi Radio, en geen beleggingsadvies.
