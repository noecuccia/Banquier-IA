# 00 — Comprendre les LLM avant de les utiliser

---

## 1. C'est quoi un LLM ?

Un LLM (Large Language Model) est un modele qui est capable comprendre et de générer des textes. Il est entrainé sur des milliards de textes, la prédiction du mot suivant, etc...

---

## 2. Quelle différence entre Ollama et ChatGPT ?


| Critère         | ChatGPT | Ollama |
| --------------- | ------- | ------ |
| Coût            | Gratuit mais limité        | Gratuit et illimité pour le local, mais le cloud Ollama est payant à l'usage      |
| Confidentialité | Partielle car OpenAI utilise les chats pour entrainer ses IA        | Complète       |
| Performance     | ChatGPT (GPT-4 etc.) est globalement plus puissant qu'un petit modèle local         |  sur le cloud Ollama avec de gros modèles (70B+) on se rapproche       |


---

## 3. Ce qui s'est passé pendant tes tests EBE

> Décris exactement ce qui s'est passé avec llama3.2 et qwen2.5:7b, et ce que ça t'apprend.

### llama3.2 — sans contexte

Ollama ne connaissait pas l'EBE et donc dit qu'il ne pouvait pas donner de définition sur des termes impliquant la sexualité mineure. (Hallucination)

### llama3.2 — avec contexte

Il a reussi à donner cette réponse : L'EBE (Excédent Brut d'Exploitation) est le montant de plus-values économiques générées par une entreprise sur un
an, calculé à partir des revenus brut et des coûts réels de production. Il représente la marge bénéficiaire réelle
d'une entreprise et est essentiel pour évaluer sa performance financière et sa rentabilité. Ce qui est une bonne définition de l'EBE.

### qwen2.5:7b — sans contexte

Hallucination complete il à carrement inventer des termes, il a dit que l'EBE etait généralement un acronyme anglais qui peut avoir plusieurs significations, mais dans le contexte courant, il peut faire référence à Executable and Linkable Format Base Entry

### qwen2.5:7b — avec contexte

Il a donné un définition encore pire car il a inventé que l'EBE etait : Entrepôt de Billets Électroniques qui est un système informatique utilisé en France dans le domaine financier pour stocker et gérer les billets électroniques. (hallucination encore pire qu'avant)

### Ce que ça m'apprend sur la manière d'utiliser un LLM

Ce que je peux retenir c'est que la capacité d'un model ne veut pas dire qu'il est meilleur car tout ces qui importe c'est la qualité du prompt.

---

## 4. C'est quoi une hallucination ?

Une hallucination c'est quand une IA donne donne un résultat completement à coter de la plaque de ce qui etait attendu, pour l'exemple du qwen2.5:7b, le model à affirmer que la definition de l'EBE etait : Un EBE (Entrepôt de Billets Électroniques) est un système informatique utilisé en France dans le domaine financier pour stocker et gérer les billets électroniques. Il permet l'émission, la gestion et le suivi des opérations financières liées aux titres sécurisés électroniquement. 

---

## 5. Pourquoi Python calcule les ratios et pas le LLM ?

Car python est bien meilleur que le LLM en terme de calcul alors que le LLM est largement supérieur à python pour parler et comprendre le language humain.