# App_web_escapegame

# Fréquences — version HTML

Cette version ne nécessite ni Python ni pygame. Elle fonctionne hors connexion dans Chrome, Edge ou Firefox.

## Lancer le jeu
    1 - Télécharger ou décompresser le dossier.
    2 - Double-cliquer sur index.html.
    3 - Cliquer sur un bouton numérique ou utiliser les touches 0 à 9.
    4 - Le navigateur peut demander l'autorisation de jouer du son : cliquer une première fois dans la page.

## Ajouter ses sons

Ouvrir le panneau du maître du jeu avec le bouton F12 — maître du jeu ou la touche F12. Choisir un fichier audio pour chaque touche. Les fichiers importés sont utilisés immédiatement, sans être envoyés sur Internet.

Si aucun son n'est importé, le jeu utilise des tonalités générées par le navigateur. Pour une version distribuée avec des sons prédéfinis, on peut aussi modifier la fonction playSound dans index.html et placer les fichiers dans un dossier sounds/, mais l'import par le panneau est la méthode la plus simple.

Conseils : utiliser des fichiers WAV ou MP3 courts, libres de droits, avec un volume normalisé. Éviter les extraits de mèmes protégés si l'épreuve est diffusée publiquement.

## Commandes

    Entrée : valider la réponse ;
    Retour arrière : effacer un chiffre ;
    R : rejouer la séquence ; à l'épreuve 2, seul le dernier son est rejoué après la première écoute ;
    F12 : afficher ou cacher le panneau maître du jeu ;
    S : démarrer ou reprendre dans le panneau maître ;
    P : pause ;
    N : réinitialiser ;
    I : afficher l'indice.

Le jeu comporte trois épreuves, un compte à rebours de 10 minutes, une pénalité de 30 secondes par erreur, trois tentatives maximum par épreuve, les indices et le code final.

## Modifier les réponses

Les réponses sont dans le début du script index.html, dans le tableau stages :
answer:'274'

Le code final est défini par :
finalCode:'7392'

Ne laissez pas les réponses de démonstration visibles aux joueurs pendant la recette.
