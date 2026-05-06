# Pattern — Une PR = une intention

**Règle** : une branche / une PR ne mélange jamais 2 sujets non-liés. Si c'est arrivé en local avant push, on split avant de pousser.

## Pourquoi

- Review plus rapide pour le futur Alex / autre contributeur.
- Revert chirurgical possible si une partie casse.
- Squash-merge donne un message d'historique propre.
- Évite les PR à 30 fichiers où personne ne suit le fil.

## Détecter la situation

Symptôme : `git log --oneline branche..main` montre des commits sur des sujets sans rapport, ou `git diff main...HEAD --stat` montre des dossiers indépendants modifiés.

## Recette de split (avant push)

```bash
# Sur la branche mélangée, avec tous les commits en local non-poussés
git log --oneline main..HEAD     # repère les commits par sujet

# 1. Sauvegarde
git checkout -b backup/avant-split

# 2. Reset à main, on repart propre
git checkout - && git reset --hard main

# 3. Cherry-pick par sujet
git checkout -b feat/sujet-A
git cherry-pick <sha-A1> <sha-A2>
git push -u origin feat/sujet-A

git checkout main
git checkout -b feat/sujet-B
git cherry-pick <sha-B1>
git push -u origin feat/sujet-B
```

## Recette de split (après push, mais pas encore mergé)

Plus délicat. Force-push autorisé sur la branche perso (jamais sur main) :

```bash
git checkout backup/avant-split  # si tu l'as fait
# ou git reset au commit avant le mélange
git push --force-with-lease origin feat/sujet-mixte
```

Et créer la 2ème PR depuis une nouvelle branche.

## Si déjà mergé

Trop tard pour split, mais leçon pour la prochaine. Documente dans `tasks/lessons.md`.

## Référence

L060 Phield (rebase --onto post-squash-merge) et L061 (codemod from-scratch plus rapide que rebase manuel) : parfois la solution la plus simple est de jeter la branche et recommencer.
