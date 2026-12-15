---
title: "📚 Le guide"
description: "Présentation du guide Zero to Hero sur l'IA auto-hébergée : à qui il s'adresse, ce qu'il couvre, comment ses informations sont sourcées et sous quelle licence il est publié."
last_modified: "2026-12-15"
---

> [!tip] En bref
> Ce guide explique comment faire fonctionner des modèles d'IA sur vos propres machines plutôt que chez un fournisseur en ligne. Il vous aide à choisir le bon matériel et à décider si cette voie est rentable pour vous. Il est gratuit et libre de réutilisation, en français et en anglais.

## À qui il s'adresse

- **Aux dirigeants et responsables** qui se demandent si l'IA locale répond à leurs contraintes de confidentialité et de coût. Chaque article s'ouvre sur un résumé sans jargon.
- **Aux développeurs et administrateurs** qui découvrent l'IA locale ou la déploient. Le corps des articles reste technique, et chaque terme renvoie à sa fiche de [[00-lexique/ai-glossary|lexique]].
- **À toute personne** qui utilise un assistant d'IA en ligne et se demande ce que deviennent ses conversations, ou qui veut garder la main sur ses données plutôt que de la laisser aux grands fournisseurs. Le chapitre [[07-confidentialite/index|Confidentialité]], le lexique et le résumé en tête de chaque article se lisent sans bagage technique.

## Ce qu'il couvre

| Partie | Ce que vous y trouvez | Pour commencer |
| :-- | :-- | :-- |
| Fondations | Pourquoi la mémoire décide de tout | [[01-fondations/journey-of-a-prompt\|Le voyage d'un prompt]] |
| Matériel | PC, Mac, stations et serveurs GPU | [[02-materiel/index\|Index du matériel]] |
| Stack logicielle | Moteurs, modèles, clusters, RAG, ajustement fin | [[03-stack-logicielle/choose-your-model\|Choisir son modèle]] |
| Blueprints | Quatre scénarios, du poste de développeur au datacenter | [[04-blueprints/tco-comparison\|Comparaison des coûts]] |
| Agents et assistants | Les IA qui exploitent vos données ou agissent pour vous | [[05-agents-et-assistants-on-prem/index\|Vue d'ensemble]] |
| Mise en œuvre | Installer, tester, surveiller, sécuriser | [[06-mise-en-oeuvre/getting-started-with-ollama\|Démarrer avec Ollama]] |
| Confidentialité | Où vont vos données en ligne, ce que vaut une garantie, ce qui se vend | [[07-confidentialite/index\|Vue d'ensemble]] |

Le guide compte plus de 120 pages par langue, dont une grande partie de fiches de lexique. Il se lit comme un jardin numérique, en suivant les liens. L'[[00-index|index]] propose un parcours pour les débutants et un tableau pour choisir un scénario.

## Comment il est écrit

Les pages sont rédigées par des agents IA, sous la direction d'un auteur humain qui fixe le plan et la ligne éditoriale. Quatre règles encadrent ce travail :

- **Pas de chiffre sans source.** Toute valeur chiffrée s'appuie sur une source fiable et datée. Une vidéo ou un forum peut donner une piste, jamais une référence.
- **Chaque modification est relue.** Elle passe par une pull request que l'auteur fusionne lui-même.
- **Les dates sont visibles.** Le bas de chaque page indique sa dernière modification et, lorsqu'elle a été auditée, sa dernière vérification.
- **Les informations périssables sont suivies.** Les affirmations qui vont vieillir sont inscrites sur une liste, avec une date de nouvelle vérification.

Le processus de mise à jour est détaillé dans [[projet/how-it-works|Comment ça marche]].

## Licence et réutilisation

Le contenu est dédié au domaine public ([CC0 1.0](https://github.com/DamienBecherini/ia-on-prem-vault/blob/main/LICENSE)) : vous pouvez le copier, l'adapter et le réutiliser, y compris commercialement, sans demander d'autorisation. Le code des scripts est sous [licence MIT](https://github.com/DamienBecherini/ia-on-prem-vault/blob/main/LICENSE-CODE).

Les corrections sourcées sont bienvenues, sous forme d'[issue ou de pull request](https://github.com/DamienBecherini/ia-on-prem-vault).

**Dépôt GitHub :** [DamienBecherini/ia-on-prem-vault](https://github.com/DamienBecherini/ia-on-prem-vault)
