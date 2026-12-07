---
title: "🎯 Ajustement fin local : quand il vaut le coup, et quand le RAG suffit"
description: "Ajuster un modèle ouvert sur une seule carte avec LoRA ou QLoRA : à quoi ça sert (ton, format, vocabulaire, tâche répétitive) et à quoi ça ne sert pas (lui faire connaître vos documents), mémoire et données nécessaires, outils, mise en service, licences, règlement sur l'IA et RGPD."
sidebar:
  order: 5
last_modified: "2026-12-07"
freshness: volatile
prerequisites:
  - "03-stack-logicielle/rag-and-agents"
  - "03-stack-logicielle/choose-your-model"
---

> [!tip] En bref
> L'ajustement fin (*fine-tuning*) change la façon dont un modèle répond : son ton, le format de ses sorties, son vocabulaire métier, ou sa précision sur une tâche étroite et répétitive. Il ne sert pas à lui apprendre le contenu de vos documents : pour cela, le [[00-lexique/rag|RAG]] fait mieux, pour moins cher, et reste à jour. Essayez d'abord un bon prompt avec quelques exemples, puis le RAG. Si cela ne suffit pas, un ajustement [[00-lexique/lora|LoRA]] tient sur une seule carte graphique, avec quelques centaines à quelques milliers d'exemples soignés.

État au 7 décembre 2026. Versions, réglages et besoins en mémoire viennent de la documentation de chaque projet, lue à la source ce jour-là. Aucun ajustement n'a été mené pour ce guide.

## 🧭 Ajustement fin ou RAG ?

| Ce que vous voulez | La bonne réponse |
| :-- | :-- |
| Que le modèle réponde à partir de vos documents, procédures, tarifs | **RAG** : les documents restent à jour, chaque réponse peut citer sa source |
| Qu'il connaisse des faits nouveaux (produits, clients, décisions récentes) | **RAG** ; l'ajustement fin apprend mal les faits nouveaux |
| Un ton ou un style maison constant | Prompt système d'abord ; **ajustement fin** si le prompt ne tient pas sur la durée |
| Un format de sortie strict (JSON, gabarit de compte rendu) | Sortie structurée du moteur d'abord ; **ajustement fin** si les erreurs persistent |
| Un vocabulaire ou un jargon métier mal compris | **Ajustement fin**, souvent avec du RAG pour les faits |
| Une tâche étroite et répétitive (classer des courriels, extraire des champs) | **Ajustement fin** d'un petit modèle, qui peut alors remplacer un gros |

Deux études expliquent la première ligne. Ovadia et al. comparent les deux approches pour faire acquérir des connaissances à un modèle : « RAG consistently outperforms it », que les faits soient déjà vus à l'entraînement ou entièrement nouveaux[^1]. Gekhman et al. montrent que les exemples porteurs de faits nouveaux s'apprennent lentement et, une fois appris, augmentent la tendance du modèle à halluciner : un modèle acquiert ses connaissances surtout pendant le pré-entraînement, l'ajustement fin lui apprend à s'en servir[^2]. La première étude porte sur un ajustement non supervisé (texte brut), la seconde sur des questions-réponses : la conclusion pratique est la même.

## ⚙️ LoRA et QLoRA en bref

L'ajustement complet réécrit tous les poids du modèle : hors de portée d'une PME au-delà de quelques milliards de paramètres. **LoRA** gèle les poids d'origine et n'entraîne que de petites matrices ajoutées à chaque couche ; sur GPT-3 175B, ses auteurs divisent par 10 000 le nombre de paramètres entraînés et par 3 la mémoire GPU, sans latence supplémentaire à l'inférence une fois l'adaptateur fusionné[^3]. Le résultat est un **adaptateur** d'environ 100 Mo, à appliquer sur le modèle de base[^7].

**QLoRA** fait la même chose sur un modèle de base chargé en 4 bits : ses auteurs ajustent un modèle de 65B sur une seule carte de 48 Go, « while preserving full 16-bit finetuning task performance »[^4].

La contrepartie : LoRA apprend moins qu'un ajustement complet sur un domaine nouveau (code, mathématiques), mais oublie moins ce que le modèle savait déjà faire[^5]. Pour donner un ton ou un format, c'est plutôt un avantage.

## 💾 Combien de mémoire

Minimums publiés par Unsloth, qui préviennent que certains modèles demandent plus[^7] :

| Taille du modèle | QLoRA (4 bits) | LoRA (16 bits) |
| :-- | --: | --: |
| 8B | 6 Go | 22 Go |
| 14B | 8,5 Go | 33 Go |
| 27B | 22 Go | 64 Go |
| 32B | 26 Go | 76 Go |
| 70B | 41 Go | 164 Go |

LLaMA-Factory donne des estimations voisines pour QLoRA 4 bits (6 Go pour 7B, 24 Go pour 30B, 48 Go pour 70B)[^8]. En pratique, une carte de 24 Go ajuste en QLoRA un modèle jusqu'à environ 27B ; une carte de 48 Go va jusqu'à 70B (voir [[02-materiel/stations-multi-gpu|stations multi-GPU]] pour les cartes et leurs prix). Sur un Mac, MLX-LM ajuste en LoRA ou en QLoRA dans la mémoire unifiée[^12].

## 📚 Combien de données

- Unsloth recommande « a bare minimum of at least 100 rows », et plus de 1 000 lignes pour de bons résultats[^7].
- LIMA a obtenu un modèle conversationnel de qualité avec 1 000 exemples choisis avec soin : le pré-entraînement apporte le savoir, quelques exemples suffisent à fixer la forme des réponses[^6].
- La qualité compte plus que la quantité : des exemples relus, cohérents entre eux, représentatifs des vrais cas. Gardez de côté une part des exemples qui ne servira jamais à l'entraînement, pour mesurer le résultat.

Évaluez le modèle de base et le modèle ajusté sur le même jeu de test, avec la méthode de [[06-mise-en-oeuvre/evaluate-local-model|Évaluer un modèle local]] : un ajustement peut améliorer la tâche visée et dégrader le reste.

## 🛠️ Les outils

| Outil | Licence, version | Interface | Matériel | Vers Ollama ou llama.cpp | Données envoyées dehors |
| :-- | :-- | :-- | :-- | :-- | :-- |
| **Unsloth** | Apache 2.0 pour le cœur, AGPL-3.0 pour l'interface Studio ; 2026.12.4 sur PyPI | application de bureau, interface web (Studio) ou code Python | NVIDIA depuis 2018, AMD, Intel, Mac | `save_pretrained_gguf` produit directement un GGUF | statistiques d'environnement par défaut (`UNSLOTH_DISABLE_STATISTICS`) |
| **LLaMA-Factory** | Apache 2.0 ; 0.9.5 (30 mai 2026) | interface web (LlamaBoard) ou fichier YAML | NVIDIA, AMD (ROCm), Ascend | fusion (`llamafactory-cli export`), puis conversion llama.cpp | rien de documenté |
| **Axolotl** | Apache 2.0 ; 0.21.1 (27 octobre 2026) | fichier YAML, ligne de commande | NVIDIA (Ampere ou plus récent), AMD | `axolotl merge-lora` puis `axolotl export` (GGUF) | **télémétrie activée par défaut** (`AXOLOTL_DO_NOT_TRACK=1`) |
| **PEFT + TRL** (Hugging Face) | Apache 2.0 ; PEFT 0.22.0, TRL 1.19.0 (novembre 2026) | bibliothèques Python, ligne de commande TRL | selon PyTorch | fusion, puis conversion llama.cpp | télémétrie des bibliothèques Hugging Face (`HF_HUB_DISABLE_TELEMETRY=1`) |
| **MLX-LM** | MIT ; 0.32.2 (16 octobre 2026) | ligne de commande (`mlx_lm.lora`) | Mac Apple Silicon | export GGUF limité aux architectures de type Llama et Mistral | rien de documenté |

Sources : dépôts et documentation de chaque projet[^7][^8][^9][^10][^12].

Pour un premier essai sur une machine NVIDIA, **Unsloth** est le plus direct : interface graphique, besoins en mémoire publiés, modèles récents pris en charge (Qwen4, Qwen3.8, Gemma 4, gpt-oss), et export GGUF intégré. Préférez **LLaMA-Factory** pour une interface web sans dépendre d'un seul éditeur, **Axolotl** pour des configurations reproductibles en YAML (en coupant sa télémétrie). Si vous exposez l'interface Studio d'Unsloth sur le réseau, sa documentation prévient que ses outils côté serveur sont actifs par défaut : ajoutez `--disable-tools`[^7].

> [!warning] À ne plus choisir : torchtune
> La bibliothèque de PyTorch n'est plus développée : « Torchtune is no longer actively maintained ». Dernière version : 0.6.1, avril 2025[^11].

> [!note] Coupez la télémétrie avant d'entraîner
> Plusieurs de ces outils signalent par défaut leur environnement ou leur usage. Sur une machine qui voit vos données, réglez `UNSLOTH_DISABLE_STATISTICS=1`, `AXOLOTL_DO_NOT_TRACK=1` et `HF_HUB_DISABLE_TELEMETRY=1` (ou `HF_HUB_OFFLINE=1` une fois les modèles téléchargés)[^7][^10].

## 🚀 Servir le modèle ajusté

Deux façons : garder l'adaptateur à part et le charger avec le modèle de base, ou le **fusionner** dans les poids pour obtenir un modèle complet.

- **vLLM** charge un ou plusieurs adaptateurs sur un même modèle de base ; chacun apparaît comme un modèle distinct dans l'API :

```bash
vllm serve Qwen/Qwen3.8-27B \
  --enable-lora \
  --lora-modules comptes-rendus=/srv/adaptateurs/comptes-rendus \
  --max-lora-rank 64
```

  Le chargement d'adaptateurs à chaud (`VLLM_ALLOW_RUNTIME_LORA_UPDATING`) est à éviter en production : la documentation de vLLM prévient qu'il « comes with security risks »[^13].
- **llama.cpp** charge un adaptateur au format GGUF avec `--lora`, après conversion par `convert_lora_to_gguf.py` ; `llama-export-lora` le fusionne dans le modèle de base[^14].
- **Ollama ne charge plus d'adaptateur.** L'instruction `ADAPTER` a disparu de la documentation du Modelfile en septembre 2026, et le code de la version 0.40.21 (4 décembre 2026) refuse la création : « LoRA adapters are no longer supported »[^15]. Fusionnez l'adaptateur (export GGUF d'Unsloth, `llamafactory-cli export`, `axolotl merge-lora`), puis importez le modèle complet. Les tutoriels qui montrent `ADAPTER ./adaptateur.gguf` sont périmés.

Rangez les adaptateurs avec leur jeu d'entraînement, la version du modèle de base et les résultats d'évaluation : un adaptateur ne fonctionne qu'avec le modèle de base exact sur lequel il a été entraîné.

## ⚖️ Licences, règlement sur l'IA et RGPD

**Licences.** Un modèle ajusté est un dérivé du modèle de base, et sa licence suit :

- Apache 2.0 (Qwen, Inkling, Bienenelfe…) : dérivés autorisés sans condition de nom ; gardez la licence et les mentions d'origine[^16].
- Llama : un modèle ajusté « which is distributed or made available » doit porter un nom commençant par « Llama »[^17].
- Gemma : un modèle ajusté est un « Model Derivative » ; s'il est distribué, y compris sous forme de service par API, les restrictions d'usage de Google doivent suivre[^18].

Pour un usage strictement interne, ces conditions de diffusion ne s'appliquent pas, mais la licence d'usage du modèle de base, elle, s'applique toujours.

**Règlement sur l'IA.** Selon les lignes directrices de la Commission sur les modèles d'IA à usage général, celui qui ajuste un modèle ne devient fournisseur du modèle modifié que si la modification change sensiblement ses capacités. Le critère indicatif : un calcul d'ajustement supérieur au tiers du calcul d'entraînement du modèle d'origine. La Commission note que « currently few modifications may meet the criterion », et les obligations d'un tel fournisseur se limitent alors à la modification[^19]. Un ajustement LoRA de quelques heures sur une carte en reste très loin. L'organisation qui utilise le modèle ajusté reste un déployeur, avec l'obligation de [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy#Maîtrise de l'IA (article 4) : l'obligation du premier jour|maîtrise de l'IA]] (article 4).

**RGPD.** Si les exemples d'entraînement contiennent des données personnelles (courriels, comptes rendus, échanges avec des clients), c'est un traitement à part entière, avec sa base légale. La CNIL rappelle que l'ajustement fin, comme l'entraînement, « peut conduire à la mémorisation des données d'apprentissage », et donc à leur restitution par le modèle[^20]. Elle donne l'exemple d'une plateforme qui voudrait ajuster un modèle sur les échanges de ses utilisateurs : ceux-ci ne s'y attendent pas, il faut leur consentement[^21]. Le plus simple reste de pseudonymiser ou d'écarter les données personnelles des exemples : pour apprendre un ton ou un format, elles sont rarement utiles.

## Voir aussi

- [[03-stack-logicielle/rag-and-agents|RAG & Agents]]
- [[03-stack-logicielle/choose-your-model|Choisir son modèle]]
- [[06-mise-en-oeuvre/evaluate-local-model|Évaluer un modèle local]]
- [[00-lexique/lora|LoRA]]
- [[01-fondations/quantization-4bit-8bit|Quantification 4-bit & 8-bit]]

## Sources

[^1]: Ovadia et al., *Fine-Tuning or Retrieval? Comparing Knowledge Injection in LLMs*, arXiv 2312.05934 (« while unsupervised fine-tuning offers some improvement, RAG consistently outperforms it, both for existing knowledge encountered during training and entirely new knowledge »), lu le 2026-12-07. <https://arxiv.org/abs/2312.05934>
[^2]: Gekhman et al., *Does Fine-Tuning LLMs on New Knowledge Encourage Hallucinations?*, arXiv 2405.05904 (« as the examples with new knowledge are eventually learned, they linearly increase the model's tendency to hallucinate »), lu le 2026-12-07. <https://arxiv.org/abs/2405.05904>
[^3]: Hu et al., *LoRA: Low-Rank Adaptation of Large Language Models*, arXiv 2106.09685 (« LoRA can reduce the number of trainable parameters by 10,000 times and the GPU memory requirement by 3 times » ; « no additional inference latency »), lu le 2026-12-07. <https://arxiv.org/abs/2106.09685>
[^4]: Dettmers et al., *QLoRA: Efficient Finetuning of Quantized LLMs*, arXiv 2305.14314 (« finetune a 65B parameter model on a single 48GB GPU while preserving full 16-bit finetuning task performance »), lu le 2026-12-07. <https://arxiv.org/abs/2305.14314>
[^5]: Biderman et al., *LoRA Learns Less and Forgets Less*, arXiv 2405.09673 (« LoRA substantially underperforms full finetuning. Nevertheless, LoRA better maintains the base model's performance on tasks outside the target domain »), lu le 2026-12-07. <https://arxiv.org/abs/2405.09673>
[^6]: Zhou et al., *LIMA: Less Is More for Alignment*, arXiv 2305.11206 (« only limited instruction tuning data is necessary to teach models to produce high quality output »), lu le 2026-12-07. <https://arxiv.org/abs/2305.11206>
[^7]: Unsloth, dépôt `unslothai/unsloth` (licence double Apache 2.0 et AGPL-3.0 ; statistiques désactivables par `UNSLOTH_DISABLE_STATISTICS` ; `--disable-tools`), <https://github.com/unslothai/unsloth> ; *Unsloth Requirements* (tableau de mémoire, « absolute minimums »), <https://unsloth.ai/docs/get-started/fine-tuning-for-beginners/unsloth-requirements> ; *Datasets Guide* (« a bare minimum of at least 100 rows of data »), <https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/datasets-guide> ; *Saving to GGUF*, <https://unsloth.ai/docs/basics/inference-and-deployment/saving-to-gguf>, lus le 2026-12-07.
[^8]: LLaMA-Factory, dépôt `hiyouga/LLaMA-Factory` (Apache 2.0 ; 0.9.5 du 2026-05-30 ; tableau « Hardware Requirement », estimations), lu le 2026-12-07. <https://github.com/hiyouga/LLaMA-Factory>
[^9]: Axolotl, dépôt `axolotl-ai-cloud/axolotl` (Apache 2.0 ; 0.21.1 du 2026-10-27 ; « Telemetry is enabled by default. To disable it, set AXOLOTL_DO_NOT_TRACK=1 »), <https://github.com/axolotl-ai-cloud/axolotl> ; *Export*, <https://docs.axolotl.ai/docs/export.html>, lus le 2026-12-07.
[^10]: Hugging Face, dépôts `huggingface/peft` (0.22.0 du 2026-11-19) et `huggingface/trl` (1.19.0 du 2026-11-25), <https://github.com/huggingface/peft> ; *huggingface_hub, Environment variables* (`HF_HUB_DISABLE_TELEMETRY`, `HF_HUB_OFFLINE`), <https://huggingface.co/docs/huggingface_hub/package_reference/environment_variables>, lus le 2026-12-07.
[^11]: PyTorch, dépôt `pytorch/torchtune` (« Torchtune is no longer actively maintained: torchtune development wound down in 2025 » ; 0.6.1 du 2025-04-07), lu le 2026-12-07. <https://github.com/pytorch/torchtune>
[^12]: Apple, dépôt `ml-explore/mlx-lm` (MIT ; 0.32.2 du 2026-10-16), *LORA.md* (« If --model points to a quantized model, then the training will use QLoRA » ; export GGUF « limited to Mistral, Mixtral, and Llama style models in fp16 precision »), lu le 2026-12-07. <https://github.com/ml-explore/mlx-lm/blob/main/mlx_lm/LORA.md>
[^13]: vLLM, *LoRA Adapters* (`--enable-lora`, `--lora-modules {name}={path}`, `--max-lora-rank` ; chargement à chaud : « This feature comes with security risks »), lu le 2026-12-07. <https://docs.vllm.ai/en/latest/features/lora/>
[^14]: llama.cpp, *llama-server* (`--lora FNAME`), <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md> ; `convert_lora_to_gguf.py` (« Convert a Hugging Face PEFT LoRA adapter to a GGUF file ») et *export-lora*, <https://github.com/ggml-org/llama.cpp/tree/master/tools/export-lora>, lus le 2026-12-07.
[^15]: Ollama, `server/create.go` à la version 0.40.21 (`errAdaptersUnsupported = errors.New("LoRA adapters are no longer supported")`), <https://github.com/ollama/ollama/blob/v0.40.21/server/create.go> ; instruction `ADAPTER` retirée de *docs/modelfile.mdx* par le commit « create: add server-side MLX imports and drop GGUF conversion (#14969) » du 2026-09-15, lus le 2026-12-07.
[^16]: Qwen, *Qwen3-8B*, fichier `LICENSE` (Apache 2.0, section 2 : « prepare Derivative Works of … and distribute the Work and such Derivative Works »), lu le 2026-12-07. <https://huggingface.co/Qwen/Qwen3-8B/blob/main/LICENSE>
[^17]: Meta, *Llama 3.1 Community License* et *Llama 4 Community License* (« If you use the Llama Materials … to create, train, fine tune, or otherwise improve an AI model, which is distributed or made available, you shall also include "Llama" at the beginning of any such AI model name »), lus le 2026-12-07. <https://www.llama.com/llama3_1/license/>
[^18]: Google, *Gemma Terms of Use* (dernière modification le 2026-04-01 ; « Model Derivatives » : « all (i) modifications to Gemma, (ii) works based on Gemma… » ; la distribution inclut la mise à disposition « as a hosted service via API »), lu le 2026-12-07. <https://ai.google.dev/gemma/terms>
[^19]: Commission européenne, *Guidelines on the scope of the obligations for providers of general-purpose AI models established by Regulation (EU) 2024/1689* (adoptées le 2025-07-18 ; version servie le 2026-12-07 : C(2025) 7719 du 2025-11-19), points 59 à 65 (« the training compute used for the modification is greater than a third of the training compute of the original model » ; « currently few modifications may meet the criterion »), lu le 2026-12-07. <https://digital-strategy.ec.europa.eu/en/library/guidelines-scope-obligations-providers-general-purpose-ai-models-under-ai-act>
[^20]: CNIL, *IA : analyser le statut d'un modèle d'IA au regard du RGPD* (« L'utilisation de données personnelles lors de l'ajustement du modèle, ou fine-tuning […] peut conduire à la mémorisation des données d'apprentissage »), lu le 2026-12-07. <https://www.cnil.fr/fr/ia-analyser-le-statut-dun-modele-dia-au-regard-du-rgpd>
[^21]: CNIL, *IA : Mobiliser la base légale de l'intérêt légitime pour développer un système d'IA* (2025-06-19 ; exemple d'un réglage fin sur les échanges des utilisateurs d'une plateforme : « Il faudra alors recueillir le consentement des personnes »), lu le 2026-12-07. <https://www.cnil.fr/fr/base-legale-interet-legitime-developpement-systeme>
