# Atlante delle opere d’arte in Italia

Prototipo responsive e accessibile di un motore di ricerca per opere conservate in musei e istituzioni culturali italiane. La demo include quattro ricerche verificate su fonti ufficiali, filtri senza ricaricamento, tre viste, mappa, cronologia di sessione e revisione manuale locale.

## Avvio

Non richiede installazione né chiavi API. Aprire `index.html` in un browser moderno oppure, dalla cartella del progetto, avviare un piccolo server locale:

```sh
python3 -m http.server 8080
```

Poi visitare `http://localhost:8080`.

## Dati e aggiornamento

I record dimostrativi sono nell’array `works` di `app.js`. Ogni record contiene fonte diretta, datazione, tecnica, istituzione, collocazione dichiarata, livello di attendibilità e nota prudenziale. La data generale di controllo è nella costante `VERIFIED`.

Prima di aggiungere o modificare un record:

1. usare la scheda ufficiale del museo o un portale istituzionale;
2. non dedurre la visibilità dalla sola appartenenza alla collezione;
3. indicare prestiti, restauri e attribuzioni controverse;
4. aggiornare la data di verifica;
5. usare immagini solo con licenza e attribuzione documentate.

## Pubblicazione

È un sito statico e può essere pubblicato su GitHub Pages, Netlify, Cloudflare Pages o qualunque hosting web. Non contiene credenziali. Per una versione con ricerca web automatica serviranno un backend, un database e credenziali conservate in variabili d’ambiente; l’interfaccia attuale funziona interamente in locale.

## Limiti della demo

Il dataset non è un catalogo completo. Le ricerche libere vengono ricondotte ai quattro casi dimostrativi; le altre mostrano l’intero piccolo archivio. Lo storico usa `sessionStorage`; le verifiche manuali usano `localStorage`.
