Utilizza gli script per installare la versione più recente direttamente da questo repository (indipendentemente dalla tua distribuzione):

**NOTA:** Utilizza lo stesso comando per aggiornare il tema di icone.

#### Cartella ROOT (raccomandato)

```
wget -qO- https://raw.githubusercontent.com/Bonandry/suru-plus-ubuntu/master/install.sh | sh
```

#### Cartella HOME per GNOME

```
wget -qO- https://raw.githubusercontent.com/Bonandry/suru-plus-ubuntu/master/install.sh | env DESTDIR="$HOME/.icons" sh
```