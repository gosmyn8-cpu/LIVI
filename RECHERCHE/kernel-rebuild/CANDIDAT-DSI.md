# Candidat DSI (repli improbable)

Cette branche conserve la chaine d'affichage MIPI-DSI d'origine de LIVI (DPHY + dsi +
panel he0801a068, 452x1280) INCHANGEE, comme troisieme candidat separe.

Probabilite : FAIBLE. Preuves convergentes pour du RGB666 parallele (appareil frere
HZ-B500, meme F133/D1s et meme dalle 1024x600 : lcd_if=0, RGB18, PD0-PD21). Notre dalle
est 1024x600, alors que le panel DSI de reference est 452x1280 : un vrai candidat DSI
1024x600 exigerait une sequence d'init DSI specifique, inconnue a ce jour.

A n'essayer que si les candidats RGB (xfh-1024x600) et LVDS (xfh-1024x600-lvds) echouent
tous les deux ET qu'un indice physique pointe vers du DSI.
