## Prérequis
Un compte GitHub et Git installé sur le PC.

## 1. Configurer Git (une seule fois)
Ces commandes indiquent l'auteur des commits.
```bash
git config --global user.name "Prénom Nom"
git config --global user.email "adresse@exemple.com"
```

## 2. Créer le dépôt sur GitHub
1. Se connecter sur github.com.
2. Cliquer sur **+** puis **New repository**.
3. Donner un nom, par exemple `mon-projet`.
4. Choisir **Public** et activer l'ajout d'un README.
5. Cliquer sur **Create repository**.

## 3. Relier le dépôt au PC
1. Sur la page du dépôt, cliquer sur **Code** et copier l'adresse HTTPS.
2. Dans un terminal, cloner le dépôt puis entrer dedans :
```bash
git clone https://github.com/UTILISATEUR/mon-projet.git
cd mon-projet
```
Résultat : un dossier `mon-projet` apparaît avec le README.

## 4. Publier les premiers fichiers
1. Ajouter ou modifier un fichier dans le dossier.
2. Exécuter :
```bash
git status
git add .
git commit -m "Ajout des premiers fichiers"
git push
```
3. Si GitHub demande une connexion, la valider dans le navigateur.

## Vérification
Actualiser la page du dépôt : les fichiers et le message du commit s'affichent.