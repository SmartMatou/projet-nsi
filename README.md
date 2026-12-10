# **projet-nsi**



\# 🔄 Workflow Git : Récupérer, Modifier et Envoyer



Ce guide résume les étapes essentielles pour travailler proprement sur un dépôt GitHub sans perdre de modifications.



---



\## 1. Récupérer la dernière version (Avant de coder)

Toujours synchroniser son dossier local avec GitHub avant de commencer.



```bash

git pull

```


c
---



\## 2. Vérifier l'état des fichiers (Pendant ou après le code)

Permet de voir quels fichiers ont été modifiés, ajoutés ou supprimés sur le GitHub commun.



```bash

git status

```



---



\## 3. Préparer les modifications

Sélectionne les fichiers que tu souhaites envoyer, après les avoir modifié sur ton ordi, sur le GitHub commun.



\* \*\*Pour un fichier précis :\*\*

&nbsp; ```bash

&nbsp; git add nom\_du\_fichier.ext

&nbsp; ```

\* \*\*Pour tous les fichiers modifiés :\*\*

&nbsp; ```bash

&nbsp; git add .

&nbsp; ```



---



\## 4. Sauvegarder les fichiers modifiés 

Enregistre tes modifications et surtout fait un message court et clair décrivant ce que tu as modifié/ajouté, avec obligatoirement ton prénom pour savoir qui a modifié/ajouté un fichier.



```bash

git commit -m "Description courte de la modification/ajout - Prénom"

```



---



\## 5. Envoyer sur GitHub (Push)

Met en ligne tes commits locaux sur le dépôt commun.



```bash

git push origin main

```



---



\## ⚡ Résumé rapide (La routine quotidienne)



```bash

git pull origin main        # 1. Je récupère

\# ... tu modifies ton code ...

git add .                   # 2. Je prépare tout

git commit -m "Mon message" # 3. Je sauvegarde

git push origin main        # 4. J'envoie

```



