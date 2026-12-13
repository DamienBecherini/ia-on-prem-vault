---
title: "🧱 Briques autour de l'agent : passerelle, bac à sable, web, garde-fous"
description: "Ce qu'il faut vraiment autour d'un agent qui tourne avec un modèle local : passerelle de modèles, bac à sable, recherche et lecture du web, garde-fous, observabilité. Ce que le guide recommande, et les projets à ne plus choisir."
sidebar:
  order: 8
last_modified: "2026-12-12"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent"
---

> [!tip] En bref
> Un agent de code avec un modèle local n'a besoin que de deux briques en plus : un endroit fermé où il travaille (bac à sable, sans réseau sauf ce qu'il lui faut) et, s'il doit vérifier des sources, une recherche web auto-hébergée avec un outil qui lit les pages. Une passerelle de modèles, des garde-fous et un outil d'observabilité viennent ensuite, s'ils répondent à un besoin précis. Cette page dit lesquels choisir pour chaque brique, et lesquels ne plus choisir en 2026.

État au 7 décembre 2026. Étoiles GitHub, versions et avis de sécurité relevés ce jour-là ; les réglages par défaut viennent de la documentation de chaque projet, lue à la source. Aucune de ces briques n'a été essayée pour ce guide.

## 🧭 Ce qu'il faut vraiment

| Brique | Nécessaire ? | Choix du guide |
| :-- | :-- | :-- |
| Bac à sable | **Oui**, dès que l'agent lance des commandes | Conteneur rootless sans réseau pour commencer ; machine virtuelle pour un agent qui touche à des données sensibles |
| Recherche et lecture du web | Si l'agent vérifie des sources | SearXNG pour chercher ; Crawl4AI ou Jina Reader pour lire |
| Passerelle de modèles | Non, pour un agent seul | Ollama suffit ; llama-swap pour plusieurs modèles sur un GPU ; [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/litellm\|LiteLLM]] pour mélanger local et cloud |
| Garde-fous | Non, jamais à la place du reste | Un modèle de garde en couche de détection, en plus des règles de [[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent\|🛡️ Sécuriser un agent qui agit]] |
| Observabilité | Non, les journaux du run suffisent au début | Langfuse, Phoenix ou Opik, **télémétrie coupée** |

Le critère des fiches est le même que pour les [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|agents de code]] : projet vivant, licence ouverte, fonctionne avec un modèle local sans compte. Les autres tiennent en une ligne.

## 🔀 Passerelle de modèles

Une passerelle se place entre l'agent et le serveur de modèles : elle regroupe plusieurs modèles derrière une seule adresse, bascule de l'un à l'autre, compte la consommation. Pour **un** agent et **un** serveur local, elle n'apporte rien : [[00-lexique/ollama|Ollama]] parle déjà le format d'OpenAI et celui d'Anthropic (« Ollama supports a subset of the Anthropic Messages API »)[^1], donc la plupart des agents s'y branchent directement. Une passerelle est une couche de plus à tenir à jour : LiteLLM a eu quatre failles inscrites au catalogue des failles exploitées de la CISA en 2026 (voir sa fiche).

| Outil | Licence | Pour qui | À savoir |
| :-- | :-- | :-- | :-- |
| **Ollama seul** | MIT | Un agent, un serveur | API compatibles OpenAI et Anthropic, clé ignorée[^1] |
| **llama-swap** | MIT | Plusieurs modèles sur un seul GPU | Charge à la demande le modèle demandé (llama.cpp, vLLM…) ; « works with any OpenAI and Anthropic API compatible server »[^2] ; v280 du 7 décembre 2026, aucun avis de sécurité, environ 6 400 étoiles |
| [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/litellm\|LiteLLM]] | MIT (dossier entreprise à part) | Mélange de modèles locaux et cloud, budgets par clé | Le plus complet ; nombreuses failles en 2026, mise à jour mensuelle obligatoire (voir la fiche) |
| Bifrost | Apache-2.0 | Alternative à LiteLLM | Fournisseurs Ollama et vLLM ; équilibrage adaptatif, grappe, garde-fous et passerelle MCP réservés à l'offre entreprise ; trois avis en 2026, dont une exécution de code critique (septembre, corrigée en 2.1.0)[^3] |
| Olla | Apache-2.0 | Répartir entre plusieurs serveurs locaux | Ollama, vLLM et llama.cpp ; jeune (environ 350 étoiles)[^4] |
| Agent Router (ex-Envoy AI Gateway), agentgateway, Kong | Apache-2.0 | Qui a déjà Kubernetes ou une passerelle d'API | Lourds pour un agent ; Envoy AI Gateway est devenu Agent Router, projet de l'Agentic AI Foundation[^5] |

## 📦 Bac à sable

[[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]] dit pourquoi isoler l'agent entier et couper son réseau. Reste à choisir l'outil. Les lignes directrices canadiennes donnent l'ordre : « hardware-isolated VMs are recommended instead of containers (e.g., Docker) or user-space kernel sandboxes (e.g., gVisor), which only offer weaker isolation »[^6]. Un conteneur partage le noyau de la machine ; une faille du noyau suffit pour en sortir.

Du plus simple au plus isolé :

| Outil | Isolation | Licence | À savoir |
| :-- | :-- | :-- | :-- |
| **Podman rootless** ou Docker, `--network=none` | Conteneur (noyau partagé) | Apache-2.0 | Le plus simple ; `none` : « the container has no network connectivity »[^7] ; pour un dépôt de code sans données sensibles |
| gVisor | Noyau en espace utilisateur | Apache-2.0 | Se glisse sous Docker ; « runs in userspace », n'est pas une machine virtuelle ; réseau coupable (`--network=none`)[^8] |
| **microsandbox** | MicroVM (KVM) | Apache-2.0 | Sans démon ni compte ; Internet **ouvert** par défaut (réseau local et hôte bloqués), `--no-net` ou liste de domaines ; « still beta software »[^9] |
| E2B auto-hébergé (Embed) | MicroVM Firecracker | Apache-2.0 | Toute la pile sur une machine Linux avec KVM, clé générée sur place, pare-feu de sortie par bac à sable ; plus lourd, pensé pour une API de bacs à sable[^10] |
| Kata Containers, Firecracker | Machine virtuelle légère | Apache-2.0 | Briques de bas niveau : le réseau et la politique sont à construire soi-même |
| Docker Sandboxes (`sbx`) | MicroVM | **Propriétaire** | Gratuit en local, y compris pour un usage commercial ; sortie TCP bloquée sauf règle ; mais code fermé et **compte Docker obligatoire**[^11] |

Pour une isolation sans conteneur, au niveau du processus, `sandbox-runtime` (Apache-2.0) refuse tout réseau par défaut (voir la page sécurité). bubblewrap, qu'il utilise sous Linux, n'est qu'une brique : « bubblewrap is not a complete, ready-made sandbox with a specific security policy »[^12].

## 🌐 Recherche et lecture du web

Chercher ne suffit pas : l'agent doit ensuite lire la page. Le principe et le risque SSRF sont dans [[05-agents-et-assistants-on-prem/agents-custodiens/recherche-web-et-sources|🔍 Recherche Web & Sources]].

| Outil | Rôle | Licence | À savoir |
| :-- | :-- | :-- | :-- |
| **SearXNG** | Recherche (métamoteur) | AGPL-3.0 | Sans compte ni clé d'API, mais les requêtes partent quand même vers les moteurs interrogés, depuis votre instance : inutilisable sur un réseau coupé. À garder derrière un contrôle d'accès. Livré avec le seul format `html` (ajouter `json` pour un agent) et une clé secrète par défaut à remplacer (`SEARXNG_SECRET`) ; son limiteur contre les robots demande une base Valkey. Pas de versions numérotées : mettre à jour régulièrement. Aucun avis de sécurité publié[^13] |
| **Crawl4AI** | Lecture (page → Markdown), extraction par modèle | Apache-2.0 | Ollama possible ; **36 avis de sécurité en 2026**, dont 5 critiques, tous sur son serveur Docker (exécution de code, SSRF) : version 0.9.6 au minimum, jamais exposé, dans le bac à sable de l'agent ; sa recherche web n'existe que dans le cloud[^14] |
| **Jina Reader** | Lecture (page → Markdown) | Apache-2.0 | Une image Docker (`ghcr.io/jina-ai/reader:oss`), sans modèle ; aucune version publiée ni avis ; sa recherche passe par des services tiers[^15] |
| Playwright MCP | Navigateur piloté par l'agent | Apache-2.0 | Pour les pages qui demandent des clics ; « Playwright MCP is **not** a security boundary », et `--allowed-origins` « does not serve as a security boundary and does not affect redirects » : à enfermer dans le bac à sable[^16] |
| Firecrawl | Lecture et exploration de sites | AGPL-3.0 | « The default API is unauthenticated » ; agent, navigateur, captures et actions réservés au cloud ; une exécution de code critique en juillet 2026 (corrigée en 2.11.31)[^17] |
| Browser Use | Agent de navigation | MIT | Ollama possible, mais par défaut modèle et navigateur du cloud de l'éditeur, et statistiques envoyées (`ANONYMIZED_TELEMETRY=false`)[^18] |

## 🧯 Garde-fous

Un garde-fou lit ce qui entre ou sort du modèle et signale une injection, un contenu dangereux, une fuite. C'est un classifieur : il se trompe, et ses auteurs le disent. Meta, pour Prompt Guard 2 : « adversaries may develop sophisticated attacks specifically to bypass detection »[^19] ; pour Llama Guard 4 : il « may be susceptible to adversarial attacks or prompt injection attacks »[^20]. Un garde-fou ajoute une couche de détection ; il ne remplace ni le bac à sable, ni le réseau coupé, ni l'approbation humaine.

| Outil | Ce qu'il détecte | Licence | À savoir |
| :-- | :-- | :-- | :-- |
| **Granite Guardian 4.1** (IBM) | Contenus dangereux, jailbreak, appels d'outils inventés | Apache-2.0 | Page officielle dans la bibliothèque Ollama ; « only trained and tested on English data »[^21] |
| **Qwen3Guard** (Alibaba) | Contenus dangereux, données personnelles, jailbreak | Apache-2.0 | Tailles 0,6B, 4B, 8B ; « supports 119 languages and dialects », donc le français ; vLLM ou SGLang, pas de page Ollama officielle[^22] |
| Prompt Guard 2 (Meta) | Injection de prompt, jailbreak | Licence Llama 4, accès sur demande | Petit classifieur (86M ou 22M), pas un modèle de discussion[^19] |
| NeMo Guardrails (NVIDIA) | Cadre pour enchaîner des contrôles | Apache-2.0 | Ollama intégré ; **statistiques d'usage envoyées par défaut**, `NEMO_GUARDRAILS_NO_USAGE_STATS=1` pour les couper[^23] |
| Pipelock | Proxy de sortie : exfiltration de secrets, injection, SSRF, outils MCP | Apache-2.0 (partie entreprise sous ELv2) | Complète le réseau coupé quand l'agent doit sortir ; jeune, six avis en 2026 ; ses auteurs préviennent que des données peuvent encore partir par un service autorisé[^24] |

Llama Guard 4 n'a pas de page Ollama officielle et son accès est sur demande ; Ollama ne propose que Llama Guard 3.

## 📈 Observabilité : couper la télémétrie

Les trois outils d'observabilité auto-hébergés courants envoient des statistiques à leur éditeur **par défaut**, même installés chez soi. Aucun n'envoie les traces ni les prompts, d'après leur documentation ; mais Langfuse envoie par exemple jusqu'à 30 domaines d'adresses e-mail de ses utilisateurs, avec leur nombre[^25].

| Outil | Licence | Variable pour couper |
| :-- | :-- | :-- |
| Langfuse (ClickHouse depuis janvier 2026) | MIT, dossiers `ee` commerciaux | `TELEMETRY_ENABLED=false` sur tous les conteneurs[^25] |
| Arize Phoenix | Elastic License 2.0 (non libre au sens de l'OSI) | `PHOENIX_TELEMETRY_ENABLED=false`[^26] |
| Opik | Apache-2.0 | `OPIK_USAGE_REPORT_ENABLED=false`[^27] |

L'installation et les tableaux de bord sont dans [[06-mise-en-oeuvre/monitoring-inference-stack|📊 Monitoring de la stack d'inférence]].

## 🚫 À ne plus choisir en 2026

| Projet | Famille | Raison | Constaté le |
| :-- | :-- | :-- | :-- |
| TensorZero | Passerelle | Dépôt archivé en juin 2026, dernière version le 4 juin[^28] | 2026-12-07 |
| Helicone | Passerelle, observabilité | Racheté par Mintlify le 3 mars 2026, « maintenance mode »[^29] | 2026-12-07 |
| Portkey Gateway | Passerelle | Rachat par Palo Alto Networks annoncé le 30 avril 2026 ; aucune version depuis le 12 janvier 2026[^30] | 2026-12-07 |
| Daytona | Bac à sable | Dépôt archivé : « core development has moved to a private codebase »[^31] | 2026-12-07 |
| LLM Guard | Garde-fous | Dépôt archivé en juillet 2026, modèles plus maintenus[^32] | 2026-12-07 |

## 🔗 Voir aussi

- [[05-agents-et-assistants-on-prem/fondations-communes/securiser-un-agent|🛡️ Sécuriser un agent qui agit]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|🧰 Agents de code : comparatif]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/recherche-web-et-sources|🔍 Recherche Web & Sources]]
- [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: Ollama Docs, *Anthropic compatibility* (« Connect Anthropic clients and tools such as Claude Code to Ollama. Ollama supports a subset of the Anthropic Messages API ») et *OpenAI compatibility*, consulté le 2026-12-07. <https://docs.ollama.com/api/anthropic-compatibility> · <https://docs.ollama.com/api/openai-compatibility>
[^2]: mostlygeek, *llama-swap* (README : « On-demand model switching for many local AI servers » ; MIT ; v280 du 2026-12-07 ; aucun avis publié), consulté le 2026-12-07. <https://github.com/mostlygeek/llama-swap>
[^3]: maximhq, *Bifrost* (README : « enterprise deployments unlock advanced capabilities including adaptive load balancing, clustering, guardrails, MCP gateway » ; avis GHSA-86gf-xh3g-rvxq critique et GHSA-2qp8-4xgm-fw6g haut du 2026-09-23, GHSA-w98g-5w9p-p3rc haut du 2026-07-21), consulté le 2026-12-07. <https://github.com/maximhq/bifrost/security/advisories>
[^4]: thushan, *Olla* (Apache-2.0, v0.2.0 du 2026-11-24), consulté le 2026-12-07. <https://github.com/thushan/olla>
[^5]: Agent Router, README (« Envoy AI Gateway is now Agent Router, an Agentic AI Foundation project »), consulté le 2026-12-07. <https://github.com/theagentrouter/agent-router>
[^6]: Institut canadien de sécurité de l'intelligence artificielle (ISDE), *Technical Guidelines for AI Agent Containment*, modifié le 2026-11-30, consulté le 2026-12-07. <https://ised-isde.canada.ca/site/ised/en/technical-guidelines-ai-agent-containment>
[^7]: Podman, *--network* (« none: Create a network namespace for the container but do not configure network interfaces for it, thus the container has no network connectivity »), consulté le 2026-12-07. <https://github.com/containers/podman/blob/main/docs/source/markdown/options/network.md>
[^8]: gVisor, README (« runs in userspace » ; « not a VM ») et *Networking* (`--network=none`), consulté le 2026-12-07. <https://github.com/google/gvisor> · <https://gvisor.dev/docs/user_guide/networking/>
[^9]: superradcompany, *microsandbox* (README : « Microsandbox is still beta software » ; *Networking* : « Sandboxes can reach the public internet by default » ; v0.8.4 du 2026-11-30), consulté le 2026-12-07. <https://github.com/superradcompany/microsandbox>
[^10]: E2B, *runtime* (« The runtime needs Linux with KVM ») et *Embed* (toute la pile « on a single machine » ; « Nothing leaves the node »), consulté le 2026-12-07. <https://github.com/e2b-dev/runtime>
[^11]: Docker Docs, *Docker Sandboxes* (« The sbx CLI and local sandbox compute are free to use, including for commercial work »), *FAQ* (« Why do I need to sign in? ») et *Default security posture* (« All outbound TCP traffic […] is blocked unless an explicit rule allows the destination ») ; licence « Proprietary » (dépôt docker/sbx-releases), consulté le 2026-12-07. <https://docs.docker.com/ai/sandboxes/> · <https://github.com/docker/sbx-releases>
[^12]: containers, *bubblewrap*, README, consulté le 2026-12-07. <https://github.com/containers/bubblewrap>
[^13]: SearXNG, `searx/settings.yml` (`formats: - html` ; `secret_key: "ultrasecretkey"`), *Limiter* (« The limiter requires a Valkey database »), *How to update* (« each commit to the master branch is a release ») et avis du dépôt, consultés le 2026-12-12. <https://github.com/searxng/searxng/blob/master/searx/settings.yml> · <https://docs.searxng.org/admin/searx.limiter.html> · <https://docs.searxng.org/admin/update-searxng.html>
[^14]: unclecode, *Crawl4AI*, avis de sécurité (36 publiés en 2026, dont 5 critiques ; dernier lot corrigé en 0.9.6 le 2026-11-20) et README (recherche `/search`, `/serp`, `/answer` dans le cloud), consulté le 2026-12-07. <https://github.com/unclecode/crawl4ai/security/advisories>
[^15]: Jina AI, *Reader*, README (image `ghcr.io/jina-ai/reader:oss`), consulté le 2026-12-07. <https://github.com/jina-ai/reader>
[^16]: Microsoft, *Playwright MCP*, README, consulté le 2026-12-07. <https://github.com/microsoft/playwright-mcp>
[^17]: Firecrawl, *SELF_HOST.md* (« The default API is unauthenticated ») et *Self-hosting* (« Use Firecrawl Cloud » pour Agent, Browser, interact) ; avis GHSA-7843-ffpq-5f9p (critique, 2026-07-29, corrigé en 2.11.31), consulté le 2026-12-07. <https://github.com/firecrawl/firecrawl/blob/main/SELF_HOST.md> · <https://docs.firecrawl.dev/contributing/self-host>
[^18]: Browser Use, README (modèle `bu-4.0` et navigateur du cloud par défaut ; `ANONYMIZED_TELEMETRY=false`), consulté le 2026-12-07. <https://github.com/browser-use/browser-use>
[^19]: Meta, *Llama Prompt Guard 2*, fiche du modèle 86M, consulté le 2026-12-07. <https://github.com/meta-llama/PurpleLlama/blob/main/Llama-Prompt-Guard-2/86M/MODEL_CARD.md>
[^20]: Meta, *Llama Guard 4*, fiche du modèle, consulté le 2026-12-07. <https://github.com/meta-llama/PurpleLlama/blob/main/Llama-Guard4/12B/MODEL_CARD.md>
[^21]: IBM, *granite-guardian-4.1-8b* (fiche du modèle, Apache-2.0) et Ollama, *granite4.1-guardian*, consulté le 2026-12-07. <https://huggingface.co/ibm-granite/granite-guardian-4.1-8b> · <https://ollama.com/library/granite4.1-guardian>
[^22]: Qwen, *Qwen3Guard-Gen-8B* (fiche du modèle : « Qwen3Guard-Gen supports 119 languages and dialects » ; `vllm>=0.9.0`), consulté le 2026-12-07. <https://huggingface.co/Qwen/Qwen3Guard-Gen-8B>
[^23]: NVIDIA, *NeMo Guardrails*, README (« Set `NEMO_GUARDRAILS_NO_USAGE_STATS=1` to opt out. This does not disable configured model or guardrail service calls »), consulté le 2026-12-07. <https://github.com/NVIDIA/NeMo-Guardrails>
[^24]: PipeLab, *Pipelock*, README (« data can still leave through an approved service ») ; six avis publiés en 2026, consulté le 2026-12-07. <https://github.com/pipelab-org/pipelock>
[^25]: Langfuse, *Telemetry* (« Up to 30 email domains from the local `users` table with user counts » ; `TELEMETRY_ENABLED=false`) et *Langfuse joins ClickHouse* (2026-01-16), consulté le 2026-12-07. <https://langfuse.com/self-hosting/telemetry> · <https://langfuse.com/blog/joining-clickhouse>
[^26]: Arize AI, *Phoenix*, README (section Telemetry, `PHOENIX_TELEMETRY_ENABLED=false` ; Elastic License 2.0), consulté le 2026-12-07. <https://github.com/Arize-ai/phoenix>
[^27]: Comet, *Opik : Anonymous usage statistics* (« enabled by default » ; `OPIK_USAGE_REPORT_ENABLED`), consulté le 2026-12-07. <https://www.comet.com/docs/opik/self-host/configure/anonymous_usage_statistics>
[^28]: TensorZero, dépôt GitHub (archivé ; dernière version 2026.6.0 du 2026-06-04), consulté le 2026-12-07. <https://github.com/tensorzero/tensorzero>
[^29]: Mintlify, *Mintlify acquires Helicone* (2026-03-03 : « Helicone will continue operating in maintenance mode »), consulté le 2026-12-07. <https://mintlify.com/blog/mintlify-acquires-helicone>
[^30]: Palo Alto Networks, *Palo Alto Networks to Acquire Portkey* (2026-04-30) ; Portkey, dernière version v1.15.2 du 2026-01-12, consulté le 2026-12-07. <https://www.paloaltonetworks.com/company/press/2026/palo-alto-networks-to-acquire-portkey-to-secure-the-rise-of-ai-agents> · <https://github.com/Portkey-AI/gateway/releases>
[^31]: Daytona, README (« As of June 2026, Daytona's core development has moved to a private codebase. This repository will receive no further updates, fixes, or releases. »), consulté le 2026-12-07. <https://github.com/daytonaio/daytona>
[^32]: Protect AI, *LLM Guard*, README (« This project and its associated models on Hugging Face are no longer under active development or maintained »), dernier commit le 2026-07-08, consulté le 2026-12-07. <https://github.com/protectai/llm-guard>
