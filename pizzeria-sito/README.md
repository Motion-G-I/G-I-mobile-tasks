# Pizzeria Da Tonino — Sito vetrina

Sito web di esempio per una pizzeria/ristorante: una landing page completa,
responsive e **totalmente autonoma** (nessuna dipendenza esterna, funziona anche
offline).

## Come aprirlo

Basta aprire `index.html` in un browser. Nessun build, nessun server richiesto.

## Struttura

```
pizzeria-sito/
├── index.html        Pagina unica con tutte le sezioni
├── style.css         Stili (palette, layout, responsive)
├── script.js         Tab menù, lightbox galleria, form, animazioni
├── img/              Foto del sito (locali, già ottimizzate)
└── fonts/            Font self-hosted (Playfair Display + Lato)
```

## Sezioni

- **Hero** a tutto schermo con call-to-action
- **Highlights** (forno a legna, impasto 48h, ingredienti DOP, premi)
- **Chi siamo** con badge "anni di tradizione"
- **Menù** a schede: Pizze / Antipasti / Dolci / Bevande, con prezzi
- **Galleria** con lightbox navigabile (frecce / ESC)
- **Contatti** con form di prenotazione, orari e mappa
- **Footer** con link e social

## Come personalizzarlo per un cliente reale

| Cosa cambiare | Dove |
|---|---|
| Nome, indirizzo, telefono, email | `index.html` (navbar, sezione contatti, footer) |
| Voci di menù e prezzi | `index.html`, sezione `#menu` |
| Foto | sostituire i file in `img/` mantenendo gli stessi nomi |
| Colori (rosso/oro/crema) | variabili `:root` in `style.css` |
| Posizione mappa | parametri `bbox`/`marker` dell'iframe in `index.html` |
| Invio form prenotazione | collegare `script.js` a un'email o a un backend |

> Le foto attuali provengono da [Unsplash](https://unsplash.com) (licenza libera)
> e sono incluse a scopo dimostrativo.
