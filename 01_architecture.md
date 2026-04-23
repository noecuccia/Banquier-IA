# 01 — Architecture du pipeline

> À remplir avec TES mots. Pas de copié-collé. Tu dois pouvoir expliquer chaque réponse à l'oral.

---

## 1. Schéma du pipeline

Tout d'abord le programme python analysera les documents recu (CR + bilan) puis ensuite il calculera en premier les SIGs et ensuite grâce aux SIGs il pourra ensuite calculer les ratios. Avec ces chiffres il pourra transferer au LLM les chiffres qui fera ensuite la conclusion banquier.

> Représente le chemin complet d'une donnée dans ton bot, de l'entrée à la sortie.
> Qui fait quoi à chaque étape : Python ou Ollama ?

```
[PDF du CR + bilan]
        ↓
[Analyse des docs] (python)
        ↓
[Calcul des SIGs] (python)
        ↓
[Calcul des ratios] (python)
        ↓
[Transfere des données] (python -> Ollama)
        ↓
[Lecture des données] (Ollama)
        ↓
[Verdict du banquier affiché] (Ollama)
```

---

## 2. Découpe en fonctions

> Liste les fonctions Python que tu penses devoir créer.
> Pour chacune : son nom, ce qu'elle reçoit en entrée, ce qu'elle retourne.
> Pas de code. Juste la logique.


| Fonction | Entrée | Sortie |
| -------- | ------ | ------ |
|          |        |        |
|          |        |        |
|          |        |        |
|          |        |        |
|          |        |        |


---

## 3. Ce que tu délègues à Ollama vs ce que tu gardes dans Python

> Pour chaque tâche, dis qui s'en occupe et pourquoi.


| Tâche                          | Python ou Ollama ? | Pourquoi |
| ------------------------------ | ------------------ | -------- |
| Lire le PDF                    |                    |          |
| Extraire les chiffres          |                    |          |
| Calculer l'EBE                 |                    |          |
| Calculer le FR, BFR, TN        |                    |          |
| Calculer le DSO, DPO           |                    |          |
| Rédiger l'avis banquier        |                    |          |
| Décider si le prêt est accordé |                    |          |


---

## 4. Les 3 risques du pipeline

> Quelles sont les 3 choses qui pourraient mal se passer ?
> Pour chaque risque, dis comment tu le détecterais ou le contournerais.

### Risque 1

### Risque 2

### Risque 3

