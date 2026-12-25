# Nea — Tempio DIB

Prototipo web in italiano di una chat con Nea. Il codice pubblico attuale rappresenta un'interfaccia iniziale, non un assistente AI funzionante o un servizio pronto per la produzione.

## Struttura rilevata

- `index.html`: pagina con campo di testo, pulsante Invia e area della chat.
- `css/style.css`: stile della pagina.
- `js/config.js`: configurazione del prototipo.
- `js/chat.js`: file previsto per la logica della chat, ma attualmente contiene solo un riferimento a un file locale anziché un'implementazione JavaScript.
- `.github/workflows/deno.yml`: workflow di esempio con Deno per lint e test.
- `SECURITY.md`: modello di policy di sicurezza da completare.

## Stato

La pagina può essere ispezionata come HTML statico; l'invio del messaggio non è implementato in questo snapshot. Prima di dichiarare la chat funzionante occorre recuperare o implementare la logica applicativa, progettare un eventuale backend per proteggere le credenziali e aggiungere verifiche riproducibili.

Non inserire chiavi API nei file JavaScript pubblici o nel repository. Non sono stati verificati esecuzione, chiamate ai servizi esterni o risultati di CI per questa documentazione.

## English summary

An early Italian-language static chat interface. The referenced chat script is not currently an executable implementation, so the repository should not be treated as a working AI assistant. Runtime verification and safe backend integration remain pending.
