# CV Builder

Generatore di curriculum vitae in un unico file HTML: compili i campi, vedi l'anteprima su un foglio A4 e stampi o salvi in PDF. Nessun server, nessuna installazione, nessuna dipendenza.

![Anteprima di CV Builder](docs/screenshot.png)

## Funzionalità

- Anteprima A4 in tempo reale, pensata per la stampa su una sola facciata
- "Adatta a una pagina": riduce in automatico il contenuto (fino all'80%) per farlo stare in un foglio, con avviso se il testo è ancora troppo lungo
- Due layout, a due colonne (moderno) o a una colonna (classico), e colore principale personalizzabile
- Sezioni: dati personali, profilo, esperienze, formazione, corsi e certificazioni, competenze, lingue, soft skills, interessi, referenze, pubblicazioni e altre informazioni; ognuna si può nascondere
- Competenze con barra di livello e lingue con livello CEFR (A1-C2, Madrelingua)
- Link e profili (GitHub, LinkedIn, portfolio e altri) cliccabili anche nel PDF; per GitHub e LinkedIn basta lo username
- Foto profilo ritagliata e ridimensionata in automatico
- Dicitura privacy a piè di pagina, con formule riferite al D.Lgs. 196/2003 (art. 111-bis) come modificato dal D.Lgs. 101/2018 e al GDPR
- Salvataggio automatico nel browser, esportazione e importazione dei dati in JSON

## Come si usa

1. Apri `index.html` in un browser con un doppio clic, oppure usa la versione online (vedi sotto).
2. Compila le sezioni dal menu a sinistra.
3. Controlla l'anteprima a destra: la barra in alto indica se il CV sta in una pagina.
4. Premi "Stampa / Salva PDF". Nella finestra di stampa scegli formato A4 e scala 100%.

Per provare l'app con dei dati di esempio, usa "Carica dati" e seleziona `esempio-cv.json`.


## Privacy e dati

Tutto resta nel tuo browser: l'app non invia dati a nessun server e non usa tracciamento. La bozza viene salvata nel `localStorage` del browser; su un computer condiviso usa "Azzera tutto" a fine lavoro. I file JSON esportati contengono i tuoi dati personali, foto compresa: non pubblicarli.

## Formato dei dati

L'esportazione è un file JSON con due blocchi, `form` (campi di testo e impostazioni) e `state` (liste di voci, competenze, lingue, link, visibilità delle sezioni). I file creati con le versioni precedenti, con stelle, pallini e campi singoli per LinkedIn e sito web, vengono convertiti in automatico al caricamento.

## Browser supportati

Versioni recenti di Chrome, Edge, Safari e Firefox. L'adattamento automatico a una pagina usa la proprietà CSS `zoom`, quindi su Firefox richiede la versione 126 o successiva.

## Nota sulla dicitura privacy

Le formule proposte nel piè di pagina sono un testo di partenza e non costituiscono consulenza legale. Verifica quella adatta al tuo caso.

## Struttura del repository

```
index.html            l'app, con HTML, CSS e JavaScript in un solo file
esempio-cv.json       dati di esempio da caricare con "Carica dati"
docs/screenshot.png   immagine usata in questo README
LICENSE               licenza MIT
README.md             questo file
```

## Licenza

Distribuito con licenza MIT. Vedi il file [LICENSE](LICENSE).
