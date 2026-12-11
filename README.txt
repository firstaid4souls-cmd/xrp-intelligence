# XRP Intelligence – Android PWA beta

## Telepítés telefonról
1. Töltsd le és csomagold ki a ZIP-et.
2. A benne lévő fájlokat tedd fel egy HTTPS statikus tárhelyre (például GitHub Pages).
3. Android Chrome-ban nyisd meg a közzétett `index.html` oldalt.
4. Chrome menü (⋮) → „Alkalmazás telepítése” vagy „Hozzáadás a kezdőképernyőhöz”.

A PWA telepítéséhez HTTPS szükséges. A ZIP önmagában nem egy Android APK.

## Jelenlegi élő adatkapcsolatok
- Binance Spot: XRPUSDT, BTCUSDT 24 órás ticker, XRPBTC árfolyam, XRPUSDT könyv teteje.
- Binance USDⓈ-M Futures: XRPUSDT open interest és funding.
- XRPL Cluster: nyilvános `server_info` JSON-RPC.

## Korlátok
A kiadás nem tartalmaz bekötött ETF-flow, tőzsdei tartalék, RLUSD supply, whale flow vagy részletes XRPL aktivitási adatfolyamot. Ezeket nem helyettesíti kitalált adattal; külön integrációt igényelnek. Az adatforrások elérhetősége, CORS-szabályai és földrajzi korlátozásai változhatnak. A Binance-adatok egyetlen tőzsdét reprezentálnak, nem a teljes piacot.

Ez információs dashboard, nem befektetési tanács.
