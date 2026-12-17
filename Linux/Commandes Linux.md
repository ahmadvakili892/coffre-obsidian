## Se déplacer
- `pwd` : affiche le dossier actuel. Exemple : `pwd`
- `ls [dossier]` : liste le contenu. Exemple : `ls -l Chateau`
- `cd [dossier]` : change de dossier. Exemple : `cd Chateau/Cave`

## Gérer les fichiers
- `mkdir dossier` : crée un dossier. Exemple : `mkdir -p Hutte/Coffre`
- `cp source destination` : copie. Exemple : `cp notes.txt sauvegarde.txt`
- `mv source destination` : déplace ou renomme. Exemple : `mv notes.txt cours.txt`
- `rm fichier` : supprime définitivement. Exemple : `rm araignee_1`

## Lire, chercher, droits
- `cat fichier` : affiche le contenu. Exemple : `cat cours.txt`
- `grep "motif" fichier` : cherche un texte. Exemple : `grep -i "linux" cours.txt`
- `chmod droits fichier` : modifie les droits. Exemple : `chmod u+x script.sh`

Voir aussi [[Commandes Git]]