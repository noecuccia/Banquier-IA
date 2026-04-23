# Contexte du projet — banquier-ia

## Qui je suis
- Débutant en Python, autodidacte, déterminé
- J'ai déjà fait : SnP500v1 (Python/Git/GitHub/Streamlit), Projet 1 CR RD Cannes, Projet 2 Bilan RD Cannes
- Je connais : SIG, EBE, FR, BFR, TN, DSO, DPO, Gearing — je les ai calculés à la main
- Mon objectif long terme : travailler dans la finance
- J'apprends vite mais j'ai besoin d'explications simples et concrètes

## Comment m'aider efficacement
- Toujours expliquer le POURQUOI avant le COMMENT
- Décomposer chaque tâche en étapes petites et claires
- Ne jamais supposer que je connais un terme technique — code ou finance avancée
- Privilégier la lisibilité du code sur la performance
- Si je demande "c'est quoi X", répondre en 2-3 lignes max avec un exemple concret

## Le projet
Construire un **Banquier IA** : le bot lit un CR + bilan (PDF), calcule automatiquement les SIG et ratios, puis utilise **Ollama** (LLM local) pour générer un avis banquier structuré.

Challenge posé par Edouard (Sigyn Labs).

### Stack
- Python + venv
- `pdfplumber` pour lire les PDF
- `ollama` (bibliothèque Python) pour appeler le LLM local
- `streamlit` pour l'interface
- Modèle : `qwen2.5:7b` (déjà installé via Ollama)
- Git / GitHub

### Règles importantes
- Je rédige TOUS les livrables `.md` avec MES mots
- Pas de code avant d'avoir fini les parties 0 à 3
- Commit minimum 1 fois par partie terminée
- Le LLM ne calcule RIEN — Python s'occupe des chiffres, Ollama s'occupe du texte

## Ce que Claude PEUT faire ici
- Expliquer un concept LLM, prompt engineering, ou code
- Débloquer une erreur Python ou un problème de parsing PDF
- Vérifier si la logique d'une fonction est correcte
- Expliquer pourquoi un prompt ne donne pas le résultat attendu

## Ce que Claude NE DOIT PAS faire
- Écrire mes livrables `.md` à ma place
- Concevoir mes prompts à ma place (c'est le cœur du projet)
- Écrire mes fonctions Python à ma place sans que j'aie essayé
- Répondre aux questions du projet à ma place
