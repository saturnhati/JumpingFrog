# Jumping Frog

Clicchi la rana. La rana salta. Il contatore sale. Non è un gioco profondo, è una rana.

**▶︎ [Demo live](https://jumpingfrog.saturnhati.com)**

## Cosa fa

- Un click = un salto, con animazione e ombra — tutto in CSS.
- Un contatore dei salti, perché i numeri che salgono sono divertenti.
- Dopo un numero casuale di salti (tra 20 e 90) la rana si stanca e cambia espressione.
- Dieci salti dopo... succede una cosa. Non te la spoilero.

> ⚠️ **Avviso luci lampeggianti.** Alla fine succede un effetto con lampeggio rapido, e prima
> parte una modale che chiede se soffri di epilessia: se rispondi di sì, il lampeggio non parte.
> Se il lampeggio ti dà fastidio in generale, evita di arrivare fino in fondo.

## Come è fatto

Tre file e niente altro: `index.html`, `css/style.css`, `js/index.js`. Nessun build step,
nessuna dipendenza, nessun framework.

- Il salto è una classe CSS aggiunta al click e rimossa dopo 1,5s con `setTimeout`.
- La soglia di stanchezza è un numero scelto a caso da un array, così ogni partita è diversa.
- Le immagini della rana sono tre: normale, che piange, morta.

Font da Google Fonts e icone da FontAwesome via CDN: senza rete l'app funziona, ma senza
quelle due cose.

🇮🇹 Italiano · [English](README.md)

## Avvio

Apri `index.html` nel browser, oppure:

```bash
python3 -m http.server 8000
```

## Licenza

[MIT](LICENSE)
