---
title: "OpenCode"
description: Agent de code en ligne de commande (MIT), le plus suivi au T4 2026, qui trouve tout seul un modèle local Ollama, LM Studio ou vLLM, mais autorise par défaut toutes ses actions.
sidebar:
  order: 1
last_modified: "2026-12-07"
freshness: volatile
prerequisites:
  - "05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code"
  - "05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop"
---

> [!tip] En bref
> OpenCode est un assistant qui modifie le code d'un projet depuis le terminal, gratuit et ouvert. Il fonctionne avec une IA installée sur votre propre machine, sans compte chez personne. Mais tel qu'il est livré, il exécute ses commandes et modifie vos fichiers sans rien vous demander : il faut le régler avant de le confier à quelqu'un. Cette page dit quoi régler.

## 🔍 Vue d'ensemble rapide

OpenCode est un agent de code en ligne de commande, sous licence MIT, publié par la société Anomaly[^1][^2]. Il lit un dépôt, modifie des fichiers, lance des commandes shell, et s'utilise aussi sans interface : `opencode run` envoie une consigne et rend la réponse dans le terminal, pour un script ou une tâche planifiée[^3]. Il trouve tout seul un serveur [[00-lexique/ollama|Ollama]] local, ainsi que LM Studio et [[00-lexique/vllm|vLLM]] sur leurs ports habituels ; la documentation précise que les modèles d'Ollama apparaissent « sans connexion à un compte »[^4].

> [!warning] Verdict souveraineté
> **✅ Souverain une fois réglé** : modèle local sans compte, rien de documenté qui parte vers l'éditeur avec un modèle local. Mais les permissions par défaut autorisent tout, commandes shell comprises : à restreindre avant tout usage sur un dépôt réel (voir « Réglage minimal » plus bas).

## 💡 Pourquoi ce projet nous intéresse

C'est l'agent de code ouvert le plus suivi au T4 2026 (environ 231 000 étoiles sur GitHub), et le seul de la sélection qui découvre lui-même les serveurs locaux courants, sans fichier de configuration[^1][^4]. Pour un [[00-lexique/agent-custodian|agent custodien]], `opencode run` suffit à brancher une tâche planifiée qui travaille dans une branche et laisse un humain fusionner.

## ✅ Points forts

- Licence MIT, projet très actif (v2.4.5 du 2026-12-04)[^1].
- Modèles locaux par Ollama, LM Studio et vLLM, découverts automatiquement ; tout autre serveur compatible OpenAI par un fournisseur personnalisé[^4].
- Permissions fines, règle par règle : chaque action (lecture, écriture, commande shell, lecture d'une page web, accès hors du projet) peut être autorisée, refusée ou soumise à confirmation, et la dernière règle qui s'applique l'emporte[^5].
- Un agent intégré `plan` explore et propose sans modifier les fichiers du projet[^6].
- Le serveur d'arrière-plan n'écoute que sur la machine locale et demande un mot de passe qu'il génère au premier démarrage[^7].

## ⚠️ Limites et risques

- **Tout est autorisé par défaut.** La politique de base commence par une règle qui autorise toutes les actions sur toutes les ressources ; seule la lecture des fichiers `.env` demande confirmation, et l'accès aux dossiers hors du projet n'est pas demandé non plus[^5].
- **Trois avis de sécurité en 2026**, dont un critique : une page web malveillante pouvait exécuter des commandes sur la machine par une faille de l'interface web (corrigée en 1.1.10) ; un serveur HTTP sans authentification permettait l'exécution de commandes (corrigé en 1.0.216) ; une requête venue d'un autre site pouvait faire installer des paquets npm arbitraires (corrigée en 1.18.22)[^8]. Le serveur intégré est une surface d'attaque : tenir l'outil à jour.
- **Accès à distance à un clic.** `opencode pair --remote` publie OpenCode sur Internet par un tunnel du service tiers OpenTunnel ; la documentation précise qu'aucune règle ne permet de l'interdire. En entreprise, c'est à bloquer au niveau du réseau[^7].
- La qualité dépend du modèle local : un petit modèle rate des modifications ou boucle (voir [[03-stack-logicielle/choose-your-model|Choisir son modèle]]).

## 🔒 Souveraineté et confidentialité

- **Données :** envoyées seulement au fournisseur de modèle configuré.
- **Modèle :** local par Ollama, LM Studio, vLLM ou tout serveur compatible OpenAI[^4].
- **Télémétrie :** la documentation ne décrit aucune collecte de statistiques d'usage ; elle documente seulement l'export des journaux et des traces vers un collecteur OpenTelemetry que vous désignez[^9]. Absence de documentation n'est pas preuve : vérifier par une capture réseau avant un déploiement sensible.
- **Partage de sessions :** le service qui hébergeait les sessions partagées a été retiré le 2026-10-15[^10].
- **Mises à jour :** OpenCode vérifie les nouvelles versions et les signale (`update` vaut `"notify"` par défaut) ; `"disable"` coupe cette vérification[^11].
- **Mode 100 % hors ligne :** possible avec un modèle local déjà téléchargé et la vérification des mises à jour coupée.
- **Verdict :** ✅ souverain une fois les permissions et les mises à jour réglées.

## 🛠️ Réglage minimal

Dans `opencode.jsonc` (à la racine du projet ou dans la configuration de l'utilisateur), demander avant toute commande shell, toute modification, toute lecture web et tout accès hors du projet, puis couper la vérification des mises à jour[^5][^11] :

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "update": "disable",
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "edit", "resource": "*", "effect": "ask" },
    { "action": "webfetch", "resource": "*", "effect": "ask" },
    { "action": "external_directory", "resource": "*", "effect": "ask" }
  ]
}
```

Pour une tâche sans interface, personne ne répond aux demandes de confirmation : faire tourner l'agent dans un conteneur ou une machine virtuelle jetable, sans secret ni accès réseau sortant hors du serveur de modèle, et laisser la revue humaine au moment de la fusion (voir [[05-agents-et-assistants-on-prem/agents-custodiens/workflow-human-in-the-loop|Workflow]]).

## 📊 Maturité du projet

Projet très actif (MIT, environ 231 000 étoiles, plusieurs versions par semaine au T4 2026), passé en version 2 en 2026 : la documentation en ligne décrit la version 2, et certaines options de la version 1 ont changé de nom[^1][^3]. Trois avis de sécurité en 2026, tous corrigés, dont deux sur le serveur intégré[^8].

## 🔗 Voir aussi

- [[05-agents-et-assistants-on-prem/agents-custodiens/agents-de-code|🧰 Agents de code : comparatif]]
- [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/goose|Goose]] · [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/codex-cli|Codex CLI]] · [[05-agents-et-assistants-on-prem/agents-custodiens/solutions/openhands|OpenHands]]
- [[00-lexique/appel-outils|Appel d'outils]] · [[06-mise-en-oeuvre/local-inference-security|🔐 Sécurité de l'inférence locale]]

## 📚 Sources

[^1]: anomalyco, *opencode* (dépôt GitHub : licence MIT, environ 231 000 étoiles, release v2.4.5 du 2026-12-04), consulté le 2026-12-07. <https://github.com/anomalyco/opencode>
[^2]: OpenCode, page d'accueil (« A product of Anomaly »), consultée le 2026-12-07. <https://opencode.ai/>
[^3]: OpenCode Docs, *CLI* (« Use opencode run to submit a prompt without opening the interactive interface »), consulté le 2026-12-07. <https://opencode.ai/docs/cli/>
[^4]: OpenCode Docs, *Providers* (Ollama sondé sur `127.0.0.1:11434`, modèles ajoutés « without an account connection » ; LM Studio et vLLM découverts sur les ports 1234 et 8000 ; fournisseur personnalisé pour les autres serveurs compatibles OpenAI), consulté le 2026-12-07. <https://opencode.ai/docs/providers/>
[^5]: OpenCode Docs, *Permissions* (politique de base : `{ "action": "*", "resource": "*", "effect": "allow" }`, lecture des `.env` soumise à confirmation ; « The default policy allows external_directory » ; « last matching rule wins »), consulté le 2026-12-07. <https://opencode.ai/docs/permissions/>
[^6]: OpenCode Docs, *Agents* (agent `plan` : « Explores and plans without editing normal project files »), consulté le 2026-12-07. <https://opencode.ai/docs/agents/>
[^7]: OpenCode Docs, *Enterprise* (« The background service listens on 127.0.0.1 and requires a password it generates on first start » ; `opencode pair --remote` publie OpenCode par une adresse OpenTunnel sous `opentunnel.xyz` ; « No policy turns remote access off ») et *Web* (« By default the server listens only on localhost »), consultés le 2026-12-07. <https://opencode.ai/docs/enterprise/> · <https://opencode.ai/docs/cli/web/>
[^8]: anomalyco, avis de sécurité GHSA-c83v-7274-4vgp (critique, 2026-01-12, XSS de l'interface web menant à l'exécution de commandes, corrigé en 1.1.10), GHSA-vxw4-wv6m-9hhh (haute, 2026-01-12, serveur HTTP non authentifié, corrigé en 1.0.216) et GHSA-632h-h47v-g4x4 (haute, 2026-09-24, installation de paquets npm par requête intersite, corrigé en 1.18.22), consultés le 2026-12-07. <https://github.com/anomalyco/opencode/security/advisories>
[^9]: OpenCode Docs, *Troubleshooting* (« OpenCode can send its logs and traces to an OpenTelemetry collector or an APM backend that accepts OTLP over HTTP »), consulté le 2026-12-07. <https://opencode.ai/docs/troubleshooting/>
[^10]: anomalyco, commit 9e68770 « chore: retire session sharing backend (#55716) », 2026-10-15. <https://github.com/anomalyco/opencode/commit/9e6877007419dd10b841d6ab600af69dcbba1019>
[^11]: OpenCode Docs, *Config* (« Set update to "disable" to skip them » ; « When omitted, update defaults to "notify" »), consulté le 2026-12-07. <https://opencode.ai/docs/config/>
