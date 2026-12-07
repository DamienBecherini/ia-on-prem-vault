---
title: LoRA
description: "Méthode d'ajustement fin qui gèle les poids d'un modèle et n'entraîne que de petites matrices ajoutées : l'adaptateur obtenu pèse quelques centaines de Mo et l'ajustement tient sur une seule carte graphique."
aliases:
  - Low-Rank Adaptation
  - QLoRA
  - adaptateur LoRA
tags:
  - lexique
  - stack-logicielle
  - ajustement-fin
last_modified: "2026-12-07"
---

## 📝 Définition courte

**LoRA** (*Low-Rank Adaptation*) ajuste un modèle de langage sans toucher à ses poids : il entraîne de petites matrices ajoutées à chaque couche, réunies dans un **adaptateur** qu'on applique au modèle de base ou qu'on fusionne avec lui.

## 📖 Définition détaillée

Un ajustement complet modifie tous les paramètres du modèle et demande plusieurs fois sa taille en mémoire. LoRA gèle les poids d'origine et n'apprend qu'une correction de faible rang. Sur GPT-3 175B, ses auteurs divisent par 10 000 le nombre de paramètres entraînés et par 3 la mémoire GPU, sans latence supplémentaire à l'inférence une fois l'adaptateur fusionné[^1].

**QLoRA** applique la même méthode à un modèle de base chargé en 4 bits (format NF4) : ses auteurs ajustent un modèle de 65B sur une seule carte de 48 Go[^2].

LoRA apprend moins qu'un ajustement complet sur un domaine nouveau, mais oublie moins ce que le modèle savait faire[^3].

## 💡 Pourquoi c'est important en IA on-premise

LoRA rend l'ajustement fin accessible à une PME : un modèle de 27B s'ajuste en QLoRA sur une carte de 24 Go, et plusieurs adaptateurs peuvent partager un même modèle de base dans vLLM. Il sert à donner un ton, un format ou un vocabulaire, pas à faire connaître des documents (c'est le rôle du [[00-lexique/rag|RAG]]). Méthode, outils et règles : [[03-stack-logicielle/local-fine-tuning|Ajustement fin local]].

## ⚠️ Pièges fréquents

- Croire qu'un adaptateur apprend les faits d'un corpus : il apprend surtout une manière de répondre.
- Appliquer un adaptateur à un autre modèle de base que celui de l'entraînement : le résultat est imprévisible.
- Chercher l'instruction `ADAPTER` dans Ollama : elle n'est plus prise en charge, il faut fusionner l'adaptateur avant l'import.

## 🔗 Voir aussi

- [[03-stack-logicielle/local-fine-tuning|Ajustement fin local]]
- [[00-lexique/quantification|Quantification]]
- [[00-lexique/rag|RAG]]

[^1]: Hu et al., *LoRA: Low-Rank Adaptation of Large Language Models*, arXiv 2106.09685, lu le 2026-12-07. <https://arxiv.org/abs/2106.09685>
[^2]: Dettmers et al., *QLoRA: Efficient Finetuning of Quantized LLMs*, arXiv 2305.14314, lu le 2026-12-07. <https://arxiv.org/abs/2305.14314>
[^3]: Biderman et al., *LoRA Learns Less and Forgets Less*, arXiv 2405.09673, lu le 2026-12-07. <https://arxiv.org/abs/2405.09673>
