### ## créer un snapshot du code en cours
git commit -m "commentaire du commit"
git pull origin : récupère l'ntégralité des branches du repo distant

### ## afficher les modification apportées
git diff

### ## créer une branche
git checkout -b

### ## delete branch locally
git branch -d localBranchName

### ## delete branch remotely
git push origin --delete remoteBranchName

### ## Cmder
* cd `projet_name`
* git init
* git remote add origin `url master repo git`
* git clone `<url du projet ou repo github>` `<dossier local>` (pas besoin de git init)
* git checkout `<branche>`

- modifications des fichiers :

*  git add `.` (plusieurs fichiers) ou git add `<fichier>` (tracker le fichier)
* git commit -m `"commentaire du commit"`
* git push origin `<ma_branche>`

Sur GitHub :
- pull request :
- base : dev
- compare : ma_branche
- create pull request
- check si modif ok
- merge pull request : un commit
- Squash and merge : plusieurs commit  + confirm

dev -> master : MEP (mise en prod) <fichiers>

git reset-hard : annule le dernier commit

Le README.MD (Présentation du projet sur GitHub) : (langage markdown)
Pas de symbole pour le texte / commentaire
code bloc (ALTGR + 7)
https://guides.github.com/pdfs/markdown-cheatsheet-online.pdf




