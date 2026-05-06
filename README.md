# Neo Zeong — Phantom Aria deck viewer

Visualizzazione interattiva di due varianti di mazzo Gundam Card Game costruite
attorno a **Neo Zeong (GD04-033)** dal set Phantom Aria [GD04]:

- **Mono-Red** "Phantom Aria Frontal" — pressione massima, motore Neo Zeon a piena densità.
- **Red + White splash** "White Guard" — splash bianco difensivo, più resistente vs rush e control.

## Funzionalità

- Toggle in alto per switch tra le due varianti
- Diff highlight: **NEW** / **CUT** / **+/-** badge sulle carte cambiate
- Click su qualsiasi carta → lightbox con immagine grande + effetto integrale
- Selezione **alt-art** via tab nel lightbox (persistente in localStorage)
- Cost curve, color/type breakdown, top-traits per ogni variante

## Hosting

Pagina servita via GitHub Pages (file singolo `index.html`, nessuna build).
Le immagini delle carte arrivano dalla CDN proxy `images.weserv.nl` che
scavalca le restrizioni hotlink del sito ufficiale `gundam-gcg.com`.

## Generazione

Sorgente in `mcp-gundam-cardgame/decks/build_neo_zeong_html.py`, che attinge
dal data layer del server MCP `gundam-mcp` (carte sincronizzate via
`scripts/sync_data.py` + `scripts/sync_egman.py` per i set GD03/GD04/ST07-09).

## License

Card images © Bandai. Codice e composizione del mazzo: uso personale/educativo.
