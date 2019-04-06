- [Firefox](#firefox)
  - [Per cambiare il percorso dell'icona nel file desktop (raccomandato)](#per-cambiare-il-percorso-dellicona-nel-file-desktop-raccomandato)
  - [Per creare il collegamento](#per-creare-il-collegamento)
- [Icona alternativa](#icona-alternativa)
- [Colore alternativo](#colore-alternativo)

### Firefox

Ci sono due opzioni che puoi scegliere:

#### Per cambiare il percorso dell'icona nel file desktop (raccomandato)

1. Vai alla `/usr/share/applications/`;
2. Trova il file di configurazione di *desktop* `Firefox`;
3. Apri il file con il tuo editore di testo favorito;
4. Trova l'opzione `Icon=...` e modificala con una di tre alternative: `Icon=firefox` o `Icon=firefox-20` o `Icon=firefox-mozilla`. Salvalo.

#### Per creare il collegamento

Esegui i comandi:

```
# Dipende da dove hai installato il tema di icone Suru++ Ubuntu
cd ~/.icons/Suru++-Ubuntu/apps/scalable`
cd /usr/share/icons/Suru++-Ubuntu/apps/scalable`

# Scegli una delle alternative:
ln -sfnr firefox-20.svg firefox.svg
ln -sfnr firefox-mozilla.svg firefox.svg
```

Per ritornare all'originale, hai bisogno di copiare l'icona originale `firefox.svg` dalla cartella `alternatives` sul repositorio, per la cartella `Suru++-Ubuntu/apps/scalable`. 

### Icona alternativa

1. Vai alla cartella `alternatives` sul repositorio;
2. Scegli una delle tue icone preferite e copiala per la `Suru++-Ubuntu/apps/scalable`.
3. Esegui i comandi:

```
cd ~/.icons/Suru++-Ubuntu/apps/scalable
# A esempio, crea il collegamento alternativo per l'icona senza suffisso: ln -sfnr backup-alt1.svg backup.svg
ln -sfnr nuovo.svg vecchio.svg
```

Per ritornare all'originale, hai bisogno di copiare l'icona originale senza suffisso dalla cartella from the folder `alternatives` sul repositorio, per la cartella `Suru++-Ubuntu/apps/scalable`. 

### Colore alternativo

1. Vai alla cartella `alternatives` sul repositorio;
2. Scegli uno dei colori preferiti delle icone e copialo per la `Suru++-Ubuntu/apps/scalable`.
3. Esegui i comandi:

```
cd ~/.icons/Suru++-Ubuntu/apps/scalable
# A esempio, crea il collegamento alternativo per l'icona senza suffisso: ln -sfnr backup-azzuro.svg backup.svg
ln -sfnr nuovo.svg vecchio.svg
```

Per ritornare all'originale, hai bisogno di copiare l'icona originale senza suffisso dalla cartella from the folder `alternatives` sul repositorio, per la cartella `Suru++-Ubuntu/apps/scalable`. 