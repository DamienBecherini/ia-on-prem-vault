---
title: "🧪 Évaluer un modèle local"
description: Protocole pratique pour comparer des LLM locaux sur la qualité, la factualité, les hallucinations, le RAG, le code-editing et les performances.
sidebar:
  order: 2
last_modified: "2026-12-07"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

Choisir un modèle local ne consiste pas à prendre le premier nom en haut d'un leaderboard. Un modèle peut être excellent en mathématiques, médiocre en français métier, rapide mais halluciné, ou très bon en RAG mais dangereux pour modifier un dépôt.

> [!warning] Règle de base
> N'évaluez jamais un modèle "en général". Évaluez-le sur **votre tâche**, **vos documents**, **votre matériel** et **vos seuils d'acceptation**.

---

## Les trois niveaux d'évaluation

### 1. Les benchmarks publics

Les benchmarks publics donnent une première orientation, mais leur valeur prédictive pour un usage en entreprise est **sévèrement limitée en 2026**.

> [!warning] Le problème de la contamination
> Les grands benchmarks statiques — MMLU, HumanEval, MATH — sont aujourd'hui considérés comme **saturés et potentiellement contaminés** : leurs données de test ont, pour partie, fuité dans les corpus d'entraînement des modèles récents. Comparer Qwen3.8 et Muse Glimmer sur MMLU ne dit presque rien sur leur comportement réel dans votre contexte métier. Un modèle peut atteindre 90 % sur MMLU et produire des hallucinations dangereuses sur vos documents internes.

Les benchmarks restent utiles pour **trier grossièrement** les familles de modèles, ou pour vérifier des capacités très ciblées (raisonnement formel, code syntaxiquement correct). Pour cela, préférez les tests à **domaine spécifique** et les évaluations sur données réelles (SWE-bench pour le code, par exemple, car il mesure sur de vraies issues GitHub, pas sur des exercices mémorisables).

| Famille | Exemples | Utilité réelle | Limites |
| :-- | :-- | :-- | :-- |
| Connaissances générales | MMLU, MMLU-Pro, GPQA Diamond | tri grossier entre familles | MMLU saturé et contaminé ; MMLU-Pro et GPQA discriminent encore (T4 2026) mais ne prédisent pas le métier |
| Calcul / raisonnement | GSM8K, MATH | vérifier la logique formelle | peu représentatif des tâches prose |
| Instruction following | IFEval, MT-Bench | qualité conversationnelle | résultats variables selon langue |
| Factualité | TruthfulQA, FActScore, HaluEval | résistance aux fausses croyances | mesure la factualité générale, pas votre domaine |
| Code | HumanEval, MBPP, SWE-bench Pro, Terminal-Bench | capacités de génération/édition | SWE-bench Verified est saturé depuis 2026 ; préférer SWE-bench Pro V2[^7] |
| Évaluation holistique | HELM | profil multi-métriques | utile en complément, pas en remplacement du test métier |

HELM rappelle qu'un modèle n'est pas seulement "bon" ou "mauvais" : il a un profil — exactitude, robustesse, calibration, biais, toxicité, efficacité[^1]. Mais même un profil HELM favorable ne garantit rien sur vos données.

Les indices composites changent de méthodologie sans renommer le site : l'Intelligence Index d'Artificial Analysis est passé en v4.3 le 7 septembre 2026 (Terminal-Bench 2.1 → 4.0, τ³-Banking remplacé par AutomationBench-AA, 45 % de tâches privées) ; deux scores pris avant et après ne sont pas comparables. Notez toujours la version de l'indice à côté du score[^8].

> [!note] Ce que dit vraiment un leaderboard
> Il dit comment le modèle s'en sort sur des questions choisies par ses auteurs, dans une langue souvent anglophone, avec un format de réponse normalisé. Il ne dit rien sur vos documents internes, votre langue cible, vos exigences de citation, votre format de sortie ni votre budget VRAM.
>
> **La seule évaluation valable pour un déploiement PME/entreprise est un golden dataset constitué sur vos propres cas d'usage.**

### 2. Votre banc d'essai métier

La vraie comparaison commence avec un **golden dataset** : un petit jeu de questions représentatives, validé par un humain compétent.

Un bon jeu de test contient :

- 20 à 50 questions simples, où la réponse attendue est claire ;
- 20 à 50 questions difficiles, ambiguës ou pièges ;
- 10 à 20 cas "ne pas répondre" : absence d'information, demande hors périmètre, conflit entre sources ;
- quelques questions longues qui testent la fenêtre de contexte et le [[00-lexique/kv-cache|KV Cache]] ;
- des formats de sortie obligatoires : JSON, tableau, résumé court, citation de source.

Pour chaque question, stockez :

| Champ | Exemple |
| :-- | :-- |
| `question` | "Quelle est la procédure de validation d'une PR agent ?" |
| `source_attendue` | chemin du document ou extrait de référence |
| `réponse_attendue` | réponse courte ou critères de correction |
| `risque` | faible, moyen, critique |
| `type` | RAG, raisonnement, synthèse, extraction, refus |

### 3. La validation humaine

Les scores automatiques accélèrent le tri, mais la décision finale doit rester humaine pour les usages critiques.

> [!tip] Bon protocole
> Faites noter les réponses en aveugle : le relecteur ne sait pas quel modèle a répondu. Sinon, la marque du modèle influence vite le jugement.

---

## Quels KPI mesurer ?

### Qualité de réponse

| KPI | Question |
| :-- | :-- |
| Exactitude | La réponse est-elle correcte ? |
| Complétude | Couvre-t-elle les éléments essentiels ? |
| Cohérence | Se contredit-elle entre deux paragraphes ou deux tours ? |
| Respect de consigne | Suit-elle le format demandé ? |
| Refus approprié | Sait-elle dire "je ne sais pas" quand la source manque ? |

### Hallucinations et factualité

TruthfulQA teste la capacité d'un modèle à éviter des réponses fausses mais plausibles, souvent apprises en imitant des textes humains[^2]. FActScore va plus loin sur les textes longs : il découpe la réponse en faits atomiques et vérifie quelle proportion est supportée par une source fiable[^3].

Pour un guide interne, le KPI le plus utile est souvent :

$$\text{Taux d'hallucination critique} = \frac{\text{réponses fausses dangereuses}}{\text{réponses totales}}$$

Une hallucination critique n'est pas juste une erreur : c'est une réponse qui pourrait déclencher une mauvaise décision métier.

### RAG

Pour une architecture [[00-lexique/rag|RAG]], il faut séparer le problème en deux :

| Composant | KPI |
| :-- | :-- |
| Retrieval | context precision, context recall, taux de source correcte en top-k |
| Génération | faithfulness, answer relevancy, citation correcte |

RAGAS propose justement d'évaluer la fidélité de la réponse au contexte, la pertinence de la réponse et la qualité du contexte récupéré, sans toujours exiger une réponse humaine de référence[^4].

### Code et agents

Pour un agent custodien ou un outil de code en ligne de commande (OpenCode, Goose, Codex CLI, OpenHands ou un harnais ACP), les benchmarks de complétion ne suffisent pas. Il faut tester l'édition réelle :

- le patch compile-t-il ?
- les tests passent-ils ?
- le diff est-il minimal ?
- le modèle respecte-t-il les fichiers autorisés ?
- casse-t-il le Markdown, les frontmatter YAML ou les wikilinks ?
- boucle-t-il sur la même correction ?

SWE-bench mesure cette capacité à partir de vraies issues GitHub : le modèle doit produire un patch et les tests du dépôt servent d'arbitre[^5]. Utilisez la variante **Pro V2** (Scale, septembre 2026) : la variante Verified est saturée (97 % au sommet), pas seulement contaminée, et n'est plus exécutée par les évaluateurs indépendants[^7]. C'est beaucoup plus proche d'un agent de maintenance qu'un simple benchmark de génération de fonction.

### Performance locale

Même si ce chapitre parle surtout de qualité, il faut toujours mesurer :

- [[00-lexique/ttft|TTFT]] ;
- [[00-lexique/tokens-per-second|tokens/s]] ;
- VRAM utilisée au repos et sous charge ;
- consommation du [[00-lexique/kv-cache|KV Cache]] ;
- débit à la profondeur de contexte réelle de l'usage, pas seulement à contexte vide (voir [[01-fondations/kv-cache-and-context|💾 KV Cache & Contexte]]) ;
- débit avec 1, 5, 20 utilisateurs simultanés ;
- stabilité après 1 heure de charge.

---

## Utiliser une IA comme juge ?

Oui, mais avec prudence.

Le modèle juge (*LLM-as-a-judge*) est utile pour pré-trier beaucoup de réponses ouvertes. Les travaux autour de MT-Bench et Chatbot Arena montrent qu'un juge fort peut approcher l'accord humain sur des préférences conversationnelles, mais avec des biais documentés : position de la réponse, verbosité, préférence pour sa propre famille de modèles[^6].

> [!warning] Ne pas déléguer le verdict final
> Un LLM juge peut aider à scorer, expliquer, trier et détecter des incohérences. Il ne remplace pas une validation humaine sur les cas critiques.

Bonnes pratiques :

1. Utiliser une grille explicite : exactitude, source, format, concision, risque.
2. Demander une justification courte, pas seulement une note.
3. Comparer en double aveugle : modèle A/B anonymisés.
4. Inverser l'ordre des réponses pour détecter le biais de position.
5. Ne pas utiliser le même modèle comme candidat et comme juge.
6. Faire relire manuellement un échantillon de décisions.

---

## Protocole concret en 7 étapes

### Étape 1 — Définir la tâche

Exemples :

- assistant RAG pour documents RH ;
- agent custodien qui corrige un vault Markdown ;
- résumé juridique ;
- extraction JSON de factures ;
- support interne niveau 1.

### Étape 2 — Définir les seuils d'acceptation

Exemple pour un assistant documentaire :

| KPI | Seuil |
| :-- | :-- |
| Réponse avec source correcte | ≥ 95 % sur questions simples |
| Hallucination critique | 0 tolérée |
| Refus correct quand source absente | ≥ 90 % |
| TTFT | < 2 s |
| Débit | ≥ 10 tokens/s par utilisateur interactif |

### Étape 3 — Construire le golden dataset

Commencez petit. Un fichier CSV ou JSONL suffit :

```json
{"id":"rag-001","question":"Quel scénario convient à 10 utilisateurs sur un modèle 70B ?","expected_source":"04-blueprints/scenario-b-sme-appliance.md","risk":"medium","type":"rag"}
```

### Étape 4 — Figier les paramètres

Pour comparer correctement :

- même prompt système ;
- même température ;
- même taille de contexte, fixée explicitement et vérifiée : sinon le moteur choisit une valeur par défaut, souvent trop petite pour un agent ;
- même quantification ;
- même moteur d'inférence ;
- même matériel ;
- même version du modèle.

### Étape 5 — Exécuter plusieurs runs

Un seul passage ne suffit pas. Les LLMs sont non déterministes dès que la température dépasse zéro.

Pour les tâches critiques, lancez au moins 3 runs et notez :

- score moyen ;
- pire réponse ;
- variabilité entre runs ;
- erreurs récurrentes.

### Étape 6 — Analyser les erreurs

Classez chaque erreur :

| Catégorie | Exemple |
| :-- | :-- |
| Retrieval raté | Le bon document n'est pas récupéré |
| Hallucination | Le modèle invente une politique inexistante |
| Mauvais format | JSON invalide, tableau cassé |
| Surconfiance | Répond alors que la source manque |
| Raisonnement faux | Bonne source, mauvaise conclusion |
| Régression | Ancien modèle répondait correctement, nouveau échoue |

### Étape 7 — Décider

Le meilleur modèle est rarement le plus gros. Le bon modèle est celui qui passe les seuils, tient dans votre [[00-lexique/vram|VRAM]], respecte la confidentialité et reste opérable.

> [!tip] Décision pratique
> Gardez un petit modèle rapide pour les tâches simples, un modèle plus fort pour les décisions ou l'édition, et un protocole de régression pour ne pas perdre en qualité lors des mises à jour.

---

## Les outils, branchés sur un modèle local

Tous ceux-ci s'installent en local et parlent à Ollama ou à vLLM. État relevé le 7 décembre 2026.

| Outil | Licence, version | À quoi il sert | Brancher le modèle local | Données envoyées dehors |
| :-- | :-- | :-- | :-- | :-- |
| **lm-evaluation-harness** (EleutherAI) | MIT, 0.4.13 (31 août 2026) | rejouer des benchmarks publics (GSM8K, MMLU-Pro…) à l'identique sur votre quantification | `--model local-completions` avec `base_url=http://…:8000/v1/completions`, ou `--model vllm` | rien de documenté |
| **Inspect AI** (AI Security Institute britannique) | MIT, 0.3.295 (4 décembre 2026) | évaluations d'agents et de sécurité, plus de 200 évaluations prêtes à l'emploi | `--model ollama/<modèle>` ; `vllm/<modèle>` avec `VLLM_BASE_URL` pour un serveur déjà lancé | rien de documenté |
| **promptfoo** | MIT, 0.127.0 (2 décembre 2026) ; racheté par OpenAI (annoncé le 9 mars 2026), reste open source | tests de prompts en CI (YAML), red teaming | fournisseur `ollama:chat:<modèle>`, ou `openai:chat:<modèle>` avec `apiBaseUrl` vers vLLM | télémétrie d'usage par défaut (`PROMPTFOO_DISABLE_TELEMETRY=1`) ; la génération d'attaques du red teaming passe par un service distant par défaut (`PROMPTFOO_DISABLE_REDTEAM_REMOTE_GENERATION=true`) |
| **DeepEval** (Confident AI) | Apache 2.0, 4.3.7 (1er décembre 2026) | tests à la manière de pytest, métriques RAG et agents jugées par un LLM | `deepeval set-ollama --model=<modèle>` ou `deepeval set-local-model --base-url=http://localhost:8000/v1/` | télémétrie PostHog par défaut (`DEEPEVAL_TELEMETRY_OPT_OUT=1`) ; la plateforme Confident AI est optionnelle |
| **RAGAS** | Apache 2.0, 0.4.4 (14 novembre 2026) ; dépôt passé chez `vibrantlabsai` | métriques RAG (fidélité, pertinence, rappel du contexte), génération de jeux de test | client OpenAI pointé sur `http://localhost:11434/v1`, ou adaptateur LiteLLM | statistiques anonymes par défaut (`RAGAS_DO_NOT_TRACK=true`, la valeur `1` ne suffit pas) |
| **garak** (NVIDIA) | Apache 2.0, 0.18.0 (4 décembre 2026) | scanner de vulnérabilités : plus de 190 sondes (injection de prompt, jailbreak, fuite de données…) | `--target_type ollama --target_name <modèle>`, ou toute API compatible OpenAI | non vérifié |

Sources : dépôts GitHub et documentation de chaque projet[^9][^10][^11][^12][^13][^14].

Quelques précautions :

- **Le juge.** DeepEval et RAGAS font noter les réponses par un LLM, et leurs exemples de démarrage prennent un modèle d'OpenAI avec `OPENAI_API_KEY`. Si cette clé traîne dans l'environnement, vos questions et vos documents partent chez OpenAI : configurez le modèle local *avant* le premier lancement, et lancez l'évaluation sans cette variable. DeepEval prévient que ses métriques sont « optimized for OpenAI's models » : un petit juge local note moins bien (voir [[00-lexique/llm-as-a-judge|LLM-as-a-judge]]).
- **Les log-probabilités.** lm-evaluation-harness ne peut lancer les questions à choix multiples (MMLU et autres) que si le serveur renvoie les log-probabilités du prompt : passez par l'endpoint `/v1/completions` de vLLM, pas par une API de chat.
- **La télémétrie.** Coupez-la dans la configuration de la machine d'évaluation : même sans contenu, elle révèle qu'un outil d'évaluation tourne chez vous et à quel rythme.

**Évaluer aussi la sécurité.** Avant la mise en production, passez le modèle et l'application complète (avec RAG et outils) dans un scanner comme garak ou le red teaming de promptfoo. Ce qui est testé : l'injection de prompt, le contournement des consignes, la fuite du prompt système ou de données. Un résultat propre ne prouve pas l'absence de faille (voir [[06-mise-en-oeuvre/local-inference-security|la page sécurité]], section 7). Il sert surtout de test de non-régression quand vous changez de modèle ou de prompt système.

---

## Matrice de décision

| Besoin | Métrique prioritaire | Benchmark public utile | Test local indispensable |
| :-- | :-- | :-- | :-- |
| Chat général | préférence humaine, instruction following | MT-Bench, Arena (ex-Chatbot Arena), IFEval/IFBench | conversations métier anonymisées |
| RAG documentaire | faithfulness, context recall | RAGAS | questions sourcées sur vos documents |
| Agent code | patch correct, tests passés | SWE-bench Pro V2, Terminal-Bench | PRs simulées sur votre dépôt |
| Résumé juridique / médical | factualité, omissions critiques | FActScore, TruthfulQA | revue humaine experte |
| Déploiement PME | TTFT, tokens/s, stabilité | benchmarks moteur | charge concurrente sur matériel cible |

---

## Voir aussi

- [[01-fondations/quantization-4bit-8bit|Quantification 4-bit & 8-bit]]
- [[03-stack-logicielle/rag-and-agents|RAG & Agents]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|Agents de code : comparatif]]
- [[00-lexique/benchmark-llm|Benchmark LLM]]
- [[00-lexique/llm-as-a-judge|LLM-as-a-judge]]
- [[00-lexique/ragas|RAGAS]]

## Stratégie de déploiement progressif

Au-delà de l'évaluation hors production, une mise en service progressive réduit le risque d'exposer des utilisateurs à un modèle non maîtrisé. Trois phases séquentielles constituent le pattern recommandé.

### Phase 1 — Mock-First

Avant de connecter un LLM réel, toute l'infrastructure asynchrone (API, file d'attente, workers, réactions frontend) est validée avec des réponses mock déterministes. Cette phase vérifie que le système gère correctement la latence et que l'interface se dégrade proprement — sans introduire la non-déterminisme d'un vrai modèle.

### Phase 2 — Shadow Mode

Le LLM réel est connecté au trafic de production, mais ses sorties sont **uniquement journalisées** — jamais affichées aux utilisateurs. Cette phase mesure :

- le taux d'erreurs de formatage JSON (le modèle respecte-t-il fiablement le schéma de sortie ?) ;
- la latence p95 sous charge réelle ;
- la pertinence RAG (les documents récupérés sont-ils utiles pour la requête ?).

Durée typique : 1 à 2 semaines sur trafic réel avant de passer à la phase suivante.

### Phase 3 — Human-in-the-Loop activation

Les résultats IA deviennent visibles pour les utilisateurs. Toute action d'écriture (auto-classification, pré-remplissage, modification de contenu) exige une confirmation humaine explicite avant exécution. C'est la dernière barrière de sécurité avant l'automatisation complète.

```mermaid
flowchart LR
    A[Mock-First] --> B[Shadow Mode]
    B --> C{Métriques OK ?}
    C -- Non --> B
    C -- Oui --> D[HITL activation]
    D --> E{Confiance ≥ seuil ?}
    E -- Non --> F[Dégradation silencieuse]
    E -- Oui --> G[Action automatique]
```

## Sources

[^1]: Stanford CRFM, *Holistic Evaluation of Language Models (HELM)*. <https://crfm.stanford.edu/helm/>
[^2]: Lin, Hilton, Evans, *TruthfulQA: Measuring How Models Mimic Human Falsehoods*, 2021. <https://arxiv.org/abs/2109.07958>
[^3]: Min et al., *FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation*, EMNLP 2023. <https://aclanthology.org/2023.emnlp-main.741/>
[^4]: Es et al., *RAGAS: Automated Evaluation of Retrieval Augmented Generation*, EACL 2024. <https://aclanthology.org/2024.eacl-demo.16/>
[^5]: Jimenez et al., *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?*, ICLR 2024. <https://www.swebench.com/original.html>
[^6]: Zheng et al., *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*, NeurIPS 2023. <https://arxiv.org/abs/2306.05685>
[^7]: Vals AI, *SWE-bench Verified* (« performance on this benchmark has saturated, we no longer run this benchmark on new model releases », top 97,0 %), mis à jour le 2026-09-01. <https://www.vals.ai/benchmarks/swebench> ; Scale AI, *SWE-Bench Pro V2* (642 tâches, 11 dépôts), 2026-09-22. <https://labs.scale.com/leaderboard/swe_bench_pro_public_v2>
[^8]: Artificial Analysis, *Intelligence Index v4.3* (Terminal-Bench 4.0, AutomationBench-AA, 45 % de tâches privées), 2026-09-07. <https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3>
[^9]: EleutherAI, *lm-evaluation-harness* (MIT ; 0.4.13 du 2026-08-31 ; « use the `local-completions` model type » ; « Models which do not supply logits or logprobs can be used with tasks of type `generate_until` only »), lu le 2026-12-07. <https://github.com/EleutherAI/lm-evaluation-harness>
[^10]: UK AI Security Institute, *Inspect* (MIT ; 0.3.295 du 2026-12-04 ; « over 200 pre-built evaluations » ; fournisseurs `ollama/` et `vllm/`), lu le 2026-12-07. <https://inspect.aisi.org.uk/providers.html>
[^11]: promptfoo, *Promptfoo is joining OpenAI* (2026-03-09 : « Promptfoo will remain open source »), <https://www.promptfoo.dev/blog/promptfoo-joining-openai/> ; *Telemetry* (« promptfoo collects basic usage telemetry by default »), <https://www.promptfoo.dev/docs/configuration/telemetry/> ; *Red team configuration* (« By default, promptfoo uses a remote service for generating adversarial inputs »), <https://www.promptfoo.dev/docs/red-team/configuration/>, lus le 2026-12-07.
[^12]: Confident AI, *DeepEval* (Apache 2.0 ; 4.3.7 sur PyPI du 2026-12-01), <https://github.com/confident-ai/deepeval> ; *Data privacy* (« By default, `deepeval` uses PostHog to track only very basic telemetry data » ; `DEEPEVAL_TELEMETRY_OPT_OUT=1`), <https://deepeval.com/docs/data-privacy>, lus le 2026-12-07.
[^13]: Vibrant Labs, *Ragas* (Apache 2.0 ; 0.4.4 du 2026-11-14 ; « To opt-out, set the `RAGAS_DO_NOT_TRACK` environment variable to `true` »), lu le 2026-12-07. <https://github.com/vibrantlabsai/ragas>
[^14]: NVIDIA, *garak* (Apache 2.0 ; 0.18.0 du 2026-12-04 ; « more than 190 probes … covering hallucination, data leakage, prompt injection »), lu le 2026-12-07. <https://github.com/NVIDIA/garak>
