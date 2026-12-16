---
title: "🧩 RAG & Agents : L'architecture de la connaissance"
description: "Comment donner une mémoire privée et de l'autonomie à un LLM local : du RAG standard aux workflows agentiques (SmolAgents, LangGraph) et au Memory Tree."
sidebar:
  order: 3
last_modified: "2026-12-16"
last_verified: "2026-10-10"
verified_by: "Opus 5.5"
verified_hitl: true
---

> [!tip] En bref
> Un LLM seul ignore vos documents. Le RAG lui donne accès à votre base documentaire sans réentraînement. Les agents ajoutent la capacité d'agir et de raisonner en boucle. Ensemble, ils forment l'ossature d'un assistant d'entreprise souverain.

Un [[00-lexique/llm|LLM]] "nu" qui sort d'usine est figé dans le temps. Ses poids internes contiennent une vaste culture générale, mais il ignore tout de vos documents d'entreprise, de vos réunions de la veille ou de l'état de votre base de données. Pire : si vous tentez de lui apprendre ces informations via un réentraînement (Fine-Tuning), cela vous coûtera très cher pour un résultat souvent décevant sur la restitution de faits précis. L'ajustement fin sert à autre chose : le ton, le format, le vocabulaire (voir [[03-stack-logicielle/local-fine-tuning|Ajustement fin local]]).

Pour transformer ce moteur statistique aveugle en un assistant d'entreprise souverain, la solution logicielle standard est le **RAG** (Retrieval-Augmented Generation)[^1]. Et depuis 2025, ce concept a évolué vers des **Workflows Agentiques** autonomes.

---

## 1. Le RAG Standard : La recherche vectorielle

L'approche RAG classique (très populaire entre 2023 et 2024) est une chaîne linéaire :
1.  **Ingestion :** Vos documents (PDF, Word, Code) sont découpés en petits blocs (les *chunks*). Un modèle spécialisé convertit ces blocs en listes de nombres (Embeddings) et les stocke dans une **[[00-lexique/vectordb|Base de Données Vectorielle]]** (comme Qdrant, Milvus ou Chroma).
2.  **Recherche :** Quand l'utilisateur pose une question, le système cherche les blocs les plus mathématiquement proches de la question.
3.  **Génération :** Le système colle ces blocs dans le prompt de l'utilisateur de manière invisible, puis envoie le tout au LLM pour générer la réponse.

> [!tip] Le parsing décide souvent de la qualité du RAG
> Avant le découpage, il faut extraire le texte. Un PDF scanné, un tableau ou une mise en page en colonnes mal lus donnent des chunks faux, que ni le modèle d'embedding ni le LLM ne rattraperont. Au T4 2026, **Docling** convertit PDF, DOCX, PPTX ou images en Markdown ou en JSON en conservant la mise en page et les tableaux. Le projet est hébergé par la LF AI & Data, son code est sous licence MIT et il peut tourner en local, hors ligne. Il fonctionne sur CPU et confie les scans au moteur d'OCR de votre choix (Tesseract, EasyOCR, RapidOCR…)[^19]. Pour les scans difficiles (manuscrit, formulaires, longs tableaux), un petit modèle vision-langage d'OCR fait mieux, mais il demande un GPU. **LightOnOCR-3** (LightOn, octobre 2026, Apache 2.0, 0,8B, 1B et 4B, servi par vLLM) arrive en tête du banc d'essai français fr-bench-pdf2md selon son éditeur, et Docling le prend en charge depuis sa v2.146.0 (3 novembre 2026). Fin novembre 2026, IBM a remplacé Granite-Docling 258M par **Granite Docling V2** (2B et 500M, Apache 2.0, servi par Transformers, vLLM, MLX ou Docling). Selon IBM, il est nettement meilleur que son prédécesseur hors de l'anglais (surtout en chinois, japonais, coréen, hindi, russe et arabe) et sur le manuscrit, et la version 2B devance LightOnOCR-3 sur les bancs d'essai de l'éditeur[^20]. Testez le parseur sur un échantillon de vos propres documents avant d'indexer : c'est souvent là que se joue la qualité des réponses.

> [!warning] Applications toutes prêtes : des réglages d'origine pensés pour l'anglais
> [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/open-webui|Open WebUI]] et [[05-agents-et-assistants-on-prem/assistants-personnels/solutions/anythingllm|AnythingLLM]] indexent par défaut avec `all-MiniLM-L6-v2`, un modèle d'embedding dont la fiche n'annonce que l'anglais, sur des blocs de 1 024 et 1 000 caractères. Ils cherchent par le sens seulement : dans Open WebUI, la recherche par mots exacts (BM25) et le reranking sont à activer ; AnythingLLM n'a pas la première[^26][^30]. Pour des documents en français, choisissez un modèle d'embedding multilingue (section 7) avant d'importer : en changer oblige à tout réindexer.

### ⚠️ La limite physique (Le mur du KV Cache)
Le RAG standard a un défaut d'architecture en local : il est aveugle. Pour être sûr de ne rien rater, le développeur configure souvent la base pour renvoyer les 20 meilleurs résultats. Le prompt final gonfle démesurément, saturant la [[00-lexique/context-window|Fenêtre de contexte]] du modèle.
Comme nous l'avons vu au chapitre matériel, un contexte géant fait exploser la taille du **[[01-fondations/kv-cache-and-context|KV Cache]]**, détruisant la VRAM de votre serveur et effondrant vos performances en [[00-lexique/inference|inférence]][^2].

### Le reranking : relire avant de répondre
Entre la recherche et la génération, on peut intercaler un **reranker**. C'est un petit modèle (un *cross-encoder*) qui lit la question et un bloc ensemble, puis donne à la paire une note de pertinence. La recherche vectorielle ramène large, par exemple 100 blocs ; le reranker les reclasse, et seuls les mieux notés partent dans le prompt[^21]. Le LLM reçoit moins de texte, et du texte plus pertinent : c'est aussi une réponse au mur du KV Cache décrit ci-dessus.

- **Quels modèles.** Sous licence Apache 2.0 : `BAAI/bge-reranker-v2-m3` (0,6 milliard de paramètres, multilingue) et la famille `Qwen3-Reranker` (0,6, 4 et 8 milliards de paramètres, plus de 100 langues). Vérifiez la licence avant de choisir : `jina-reranker-v3` est sous CC BY-NC 4.0, donc exclu d'un usage commercial[^22].
- **Quel gain.** Qwen a mesuré ses rerankers sur les 100 premiers résultats de son modèle d'embedding de 0,6 milliard de paramètres. Sur le jeu de recherche multilingue (MMTEB-R), l'embedding seul obtient 64,64 ; le reranker de 0,6 milliard monte à 66,36 et celui de 4 milliards à 72,74. Dans le même tableau, `bge-reranker-v2-m3` fait moins bien que l'embedding seul sur ce jeu (58,36) et mieux sur les documents longs (MLDR : 59,51 contre 50,26)[^23]. Ce sont des mesures de l'éditeur, et le gain n'est pas automatique : un reranker se teste sur vos propres documents avant d'être adopté.
- **Comment le servir.** llama.cpp (`llama-server --reranking`), vLLM (mode *pooling*) et Text Embeddings Inference de Hugging Face, qui a une image CPU, exposent une route `/rerank`[^24]. Ollama n'a pas de route de reranking dans sa documentation d'API : la demande, déposée en mars 2024, est toujours ouverte le 8 décembre 2026[^25]. Dans Open WebUI, le réglage est `RERANKING_MODEL` (l'ancien nom, `RAG_RERANKING_MODEL`, reste accepté) : il attend un identifiant Hugging Face ou un chemin local, pas un modèle Ollama[^26].

---

## 2. L'évolution récente : Agentic RAG et GraphRAG

Pour éviter de saturer la mémoire avec des informations inutiles, le marché a basculé vers le **RAG Agentique** (*Agentic RAG*)[^5][^3]. Au lieu d'être un tuyau passif, le LLM devient le pilote.

### Le framework de l'Agent
Grâce à des bibliothèques comme [[00-lexique/smolagents|SmolAgents]] (Hugging Face) ou [[00-lexique/langgraph|LangGraph]], le développeur donne au LLM des **Outils** ([[00-lexique/appel-outils|Tool Calling / Function Calling]]).
Le déroulé devient dynamique :
1. L'utilisateur pose une question complexe.
2. L'Agent réfléchit : *"Ai-je besoin de chercher dans la base RH ou dans le code source ?"*
3. L'Agent appelle l'outil de recherche, lit un résumé, et décide **lui-même** si l'information est suffisante ou s'il doit faire une nouvelle recherche affine, avant de rédiger sa réponse finale[^4].

Les outils sont de plus en plus exposés via le **Model Context Protocol** (MCP). La révision du 28 juillet 2026 rend le protocole **sans état** et **déprécie Roots, Sampling, Logging et l'enregistrement dynamique OAuth** (fenêtre de retrait d'au moins douze mois). Un serveur MCP on-prem écrit en 2025 continue de fonctionner, mais ne construisez plus sur ces primitives[^13].

À côté de MCP, le protocole **A2A** (*Agent2Agent*) traite un autre besoin : faire dialoguer des agents entre eux, quel que soit leur éditeur. Sa documentation le résume ainsi : A2A relie les agents entre eux, MCP relie chaque agent à ses outils. Le projet est hébergé par la Linux Foundation, sous licence Apache 2.0, et sa dernière version est la 1.0.1 (mai 2026). [[00-lexique/litellm|LiteLLM]] sait déjà appeler des agents par ce protocole. Pour une PME qui héberge un ou deux agents, MCP suffit ; A2A devient utile quand des agents de plusieurs éditeurs doivent se confier des tâches[^27].

### Le GraphRAG
Popularisé par les recherches de Microsoft, le **[[00-lexique/graphrag|GraphRAG]]** remplace la base vectorielle "bête" par un **Knowledge Graph** (Graphe de connaissances)[^5]. Le système extrait les entités (Personnes, Lieux, Concepts) et leurs relations. Cela permet au LLM de répondre à des questions globales (ex: *"Quels sont les thèmes principaux abordés par l'équipe produit ce mois-ci ?"*) qui faisaient systématiquement échouer le RAG vectoriel classique.

Deux précautions à la fin de 2026. Microsoft prévient que l'indexation de GraphRAG peut coûter cher, puisque le LLM lit tous les documents pour en tirer le graphe. Son dépôt se dit aussi « largely in maintenance mode » : il ne reçoit plus de nouvelles fonctions, seulement des corrections[^28]. **LightRAG** (licence MIT, article présenté à EMNLP 2025) se présente comme une alternative plus légère : un graphe et des vecteurs côte à côte, sans les rapports de communautés de GraphRAG, donc avec moins d'appels au LLM à l'indexation comme à la requête, d'après son README. Il se branche sur Ollama. Son serveur écoute par défaut sur toutes les interfaces, sans authentification : à corriger avant de l'exposer sur un réseau partagé[^29].

---

## 3. L'approche [[00-lexique/memory-tree|Memory Tree]]

Plutôt que d'utiliser une lourde base vectorielle, une architecture alternative s'appuie sur des **dossiers Markdown hiérarchiques** et une base de métadonnées locale (SQLite). L'idée est de donner à l'agent une vue *résumée* de la connaissance disponible, et de ne charger le détail que si nécessaire. Ce pattern, que ce vault appelle [[00-lexique/memory-tree|Memory Tree]], a été popularisé par les premières versions d'OpenHuman, qui ne l'implémente plus[^6] : il faut donc l'implémenter soi-même ou avec un autre outil.

L'agent ne charge jamais un document entier : il lit le titre et un résumé d'une ligne de chaque fichier, puis « déplie » le nœud qu'il juge pertinent pour en lire le contenu exact. Le contexte reste minuscule (quelques centaines de tokens pour les résumés), ce qui préserve le [[00-lexique/ttft|TTFT]] et les ressources matérielles, même avec un modèle dense lourd.

> [!tip] Pour aller plus loin
> Voir le comparatif [[05-agents-et-assistants-on-prem/assistants-personnels/index|Assistants Personnels On-Premise]] pour les alternatives et leur degré de souveraineté.

---

## 4. Choisir sa base de données vectorielle

Le choix de la base vectorielle dépend du volume de données, du niveau de souveraineté requis et des ressources disponibles.

| Solution | Type | Points forts | Limites | Idéal pour |
| :-- | :-- | :-- | :-- | :-- |
| **Chroma** | In-process (Python) | Zéro configuration, embarqué | Pas adapté à > 1 M chunks | Prototypage, labo dev |
| **Qdrant** | Serveur Docker | Filtrage payload riche, REST/gRPC, scalable | Infra à gérer | PME, production moderée |
| **Milvus** | Serveur distribué | Milliards de vecteurs, haute disponibilité | Complexe à opérer ; port de gestion 9091 sans authentification par défaut au T4 2026 : v3.0.3 avec `common.security.adminAuthEnabled` (ou v2.6.25 avec `common.security.managementMetricsOnly`) activé, et port filtré[^14] | Datacenter, gros volumes |
| **pgvector** | Extension PostgreSQL | Vecteurs dans la base existante | Performances < bases natives | SI existant sous Postgres |
| **SQLite + sqlite-vec** | Fichier local | Zéro dépendance, souveraineté max | Pas de scalabilité H | Solo, Memory Tree patterns |

État au T4 2026 : Qdrant, au minimum **1.19.2** (5 octobre 2026), qui corrige des recherches filtrées renvoyant zéro résultat et des écritures déchirées pouvant corrompre le stockage, et avertit au démarrage si aucune clé API n'est configurée ; la 1.20 (22 octobre 2026) impose par défaut l'authentification interne entre nœuds dès qu'une clé API est configurée et rejette les noms de vecteurs qui sortent du répertoire de segment ; **pgvector 0.8.3 à 0.8.7 corrigent une corruption d'index HNSW au vacuum et des débordements de tampon IVFFlat — mettez à jour toute instance ≤ 0.8.2**[^14]. `sqlite-vss` n'est plus développé ; son auteur renvoie vers `sqlite-vec`[^12].

## 5. RAG multi-locataire : cloisonnement des embeddings

Dans les déploiements **[[00-lexique/multi-tenant|multi-tenant]]** — un serveur d'inférence mutualisé pour plusieurs organisations ou équipes — le RAG introduit un risque de sécurité critique : la fuite de documents d'un locataire vers les résultats de recherche d'un autre.

L'OWASP a formellement classifié ce risque dans son Top 10 LLM sous **LLM08:2025 Vector and Embedding Weaknesses** ; l'édition 2026 (publiée le 3 août 2026) conserve le risque sous l'identifiant **LLM09:2026**[^7]. Une implémentation naïve de base vectorielle sans isolation par tenant peut permettre à une requête du "Client B" de remonter des embeddings appartenant au "Client A".

### Pattern 1 — Row-Level Security avec pgvector

Si votre infrastructure repose déjà sur **PostgreSQL**, l'extension `pgvector` permet de stocker les embeddings dans la même base. Le cloisonnement s'appuie sur le mécanisme natif de **Row-Level Security (RLS)** du moteur[^8] : on l'active sur la table des embeddings, avec une politique qui ne laisse voir à chaque locataire que ses propres lignes (`tenant_id = current_setting('app.current_tenant')`), et l'application positionne le locataire avant chaque recherche.

**Avantage :** c'est PostgreSQL qui applique le filtre, à chaque requête. Une clause oubliée dans l'application ne suffit plus à montrer les lignes d'un autre locataire.

**À régler pour que ce soit vrai :** l'application se connecte avec un rôle ordinaire. Un superutilisateur ou un rôle `BYPASSRLS` ignore toujours ces politiques, et le propriétaire de la table aussi, sauf avec `FORCE ROW LEVEL SECURITY`[^32]. Il reste une responsabilité à l'application : indiquer le bon locataire avant chaque recherche.

**Limite :** les performances de `pgvector` restent inférieures à celles d'une base vectorielle native pour des volumes supérieurs à ~1 M embeddings.

### Pattern 2 — Payload-based partitioning avec Qdrant

Qdrant recommande nativement une architecture de collection unique exploitant le **Payload-based Partitioning**[^9]. Chaque embedding est indexé avec un payload `tenant_id` (index payload déclaré `is_tenant=True`, Qdrant ≥ 1.11, pour que les données d'un même tenant soient stockées de façon contiguë), et la recherche (`query_points`, qui remplace l'ancien `client.search`) est scopée à un tenant par filtre : seuls ses vecteurs sont comparés.

**Avantage :** une seule collection, pas de multiplications de collections par tenant (ce qui ferait s'effondrer le cluster à grande échelle). Le filtre payload est appliqué avant le calcul de similarité vectorielle.

> [!warning] Le filtre de Qdrant est envoyé par votre application
> Avec un payload `tenant_id`, c'est l'application qui ajoute le filtre à chaque recherche. Oublié une fois (bug, refactoring), il laisse voir les données de tous les locataires. Faites passer toutes les recherches par une seule fonction qui l'impose, et testez qu'un locataire ne voit jamais les documents d'un autre. Pour une séparation plus forte, Qdrant propose un shard par locataire, ou une collection par locataire quand ils sont peu nombreux[^9].

---

## 6. FinOps : routage CPU/GPU

L'inférence GPU coûte cher. Une architecture bien conçue réserve le GPU à la seule tâche où il est irremplaçable — la **génération de texte** — et délègue les tâches auxiliaires au CPU.

### Routage CPU/GPU

| Tâche | Moteur recommandé | Matériel |
| :-- | :-- | :-- |
| Génération de texte (LLM) | vLLM, SGLang | GPU (VRAM exclusive) |
| Génération d'embeddings | `embeddinggemma-2` (270M–740M) via Ollama ; `nemotron-3-embed` 1B/8B si GPU disponible[^11] | **CPU** (EmbeddingGemma 2) / GPU (Nemotron 8B) |
| Transcription vocale (STT) | `faster-whisper` (CTranslate2)[^10] ; en temps réel : Voxtral Mini 4B Realtime (GPU ≥ 16 Go)[^18] | **CPU** (Voxtral : GPU) |
| Re-ranking, scoring | CrossEncoder léger, par exemple `bge-reranker-v2-m3` (voir section 1) | **CPU** |
| Parsing et OCR des documents | Docling + OCR classique (Tesseract, EasyOCR)[^19] ; VLM d'OCR (LightOnOCR-3) pour les scans difficiles[^20] | **CPU** (Docling) / GPU (VLM d'OCR, de préférence en batch hors des heures de service) |

**Bénéfice :** 100 % de la VRAM du GPU reste disponible pour la génération. Sur un serveur 2× L40S (96 Go), ce routage libère la VRAM que Whisper et le modèle d'embedding auraient occupée (plusieurs Go), ce qui se traduit directement en KV Cache disponible, donc en utilisateurs simultanés — le gain réel dépend de votre charge et se mesure (voir [[06-mise-en-oeuvre/evaluate-local-model|Évaluer un modèle local]]).

Second levier, le pré-filtrage : c'est le service de recherche qui choisit les quelques blocs à envoyer au LLM, pas le LLM qui reçoit tout ce que la base renvoie (voir le mur du KV Cache et le reranking, section 1).

> [!tip] Voir aussi
> Pour choisir le serveur (L40S, A100, H100), voir [[02-materiel/gpu-rack-servers|🏭 Serveurs rack GPU]] ; pour le coût, [[04-blueprints/tco-comparison|💰 Combien ça coûte]].

---

## 7. Architecture de référence — Stack RAG souveraine

```mermaid
flowchart TD
    A["Documents\n(PDF, MD, DOCX)"] --> B["Chunking + Embedding\n(EmbeddingGemma 2 via Ollama)"]
    B --> C["Base vectorielle locale\n(Qdrant)"]
    C --> D["Agent de routage\n(modèle 7–8B rapide)"]
    D --> E["Base vec."]
    D --> F["Outil web / FS"]
    E --> G["Contexte assemblé"]
    F --> G
    G --> H["LLM principal (27–70B)\n— génération de la réponse"]
```

**Modèles d'embedding locaux recommandés :** EmbeddingGemma 2 (Google, octobre 2026, Apache 2.0, multilingue ; contexte 8k, dimensions 768 tronquables à 512/256/128), en version texte seul (`embeddinggemma-2:270m`, ~378 Mo) ou multimodale (740M, texte + image, ~1,3 Go)[^11]. `nomic-embed-text` et `mxbai-embed-large`, dont les fiches n'annoncent que l'anglais, restent valables pour les index existants dans cette langue[^31] : ne mélangez jamais deux modèles d'embedding dans une même collection.

L'endpoint documenté par Ollama est `/api/embed` (champ `input`, chaîne ou tableau) ; l'ancien `/api/embeddings` (champ `prompt`) n'est plus documenté[^17].

---

## 📋 Le Conseil de l'Architecte

Pour construire une stack logicielle d'entreprise souveraine au T4 2026 :

1.  **Dédiez un petit modèle au routage :** N'utilisez pas votre gros modèle de synthèse (27–70B) pour choisir quel outil appeler. Utilisez un modèle ultra-rapide (ex. Granite 4.2 8B, Apache 2.0, ou Qwen3.8 en mode non-thinking) configuré pour l'[[00-lexique/appel-outils|appel d'outils]][^16]. Il appellera la base de données.
2.  **Gardez les gros modèles pour la synthèse :** Une fois les bons blocs de texte récupérés par le petit agent, envoyez le tout au modèle lourd (le "cerveau") pour rédiger la réponse finale.
3.  **Évitez les dépendances Cloud :** Si vous utilisez LangChain ou LlamaIndex, auditez la télémétrie. En on-premise pur, des frameworks minimalistes comme [[00-lexique/smolagents|SmolAgents]] (Apache 2.0 ; rythme de release ralenti depuis mi-2026 — dernière version 1.26.0 en mai 2026 —, à vérifier avant un nouveau projet[^15]) garantissent que vos prompts ne fuiteront pas vers une API externe pendant l'orchestration[^4].
4.  **Isolez les embeddings par tenant dès le premier jour** (section 5) : ajouter ce cloisonnement après coup sur une base de production est coûteux.

---

## 📚 Sources et Références

[^1]: P. Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* (arXiv:2005.11401), 2020. <https://arxiv.org/abs/2005.11401>
[^2]: NVIDIA Technical Blog, *Mastering LLM Techniques: Inference Optimization* (Impact du contexte long sur le KV Cache), Novembre 2023. <https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/>
[^3]: LangChain, *LangGraph*, consulté le 2026-10-10. <https://github.com/langchain-ai/langgraph>
[^4]: Hugging Face, *Agentic RAG with SmolAgents*, 2025. <https://huggingface.co/docs/smolagents/main/examples/rag>
[^5]: Neo4j Developer Blog, *What is agentic RAG? A developer's guide*, Mai 2026. <https://neo4j.com/blog/agentic-ai/what-is-agentic-rag/>
[^6]: OpenHuman, *How memory works*, docs lues le 2026-10-09. Le *pattern* Memory Tree reste applicable dans une implémentation 100 % on-premise indépendante du projet. <https://tinyhumans.gitbook.io/openhuman/features/memory>
[^7]: OWASP GenAI Security Project, *LLM08:2025 Vector and Embedding Weaknesses*. <https://genai.owasp.org/llm-top-10/> ; OWASP GenAI Security Project, *OWASP Top 10 for LLM Applications 2026*, 2026-08-03. <https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/>
[^8]: Crunchy Data, *Row-Level Security for tenants in Postgres / pgvector*. <https://www.crunchydata.com/blog/row-level-security-for-tenants-in-postgres>
[^9]: Qdrant, *Multitenancy*. <https://qdrant.tech/documentation/manage-data/multitenancy/>
[^10]: SYSTRAN, *faster-whisper — High-throughput Whisper inference on CPU and GPU (CTranslate2)*. <https://github.com/SYSTRAN/faster-whisper>
[^11]: Google, *EmbeddingGemma 2*, 2026-10-06. <https://blog.google/innovation-and-ai/technology/developers-tools/embeddinggemma-2/> ; Ollama, *embeddinggemma-2* (tags `270m` 378 Mo, `latest` 1,3 Go), consulté le 2026-10-10. <https://ollama.com/library/embeddinggemma-2> ; NVIDIA, *Nemotron-3-Embed-8B-BF16*, 2026-07-16. <https://huggingface.co/nvidia/Nemotron-3-Embed-8B-BF16>
[^12]: A. Garcia, *sqlite-vss*, consulté le 2026-10-10. <https://github.com/asg017/sqlite-vss>
[^13]: Model Context Protocol, *Key Changes — 2026-07-28*. <https://modelcontextprotocol.io/specification/2026-07-28/changelog>
[^14]: Qdrant, *Releases* (5 août 2026). <https://github.com/qdrant/qdrant/releases> · <https://github.com/qdrant/qdrant/releases/tag/v1.19.2> · Qdrant, *Release v1.20.0*, 22 octobre 2026. <https://github.com/qdrant/qdrant/releases/tag/v1.20.0> ; Milvus, *Releases* (2026-07-29). <https://github.com/milvus-io/milvus/releases> ; Milvus, *GHSA-v48h-wg8v-4qxq* et *GHSA-wmff-wfqp-j3gr*, 2026-11-24. <https://github.com/milvus-io/milvus/security/advisories/GHSA-v48h-wg8v-4qxq> · <https://github.com/milvus-io/milvus/security/advisories/GHSA-wmff-wfqp-j3gr> ; pgvector, *CHANGELOG* (2026-06-17). <https://github.com/pgvector/pgvector/blob/master/CHANGELOG.md>
[^15]: Hugging Face, *smolagents — Releases*, consulté le 2026-10-10. <https://github.com/huggingface/smolagents/releases>
[^16]: IBM, *Granite 4.2 8B*, 2026-08-25. <https://huggingface.co/ibm-granite/granite-4.2-8b> ; Qwen, *Qwen3.8-27B* (mode thinking activable ou non), août 2026. <https://huggingface.co/Qwen/Qwen3.8-27B>
[^17]: Ollama, *API — Generate embeddings*, consulté le 2026-10-10. <https://docs.ollama.com/api/embed>
[^18]: Mistral AI, *Voxtral Mini 4B Realtime 2602*, Hugging Face, février 2026. <https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602>
[^19]: docling-project, *Docling* (README : code sous licence MIT, « Local execution capabilities for sensitive data and air-gapped environments », OCR des PDF scannés, modèles vision-langage dont GraniteDocling, projet hébergé par la LF AI & Data) et *Installation* (installation CPU seule, moteurs d'OCR EasyOCR, Tesseract, RapidOCR, OcrMac et Nemotron OCR), consultés le 2026-11-20. <https://github.com/docling-project/docling> · <https://docling-project.github.io/docling/getting_started/installation/>
[^20]: LightOn, *LightOnOCR-3: High-Performance OCR and Layout Extraction in One Model* et fiche *LightOnOCR-3-0.8B*, 2026-10-08 ; docling-project, *Releases* (2026-11-03) ; IBM, *Granite Docling V2 2B*, consulté le 2026-12-01 ; IBM, *Granite Docling V2: Compact Vision-Language Models for End-to-End Document Conversion* (modèles 2B et 500M, Apache 2.0, Docling), Hugging Face, 2026-11-30. <https://huggingface.co/blog/lightonai/lightonocr-3> · <https://huggingface.co/lightonai/LightOnOCR-3-0.8B> · <https://github.com/docling-project/docling/releases> · <https://huggingface.co/ibm-granite/granite-docling-v2-2b> · <https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models>
[^21]: Sentence Transformers, *Retrieve & Re-Rank*, consulté le 2026-12-08. <https://sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html>
[^22]: Hugging Face, fiches et métadonnées des modèles relevées le 2026-12-08 : `BAAI/bge-reranker-v2-m3` (Apache 2.0, 568 millions de paramètres), `Qwen/Qwen3-Reranker-0.6B`, `-4B` et `-8B`, `jinaai/jina-reranker-v3` (CC BY-NC 4.0). <https://huggingface.co/BAAI/bge-reranker-v2-m3> · <https://huggingface.co/Qwen/Qwen3-Reranker-0.6B> · <https://huggingface.co/jinaai/jina-reranker-v3>
[^23]: QwenLM, *Qwen3-Embedding*, README, tableau « Reranker », consulté le 2026-12-08. <https://github.com/QwenLM/Qwen3-Embedding/blob/main/README.md>
[^24]: ggml-org, *llama.cpp — llama-server README* · vLLM Project, *Scoring models*, v0.34.0 · Hugging Face, *Text Embeddings Inference*, README, consultés le 2026-12-08. <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md> · <https://docs.vllm.ai/en/stable/models/pooling_models/scoring/> · <https://github.com/huggingface/text-embeddings-inference>
[^25]: Ollama, issue 3368 « Reranking models » (2024-03-27) ; aucune occurrence de « rerank » dans `docs/api.md` à la même date. <https://github.com/ollama/ollama/issues/3368>
[^26]: Open WebUI, *Environment Variable Configuration* (`EMBEDDING_MODEL`, `CHUNK_SIZE`, `ENABLE_HYBRID_SEARCH`, `RERANKING_MODEL` et son alias `RAG_RERANKING_MODEL`), consulté le 2026-12-15. <https://docs.openwebui.com/reference/env-configuration>
[^27]: A2A Project, *A2A and MCP* et dépôt `a2aproject/A2A` (2026-05-28) · LiteLLM, *Agent Gateway (A2A Protocol)*, consultés le 2026-12-08. <https://a2a-protocol.org/latest/topics/a2a-and-mcp/> · <https://github.com/a2aproject/A2A> · <https://docs.litellm.ai/docs/a2a>
[^28]: Microsoft, *GraphRAG*, README (« This project is largely in maintenance mode, and won't be accepting new PRs or implementing new features »), licence MIT, consulté le 2026-12-08. <https://github.com/microsoft/graphrag>
[^29]: HKUDS, *LightRAG*, README, v1.5.8 du 2026-11-23, consulté le 2026-12-08. <https://github.com/HKUDS/LightRAG> · Z. Guo et al., *LightRAG: Simple and Fast Retrieval-Augmented Generation*, arXiv:2410.05779. <https://arxiv.org/abs/2410.05779>
[^30]: Mintplex Labs, AnythingLLM v1.21.0, `server/utils/EmbeddingEngines/native/constants.js` (« The default model for AnythingLLM ») et `server/utils/TextSplitter/index.js` (`chunkSize = 1000`) ; issue 4338, « [FEAT]: RAG with Hybrid Search », ouverte ; Sentence Transformers, fiche `all-MiniLM-L6-v2` (`language: en`), consultés le 2026-12-15. <https://github.com/Mintplex-Labs/anything-llm/tree/v1.21.0/server/utils> · <https://github.com/Mintplex-Labs/anything-llm/issues/4338> · <https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2>
[^31]: Hugging Face, métadonnées des fiches `nomic-ai/nomic-embed-text-v1.5` et `mixedbread-ai/mxbai-embed-large-v1` (`language: en`) et `google/embeddinggemma-2` (`language: multilingual`), relevées le 2026-12-15. <https://huggingface.co/nomic-ai/nomic-embed-text-v1.5> · <https://huggingface.co/mixedbread-ai/mxbai-embed-large-v1> · <https://huggingface.co/google/embeddinggemma-2>
[^32]: PostgreSQL, *Row Security Policies*, lu le 2026-12-15. <https://www.postgresql.org/docs/current/ddl-rowsecurity.html>
