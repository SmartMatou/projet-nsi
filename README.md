# Projet NSI

# 🔄 Workflow Git : Récupérer, modifier et envoyer

Ce guide résume les étapes essentielles pour travailler proprement sur un dépôt GitHub sans perdre de modifications.

---

## 1. Récupérer la dernière version (avant de coder)

Toujours synchroniser son dossier local avec GitHub avant de commencer.

```bash
git pull origin main
```

---

## 2. Vérifier l'état des fichiers (pendant ou après le code)

Permet de voir quels fichiers ont été modifiés, ajoutés ou supprimés localement.

```bash
git status
```

---

## 3. Préparer les modifications

Sélectionner les fichiers que tu souhaites envoyer sur le dépôt GitHub commun, après les avoir modifiés sur ton ordinateur.

- **Pour un fichier précis :**

  ```bash
  git add nom_du_fichier.ext
  ```

- **Pour tous les fichiers modifiés :**

  ```bash
  git add .
  ```

---

## 4. Sauvegarder les modifications (Commit)

Enregistrer tes modifications avec un message court et clair décrivant ce que tu as modifié ou ajouté.

**Important :** ajouter obligatoirement ton prénom dans le message pour identifier l'auteur des modifications.

```bash
git commit -m "Description courte de la modification - Prénom"
```

---

## 5. Envoyer sur GitHub (Push)

Mettre en ligne tes commits locaux sur le dépôt commun.

```bash
git push origin main
```

---

## ⚡ Résumé rapide (la routine quotidienne)

```bash
git pull origin main        # 1. Je récupère la dernière version

# ... Je modifie mon code ...

git add .                   # 2. Je prépare les modifications
git commit -m "Modification - Prénom" # 3. Je sauvegarde
git push origin main        # 4. J'envoie sur GitHub
```

---

**À retenir :** toujours faire un `git pull` avant de commencer à coder et un `git push` après avoir terminé pour garder le dépôt commun à jour.

yeah