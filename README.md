# xpeng

Verrou commun des applis personnelles d'Eric.

`verrou.json` contient une seule information : `"verrouille": true` ou `false`.
Les applis installées sur l'appareil marqué « Cet appareil est le G6 » lisent ce fichier ;
si `verrouille` vaut `true`, elles n'affichent plus que « Appli verrouillée ».
Le téléphone et la tablette ne sont jamais verrouillés.

Le fichier se modifie depuis le bouton « Verrouiller le G6 » des applis du téléphone
(clé GitHub limitée à ce dépôt), ou directement ici sur GitHub.

Le dossier `tests/` sert uniquement aux tests automatiques des applis (verrou forcé à oui / non) ; il ne verrouille rien.
