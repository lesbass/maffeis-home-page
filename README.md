# Maffeis Home Page

Copia statica del sito **Maffeis Home Page**, con copyright 2000 nel piè di pagina.
La home viene dalla [cattura Wayback del 6 giugno 2001](https://web.archive.org/web/20010606034255/http://web.tiscali.it:80/maffeis/).
Il sito era archiviato in `web.tiscali.it/maffeis/`; il suo HTML cita anche `web.tiscalinet.it/maffeis`.

Il sito è pubblicato su [GitHub Pages](https://lesbass.github.io/maffeis-home-page/).

## Il mio primo sito

L’ho costruito a mano con Dreamweaver, pezzo per pezzo. Tutta la grafica l’avevo creata io apposta. Ci avevo messo il meglio dei siti che frequentavo all’epoca e che mi facevano sentire un po’ un hacker.

Non ha mai avuto davvero traffico, ma ci tengo a conservarlo perché mi ricorda da dove sono partito.

## Come aprirlo

Apri [www/index.html](www/index.html) oppure avvia il server dalla radice del repository.

```sh
python3 -m http.server 8182 --directory www
```

Apri `http://localhost:8182/`. I file del sito sono in `www/` e si possono servire direttamente senza dipendenze o build.

Le pagine con il layout originale sono larghe 1024 px, la soglia usata dallo script della home archiviata. Su finestre più strette il sito si scorre in orizzontale.

## Che cosa contiene

- 15 pagine HTML e 45 immagini di fonte archivistica, oltre agli altri file statici recuperati.
- Le date delle catture variano da file a file. [FONTI.tsv](FONTI.tsv) riporta l'URL Wayback e l'hash del contenuto scaricato prima di ogni adattamento. I percorsi nella tabella e nell'elenco qui sotto sono relativi a `www/`.
- Non è un backup integrale: per funzionare in locale le pagine non eseguono i banner Tiscali, gli script, i contatori o i moduli esterni. I collegamenti esterni ripristinati puntano a catture Wayback vicine al 2001 e usano `rel="nofollow noopener noreferrer"`. Le immagini recuperate sono inalterate.
- Le pagine conservano i testi e la grafica d'epoca, compresi eventuali vecchi riferimenti personali: controllali prima di rendere pubblico il repo.

## Immagini originali mancanti

- `altri.htm`: `altritop.gif`
- `test/duron800img.htm`: `test/back.jpg`, `test/duron800.jpg`
- `test/k6-2img.htm`: `test/back.jpg`, `test/k6-2.jpg`
- `test/k7img.htm`: `test/back.jpg`, `test/k7.jpg`
- `test/p120img.htm`: `test/back.jpg`, `test/p120.jpg`
- `test/p2img.htm`: `test/P2.jpg`, `test/back.jpg`
