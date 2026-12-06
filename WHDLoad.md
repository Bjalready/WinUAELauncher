• Source 1 : Extended ROM CD32 (cdstrap 40.13, 512 Ko).
• Source 2 : Kickstart 1.3 (exec 34.2, 256 Ko) — Amiga 500.
• Source 3 : Extended ROM CDTV (cdtv 35.9 / cdstrap 8.2, 256 Ko) — Commodore CDTV.
• Source 4 : Kickstart 3.1 (exec 40.9, 512 Ko) — Amiga CD32.
• Source 5 : Kickstart 3.1 (exec 40.10, 512 Ko) — Amiga 1200.

Où copier ces fichiers pour finaliser l'installation

Pour que votre lanceur et WHDLoad fonctionnent sans aucune erreur sur toutes les machines (A500, A1200, CD32 et CDTV), placez ces fichiers aux deux endroits suivants :
1. Dans votre dossier BIOS principal (le dossier BIOS situé à côté de WinUAELauncher.exe ou celui que vous avez configuré dans le lanceur) :
	• Copiez l'ensemble des 5 fichiers tels quels.
2. Dans le sous-dossier Devs\Kickstarts de votre dossier système WHDLoad (pour que les jeux WHDLoad A500 et A1200 démarrent sans réclamer de Kickstart) :
	• Copiez le fichier Source 2 (Kickstart 1.3) et renommez-le kick34005.A500.
	• Copiez le fichier Source 5 (Kickstart 3.1 A1200) et renommez-le kick40068.A1200.

Dernière vérification

Retournez sur l'interface de votre lanceur, cliquez sur Scanner & Générer : le compteur devrait désormais afficher 5 BIOS détectés et tous vos jeux (Amiga, CD32, CDTV et WHDLoad) sont prêts à démarrer.
Si un jeu affiche encore une erreur spécifique au démarrage (comme un fichier .RTB manquant dans Devs\Kickstarts), indiquez-moi le message exact affiché à l'écran afin que je vous aide à le résoudre.
