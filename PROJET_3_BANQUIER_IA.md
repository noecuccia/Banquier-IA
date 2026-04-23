# Projet 3 — Construire un Banquier IA avec Ollama

## Le contexte

Tu as décortiqué un Compte de Résultat. Tu as croisé le CR avec le bilan. Tu as donné un avis banquier à la main, calculé des SIG, produit une note d'analyse de junior analyste.

Maintenant, changement de dimension.

Tu vas construire un outil qui fait **en quelques secondes** ce que tu as mis une journée à faire sur RD Cannes. Tu vas prendre un CR et un bilan en entrée, calculer automatiquement tous les indicateurs financiers, et laisser un **LLM** rédiger l'avis du banquier — exactement comme Sigyn le fait pour ses clients.

Ce projet, c'est le pont entre la finance que tu maîtrises et la tech que tu commences à apprivoiser. À la fin, tu auras construit un vrai pipeline IA end-to-end : lecture de données → calcul → prompt → modèle → verdict. Ce n'est pas un exercice scolaire. C'est ce que font les équipes quand elles automatisent l'analyse crédit en banque ou en fonds.

**Le moteur de ton bot, c'est Ollama.** Ollama est un outil qui te permet de faire tourner des modèles de langage (LLM) en local sur ton PC, gratuitement, sans passer par une API payante comme OpenAI. Tu en as déjà vu la preuve : tu as fait tourner `llama3.2` et `qwen2.5:7b` sur ta machine. Tu as aussi découvert quelque chose de fondamental en faisant tes premiers tests — un LLM sans contexte dit n'importe quoi. Avec un bon prompt, il devient redoutable. **C'est la leçon centrale de ce projet.**

---

## Règles du jeu

1. **Tu peux utiliser Claude pour comprendre des concepts ou débloquer une erreur.** Tu ne peux pas lui demander d'écrire tes livrables `.md` à ta place, ni de concevoir tes prompts. Si je lis une phrase qui sonne ChatGPT dans tes livrables, c'est grillé.

2. **Tu dois pouvoir m'expliquer à l'oral tout ce que tu as écrit et tout ce que tu as codé.** Pas capable → tu n'as pas compris → tu recommences.

3. **Pas une ligne de code avant d'avoir fini les parties 0 à 3.** Le code est la récompense, pas le refuge. Si tu codes avant de comprendre l'architecture, tu construiras sur du sable.

4. **Commits propres**, minimum 1 par partie terminée. Format : `feat(partie-X): ...`. Pas de "update" ou "fix" sans contexte.

5. **Tu testes ton bot sur les vrais documents de RD Cannes.** Tu as déjà fait l'analyse à la main. Si ton bot dit l'inverse de ce que tu as conclu, tu dois savoir pourquoi — bug dans le code, mauvais prompt, ou hallucination du modèle. Tu es le juge, pas l'IA.

---

## Ce qu'est Ollama (et ce qu'il n'est pas)

Avant de coder, comprends l'outil que tu vas utiliser.

Un LLM (Large Language Model) c'est un modèle entraîné sur des milliards de textes pour prédire le prochain mot. ChatGPT, Claude, Gemini — ce sont tous des LLM. La différence : ils tournent sur les serveurs de leurs créateurs et tu paies à chaque appel.

Ollama, c'est différent. Ollama te permet de télécharger des modèles **open-source** (Llama, Qwen, Mistral...) et de les faire tourner **directement sur ton PC**. Aucun appel réseau, aucun abonnement, aucune clé API. Le modèle est chez toi.

Dans l'architecture de ton bot :
- **Ton code Python** lit le PDF, extrait les chiffres, calcule les ratios. C'est de la logique pure — pas d'IA là-dedans.
- **Ollama** reçoit ces chiffres via un prompt que tu construis, et rédige le verdict du banquier en prose.

Le LLM ne calcule rien. Il ne sait pas ce qu'est un EBE (tu l'as vu avec tes tests). C'est **toi** qui lui donnes les chiffres calculés, et c'est lui qui les met en mots. Si tu lui demandes de calculer — il hallucine. Si tu lui donnes les chiffres et que tu lui demandes de commenter — il est redoutable.

---

## Partie 0 — Comprendre les LLM avant de les utiliser (45 min)

Tu as déjà fait 2 expériences. Maintenant tu les formalises.

### Livrable : `00_comprendre_llm.md`

Réponds à ces questions dans tes mots, sans me sortir une définition Wikipedia :

1. **C'est quoi un LLM ?** Explique-moi comme si j'avais 15 ans. Pas de jargon.
2. **Quelle différence entre Ollama et ChatGPT ?** Sur 3 critères : coût, confidentialité, performance.
3. **Tu as testé EBE sur llama3.2 et qwen2.5:7b.** Décris exactement ce qui s'est passé et pourquoi. Qu'est-ce que ça t'apprend sur la manière d'utiliser un LLM ?
4. **C'est quoi une hallucination ?** Donne l'exemple exact que tu as vu avec qwen2.5:7b sur EBE, et explique pourquoi ça s'est produit.
5. **Pourquoi dans notre pipeline, c'est Python qui calcule les ratios et pas le LLM ?** Réponds en 3 lignes maximum — si tu ne sais pas répondre, relis la section "Ce qu'est Ollama" ci-dessus.

**Temps estimé : 45 min**

---

## Partie 1 — L'architecture du pipeline (1h)

Un bon développeur ne code jamais sans avoir dessiné ce qu'il construit. Un bon analyste non plus.

Tu vas schématiser le pipeline de ton bot de A à Z avant d'écrire la moindre ligne de code.

### Livrable : `01_architecture.md`

1. **Schéma du pipeline** — Représente en ASCII (ou décris étape par étape) le chemin complet d'une donnée dans ton bot :
   ```
   [PDF du CR + bilan] → ... → [Verdict du banquier affiché]
   ```
   Chaque étape doit être nommée, et tu dois dire **qui fait quoi** : Python ou Ollama.

2. **Découpe en fonctions** — Liste les fonctions Python que tu penses devoir créer. Pour chacune, écris : son nom, ce qu'elle reçoit en entrée, ce qu'elle retourne. Pas de code. Juste la logique.

3. **Qu'est-ce que tu délègues au LLM ?** Liste précisément les tâches que tu confies à Ollama, et celles que tu gardes dans ton code Python. Justifie chaque choix.

4. **Risques identifiés** — Quelles sont les 3 choses qui pourraient mal se passer dans ce pipeline ? Pour chaque risque, dis ce que tu ferais pour le détecter ou le contourner.

**Temps estimé : 1h**

---

## Partie 2 — Le prompt design (2 à 3h)

C'est la partie la plus difficile. Et la plus importante.

Un bon prompt pour un banquier IA, c'est pas *"analyse ce CR"*. C'est une instruction précise, avec un rôle, un contexte, des données structurées, et des contraintes claires. Tu vas le concevoir toi-même — pas ChatGPT, pas Claude.

Avant d'écrire quoi que ce soit, relis tes expériences du test EBE. Ce qui a marché, c'est quand tu as fourni : **le domaine**, **la définition**, et **la question précise**. Garde ça en tête.

### Livrable : `02_prompt_design.md`

1. **Le rôle du banquier** — Qui est le LLM dans ce scénario ? Quelle banque, quel poste, quel niveau d'expérience ? Sois précis. Un LLM répond différemment si on lui dit *"tu es un analyste crédit chez BNP Paribas avec 10 ans d'expérience dans le financement des TPE"* versus *"tu es un banquier"*.

2. **Les données que tu vas injecter** — Quels chiffres vas-tu passer au LLM ? Liste-les avec leurs noms exacts (EBE, CA, résultat net, FR, BFR, TN, DSO, DPO, gearing...). Pour chaque ratio, écris en une phrase ce que tu veux que le LLM en fasse.

3. **Les contraintes du verdict** — Qu'est-ce que le verdict du banquier doit contenir obligatoirement ? Qu'est-ce qu'il ne doit JAMAIS faire (exemple : donner un taux d'intérêt précis, inventer des chiffres non fournis, conseiller d'acheter des actions) ?

4. **Ton prompt système — Version 1** (écrit à la main, en français)
   ```
   [Ton prompt système complet ici]
   ```

5. **Ton prompt utilisateur — Version 1** (avec les variables à injecter)
   ```
   [Ton template de prompt utilisateur ici, avec des {placeholders} pour les données]
   ```

6. **Test en terminal** — Lance `ollama run qwen2.5:7b`, copie-colle ton prompt avec les **vraies données de RD Cannes 2024**, et colle ici la réponse brute du modèle.

7. **Critique du résultat** — Ce que le modèle a bien fait. Ce qu'il a raté ou inventé. Ce que tu vas modifier dans le prompt pour la v2.

**Temps estimé : 2 à 3h**

---

## Partie 3 — Le code (4 à 6h)

Tu as l'architecture. Tu as le prompt. Tu codes.

### Livrables : `banquier_ia.py` + `app.py` + `requirements.txt`

Le script `banquier_ia.py` doit faire exactement ce que tu as décrit dans `01_architecture.md`. Il prend les données financières en entrée, calcule les ratios, construit le prompt, appelle Ollama, et retourne le verdict.

**Contraintes techniques obligatoires :**

1. **Lecture du PDF** — Utilise `pdfplumber` pour extraire le texte du CR et du bilan. Tu vas vite réaliser que les PDF financiers sont souvent mal structurés. C'est le vrai défi technique de la partie.

2. **Calcul des indicateurs** — Une fonction par indicateur. Minimum requis :
   - SIG : VA, EBE, Résultat d'exploitation, Résultat net
   - Ratios de structure : FR, BFR, TN
   - Ratios d'analyste : DSO, DPO, Gearing, Dette nette / EBE, Autonomie financière
   - Chaque fonction a une docstring **dans tes mots** qui explique à quoi elle sert

3. **Construction du prompt** — Une fonction `build_prompt(donnees)` qui prend un dictionnaire de données et retourne le prompt complet (système + utilisateur). Pas de prompt écrit en dur dans le code.

4. **Appel à Ollama** — Utilise la bibliothèque Python `ollama`. L'appel se fait en quelques lignes. Tu gères le cas où Ollama n'est pas lancé (message d'erreur clair, pas un crash silencieux).

5. **Interface Streamlit** (`app.py`) — L'utilisateur peut :
   - Uploader un PDF de CR et un PDF de bilan
   - Cliquer sur "Analyser"
   - Voir les ratios calculés affichés clairement
   - Lire le verdict du banquier généré par le LLM
   - Voir un verdict final `🟢 Prêt accordé` / `🟡 Accordé sous conditions` / `🔴 Prêt refusé`

6. **`requirements.txt`** — Encodé en UTF-8 (pas UTF-16 — souviens-toi de l'erreur projet 2).

**Contraintes qualité :**
- Pas de bloc monolithique de 200 lignes. Une fonction = une responsabilité.
- Noms de variables en français ou en anglais, mais cohérent sur tout le fichier.
- Si une ligne de code t'a pris plus de 20 min à comprendre, tu mets un commentaire d'une ligne qui explique pourquoi — pas ce que ça fait.

**Temps estimé : 4 à 6h**

---

## Partie 4 — Le test réel sur RD Cannes (1h)

Tu vas passer les vrais PDF de RD Cannes dans ton bot.

### Livrable : `04_test_rd_cannes.md`

1. **Les ratios calculés par le bot** — Sont-ils identiques à ceux que tu as calculés à la main en Projet 1 et Projet 2 ? Si une différence, explique pourquoi.

2. **Le verdict du bot** — Colle ici le verdict brut généré par Ollama.

3. **Comparaison avec ton jugement** — En Projet 2, tu avais conclu quelque chose sur le prêt 100k€. Le bot est-il d'accord ? Là où il diverge, qui a raison et pourquoi ?

4. **Les hallucinations détectées** — Le bot a-t-il inventé un chiffre, une norme, ou une affirmation non fondée sur les données que tu lui as passées ? Note chaque cas et explique comment tu le détectes.

5. **Ce que tu modifierais dans le prompt** — Suite à ce test, écris la v2 de ton prompt dans `02_prompt_design.md`.

**Temps estimé : 1h**

---

## Partie 5 — Rétrospective (30 min)

### Livrable : `LEARNINGS.md`

Phrases complètes. Pas de bullets télégraphiques.

1. Qu'est-ce que ce projet t'a appris que les Projets 1 et 2 ne t'ont pas appris ?
2. C'est quoi la différence entre "utiliser un LLM" et "bien utiliser un LLM" ? Donne un exemple tiré de ce projet.
3. Si tu devais expliquer à un pote en finance pourquoi le prompt design est un vrai métier, tu dirais quoi ?
4. Qu'est-ce qui t'a le plus surpris dans la réponse du bot comparée à ton analyse manuelle ?
5. Maintenant que tu as construit ce pipeline, tu vois mieux comment Sigyn est construite ? Décris ce que tu imagines de leur architecture en 5 lignes.

---

## Récap des livrables

| Fichier | Contenu | Code ? |
|---|---|---|
| `00_comprendre_llm.md` | LLM, Ollama, hallucinations | Non |
| `01_architecture.md` | Pipeline + découpe en fonctions | Non |
| `02_prompt_design.md` | Prompts v1 + v2, tests, critique | Non |
| `banquier_ia.py` | Script principal | Oui |
| `app.py` | Interface Streamlit | Oui |
| `requirements.txt` | Dépendances, UTF-8 | Oui |
| `04_test_rd_cannes.md` | Test sur vrais documents + comparaison | Non |
| `LEARNINGS.md` | Rétrospective | Non |

Tout dans le repo `banquier-ia`, commits propres.

---

## Le test final

Quand tu m'envoies le projet terminé, je vais faire deux choses.

D'abord, je vais uploader un **nouveau CR et un nouveau bilan** que tu n'as jamais vus dans ton bot. Je regarde si ça tourne, si les ratios sont corrects, et si le verdict tient la route.

Ensuite je t'appelle et je te pose 3 questions au hasard. Exemples :

- Ton bot donne un EBE de 42 500€. Mais le PDF était mal formaté et la ligne "Charges externes" a été mal lue. Comment tu détectes ce bug ?
- Pourquoi tu as choisi qwen2.5:7b plutôt que llama3.2 pour le verdict final ?
- Le modèle a dit que le gearing était "excellent". Mais le gearing que tu lui as passé était 2.8, ce qui est élevé. Il a halluciné ou c'est ton prompt qui est mal rédigé ?
- Montre-moi la fonction qui calcule le BFR. Explique-moi chaque ligne.
- Si demain tu veux faire la même chose mais sur 50 entreprises en même temps, qu'est-ce qui change dans ton architecture ?

Si 2/3 passent, validé.

---

Tu as analysé un salon de coiffure à la main. Tu vas maintenant automatiser cette analyse avec de l'IA. C'est exactement ce que font les équipes de Sigyn — sauf qu'ils le font sur des milliers d'entreprises.

À toi de jouer.
