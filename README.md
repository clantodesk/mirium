# Mirium Desk

Brand di ClantoDesk per Mirium srl (livello 1, Windows e macOS).

Questo repo contiene `brand.json`, `icons/` e `sito/`. La build la fa il workflow
«Partner build» di `clantodesk/clantodesk-client` con `partner: mirium`, che firma
con i certificati Clanto e pubblica qui la release
(`mirium-<versione>-x86_64.exe`, `.msi`, `.dmg`).

Le icone riproducono in vettoriale il simbolo del logo di mirium.it (blu
`#0B3B5B`, grigio `#747975`). Regole dei campi e delle icone:
`res/partner-template/README.md` in `clantodesk/clantodesk-client`.

## Pagina di download e guida

La cartella `sito/` è già configurata per Mirium Desk:

1. da questa pagina: *Code → Download ZIP*;
2. caricare `index.php` e `config.php` della cartella `sito/` in una cartella del proprio
   sito, per esempio `/desk/`;
3. aprire l'indirizzo di quella cartella.

Servono HTTPS, PHP 7.4 o successivo con l'estensione `zip` e una cartella scrivibile dal
server web. Testi e versione si aggiornano da soli. Contatti, informativa privacy e colore
si cambiano in `config.php`; `index.php` non va modificato.
