---
title: "LiteLLM"
description: Gateway OpenAI-compatible pour router agents et applications vers Ollama, vLLM, cloud providers ou modèles internes.
sidebar:
  order: 4
last_modified: "2026-12-07"
last_verified: "2026-10-10"
verified_by: "Fable 5.1"
verified_hitl: "Damien BECHERINI"
verified_hitl_url: "https://damien.becherini.fr"
---

## 🔍 Vue d'ensemble rapide

LiteLLM est un proxy/gateway open-source (cœur sous licence MIT, fonctions `enterprise/` sous licence commerciale) qui expose une interface compatible OpenAI vers plus de 100 providers au T4 2026 : Ollama, vLLM, OpenAI, Anthropic, Azure, Bedrock, Vertex AI, Hugging Face et d'autres[^1].

## 💡 Pourquoi ce projet nous intéresse

Pour un agent custodien, LiteLLM sert de **couche d'abstraction modèle**. L'agent parle OpenAI-compatible ; l'opérateur décide si la requête part vers Ollama local, vLLM, ou un provider cloud.

Cela évite de réécrire l'agent à chaque changement de modèle.

## ✅ Points forts

- API unifiée pour modèles locaux et cloud[^1].
- Support Ollama/vLLM documenté[^1][^2].
- Proxy central avec clés virtuelles, routage, coûts, logs et guardrails.
- Utile pour migrer progressivement cloud → local.

## ⚠️ Limites et risques

- N'est pas un modèle : il route vers des backends.
- Mauvaise config = fuite vers cloud.
- Logging/observabilité peuvent capturer prompts/réponses si activés sans précaution[^3].
- Ajoute une couche critique à sécuriser : LiteLLM a connu en 2026 une série de failles exploitées, dont quatre inscrites au catalogue KEV de la CISA (CVE-2026-40217, CVE-2026-42208, CVE-2026-42271, CVE-2026-59822, toutes corrigées à partir de la 1.84.0) et une escalade de privilèges critique (GHSA-7hp6-4w63-5g45, CVSS 9.9, un `internal_user` devient `proxy_admin` puis exécute des commandes sur l'hôte ; corrigée en 1.100.4 / 1.101.3 / 1.102.2 / 1.103.1). Au T4 2026, ne jamais déployer une version antérieure à 1.84.0. La 1.100.4 corrige l'escalade de septembre, mais l'avis critique du 2026-10-27 ne corrige que les lignes 1.103 à 1.106 (1.103.10 / 1.104.8 / 1.105.6 / 1.106.5), et l'avis du 2026-11-12 (GHSA-2rwg-2wh4-7c4f, gravité haute, CVSS 7.7 : sur un proxy qui sert au moins un modèle `azure/` ou `azure_ai/` sans `AZURE_API_KEY` ni `AZURE_OPENAI_API_KEY` défini, un utilisateur authentifié lit les variables d'environnement du proxy, dont `LITELLM_MASTER_KEY`) n'est corrigé qu'en 1.106.9 / 1.108.6 / 1.109.1, la ligne 1.107 n'ayant pas de correctif ; en attendant de mettre à jour, bloquer au reverse proxy ses paramètres Entra ID (tenant_id, client_id, client_secret, azure_username, azure_password, azure_scope)[^10]. Au T4 2026, viser au minimum 1.106.12 / 1.108.13 / 1.109.3 / 1.110.2 selon la ligne (sur la ligne 1.106, trois avis du 2026-11-23 ne sont corrigés qu'à partir de la 1.108.0 : activer general_settings.enforce_fallback_model_access: true et bloquer GET /spend/tags et GET /global/activity/cache_hits au reverse proxy, ou passer en 1.108.13)[^11], et 1.111.0 si le proxy authentifie par JWT ou SSO auprès d'un IdP qui laisse les utilisateurs choisir leur adresse e-mail (GHSA-w5h5-479w-p5hx, gravité haute, avis du 2026-11-24 : le repli par e-mail rattache la connexion au compte d'un autre utilisateur, avec son rôle, ses clés et ses équipes ; seule la 1.111.0 est corrigée) ; en attendant, n'émettre que des adresses attribuées et vérifiées par l'administrateur et, en JWT, retirer le mapping `user_email_jwt_field`[^12]. C'est impératif avec une licence Enterprise (GHSA-w4c7-34wj-hqm8, CVSS 10.0 : une requête non authentifiée fait lire au proxy un fichier local, par exemple `/proc/self/environ`, et expose `LITELLM_MASTER_KEY` et les clés des providers ; les déploiements open source sans licence ne sont pas concernés). Dans tous les cas, limiter les sorties réseau du proxy aux endpoints des providers et charger la clé maître depuis un gestionnaire de secrets plutôt que depuis l'environnement du processus[^4][^5][^9].
- Discipline de version : depuis le 2026-06-29, seules les quatre lignes mineures stables les plus récentes reçoivent des correctifs (une mineure par semaine, soit environ un mois de couverture par ligne) — prévoir une mise à jour mensuelle au minimum, une version figée est une version vulnérable[^6].
- Chaîne d'approvisionnement : en mars 2026, deux versions PyPI (1.82.7 et 1.82.8) publiées par un attaquant volaient les secrets de la machine hôte ; l'image Docker officielle n'était pas concernée[^7]. Installer depuis l'image officielle épinglée ou avec des dépendances épinglées par hash, et faire tourner tous les secrets détenus par le proxy si une version compromise a été installée.
- Surface MCP : le proxy embarque aussi une passerelle MCP ; deux de ses failles ont été exploitées en 2026 (CVE-2026-42271, CVE-2026-59822). Si l'agent custodien n'utilise pas MCP via LiteLLM, ne pas exposer ces endpoints[^4].

## 🔒 Souveraineté et confidentialité

- **Données :** transitent par le proxy ; destination selon backend.
- **Modèle :** local si backend Ollama/vLLM local ; cloud si provider cloud.
- **Mémoire :** pas une mémoire applicative, sauf logs/observabilité.
- **Télémétrie/logging :** configurable ; désactiver la journalisation des messages vers des outils d'observabilité tiers pour les données sensibles[^3], et garder le contenu des requêtes dans des journaux locaux chiffrés, en accès restreint (voir [[06-mise-en-oeuvre/local-inference-security|Sécurité de l'inférence locale]]).
- **Mode 100% offline :** oui avec backends locaux.
- **Verdict :** ✅ souverain si configuré local-only ; ⚠️ sinon.

## 🔗 Intégration possible dans ce vault

LiteLLM est la couche cible entre :

- OpenHands / Agent Canvas, ou un agent de code ouvert (voir le [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|comparatif]]) ;
- Ollama/vLLM ;
- politiques de routage ;
- logs locaux ;
- éventuelle bascule cloud de secours.

## 📊 Maturité du projet

Très utilisé comme gateway (plus de 60 000 étoiles GitHub au T4 2026[^1]), LiteLLM publie une ligne mineure par semaine (1.112.2 le 2026-12-04[^8]) et, depuis le 2026-06-29, ne corrige que les quatre lignes mineures stables les plus récentes : chaque ligne reçoit environ un mois de correctifs[^6]. Figer une version n'est donc pas une stratégie viable : prévoir une mise à jour mensuelle au minimum, suivre le flux des advisories GitHub, et versionner/auditer configuration, secrets, logs et règles de routage.

## 🔗 Voir aussi

- [[05-agents-et-assistants-on-prem/agents-custodiens/briques-autour-de-l-agent|🧱 Briques autour de l'agent]] : quand une passerelle est inutile (Ollama seul), llama-swap, Bifrost
- [[00-lexique/litellm|LiteLLM]] · [[00-lexique/vllm|vLLM]] · [[00-lexique/ollama|Ollama]]
- [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité inférence]] · [[06-mise-en-oeuvre/monitoring-inference-stack|📊 Monitoring]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/openhands|OpenHands]] — orchestration agent complète
- [[04-blueprints/scenario-d-datacenter|Scénario D]]

## 📚 Sources

[^1]: LiteLLM GitHub README (« 100+ LLM providers ») et LICENSE (MIT, sauf `enterprise/` sous `enterprise/LICENSE`), lus le 2026-10-09. <https://github.com/BerriAI/litellm>
[^2]: LiteLLM Proxy docs — local proxy, Ollama, vLLM. <https://docs.litellm.ai/docs/proxy_server>
[^3]: LiteLLM Docs, *Logging* — callbacks, OpenTelemetry, `turn_off_message_logging`. <https://docs.litellm.ai/docs/proxy/logging>
[^4]: CISA, *Known Exploited Vulnerabilities Catalog* (flux JSON ; entrées LiteLLM CVE-2026-42208 ajoutée le 2026-05-08, CVE-2026-42271 le 2026-06-08, CVE-2026-59822 le 2026-09-02, CVE-2026-40217 le 2026-11-18 : évasion du bac à sable de `/guardrails/test_custom_code`, avis GHSA-wxxx-gvqv-xp7p, corrigée en 1.83.10), catalogue daté 2026-12-04. <https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json>
[^5]: BerriAI, *GHSA-7hp6-4w63-5g45* (advisory LiteLLM, escalade `internal_user` → `proxy_admin` → exécution de commandes sur l'hôte, CVSS 9.9, versions 1.91.0 → < 1.100.4, corrigé 1.100.4 / 1.101.3 / 1.102.2 / 1.103.1), 2026-09-30. <https://github.com/BerriAI/litellm/security/advisories/GHSA-7hp6-4w63-5g45>
[^6]: LiteLLM, *Version Support Policy* (blog : à partir du 2026-06-29, seules les quatre lignes mineures stables les plus récentes reçoivent des correctifs), 2026-06-20. <https://docs.litellm.ai/blog/version-support>
[^7]: BerriAI, *Issue #24518* (versions PyPI 1.82.7 et 1.82.8 publiées hors CI par un attaquant, vol de secrets de l'hôte ; image Docker du proxy non concernée), 2026-03-24. <https://github.com/BerriAI/litellm/issues/24518>
[^8]: BerriAI, *LiteLLM Releases* (v1.112.2 publiée le 2026-12-04, cadence d'une ligne mineure par semaine), consulté le 2026-12-07. <https://github.com/BerriAI/litellm/releases>
[^9]: BerriAI, *GHSA-w4c7-34wj-hqm8* (advisory LiteLLM critique, CVSS 10.0 : lecture de fichier non authentifiée sur un proxy sous licence Enterprise, exposant `LITELLM_MASTER_KEY` et les clés des providers ; versions affectées < 1.103.10 / < 1.104.8 / < 1.105.6 / < 1.106.5, corrigées en 1.103.10 / 1.104.8 / 1.105.6 / 1.106.5 ; open source sans licence non concerné ; recommandations : clé maître dans un gestionnaire de secrets, `LITELLM_SALT_KEY` distinct, sorties réseau limitées aux providers), 2026-10-27. <https://github.com/BerriAI/litellm/security/advisories/GHSA-w4c7-34wj-hqm8>
[^10]: BerriAI, *GHSA-2rwg-2wh4-7c4f* (advisory LiteLLM, gravité haute : exfiltration de secrets par un utilisateur authentifié via les paramètres Entra ID d'un modèle `azure/` ou `azure_ai/`, lorsque `AZURE_API_KEY` et `AZURE_OPENAI_API_KEY` ne sont pas définis ; corrigé en 1.106.9 / 1.108.6 / 1.109.1 ; contournement : bloquer les six paramètres au reverse proxy), 2026-11-12. <https://github.com/BerriAI/litellm/security/advisories/GHSA-2rwg-2wh4-7c4f>
[^11]: BerriAI, *GHSA-4xm2-x5g5-wc8q* (corrigé en 1.106.12 / 1.108.13 / 1.109.3 / 1.110.2), 2026-11-20 · *GHSA-wpm4-hgr2-xjwr* (fallbacks vers des modèles non autorisés, corrigé en 1.108.0 ; 1.100.0 à 1.106.x protégées seulement avec `enforce_fallback_model_access: true`), *GHSA-fjxr-j47c-4x2x* (`/spend/tags`) et *GHSA-2364-6whj-g7vx* (`/global/activity/cache_hits`), corrigés en 1.108.0, 2026-11-23. <https://github.com/BerriAI/litellm/security/advisories/GHSA-4xm2-x5g5-wc8q> · <https://github.com/BerriAI/litellm/security/advisories/GHSA-wpm4-hgr2-xjwr> · <https://github.com/BerriAI/litellm/security/advisories/GHSA-fjxr-j47c-4x2x> · <https://github.com/BerriAI/litellm/security/advisories/GHSA-2364-6whj-g7vx>
[^12]: BerriAI, *GHSA-w5h5-479w-p5hx* / CVE-2026-93355 (advisory LiteLLM, gravité haute : le repli par e-mail des connexions JWT et SSO peut rattacher une connexion au compte d'un autre utilisateur lorsque l'IdP laisse choisir l'adresse ; versions < 1.111.0, corrigé en 1.111.0 ; contournement : adresses attribuées et vérifiées par l'administrateur, retrait de `user_email_jwt_field` en JWT ; ne définir `LITELLM_EMAIL_FALLBACK_LINKS_ANY_USER=true` qu'avec de telles adresses), 2026-11-24. <https://github.com/BerriAI/litellm/security/advisories/GHSA-w5h5-479w-p5hx>
