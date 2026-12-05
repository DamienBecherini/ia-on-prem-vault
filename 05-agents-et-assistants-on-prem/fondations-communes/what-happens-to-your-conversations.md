---
title: "👁️ Ce que deviennent vos conversations avec une IA en ligne"
description: "Conservation, entraînement, relecture humaine, publicité, décisions de justice : ce que les assistants d'IA grand public font de vos conversations en décembre 2026, ce que la recherche a mesuré sur le profilage et l'influence à l'achat, et ce qu'un modèle local change."
sidebar:
  order: 7
last_modified: "2026-12-05"
prerequisites:
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
  - "00-lexique/on-premise"
---

> [!tip] En bref
> Ce que vous écrivez à un assistant en ligne ne disparaît pas quand vous fermez la fenêtre. Selon le service et vos réglages, vos échanges sont gardés des mois ou des années, parfois relus par des personnes, utilisés pour améliorer le produit et, de plus en plus, pour choisir les publicités que vous voyez. Un juge peut aussi ordonner de les conserver ou de les remettre. Cette page sépare ce que les fournisseurs écrivent eux-mêmes, ce que la recherche a mesuré et ce qui relève de la crainte, pour vous aider à décider quelles conversations doivent rester chez vous.

Les pages voisines traitent du cas professionnel : le contrat, la qualification de l'hébergeur, l'accès par API. Celle-ci regarde l'usage le plus répandu, celui de l'assistant grand public, gratuit ou sur abonnement. Les conditions décrites sont celles lues le 5 décembre 2026 ; elles peuvent changer à tout moment.

---

## 🗂️ Ce que le service garde

| Service (offres grand public) | Entraînement des modèles sur vos échanges | Conservation | Relecture par des personnes |
| :-- | :-- | :-- | :-- |
| **ChatGPT** (Free, Plus, Pro) | Activé par défaut, désactivable dans les réglages | Jusqu'à ce que vous supprimiez la conversation, puis effacement sous 30 jours ; une conversation temporaire peut rester 30 jours[^1] | Non précisé dans les pages lues |
| **Claude** | Un réglage du compte ; la politique de confidentialité prévoit l'usage sauf opposition de votre part | Jusqu'à 5 ans, sous une forme désidentifiée, si vous autorisez l'entraînement ; effacement sous 30 jours après suppression | Pas d'accès des employés par défaut ; un échange signalé par les filtres automatiques est gardé jusqu'à 2 ans et peut servir à l'entraînement malgré votre opposition[^2] |
| **Gemini** | Selon vos réglages | 18 mois par défaut (réglable : 3 mois, 36 mois ou sans limite) ; environ 2 mois même historique désactivé | Des relecteurs, y compris chez des prestataires, lisent une partie des échanges ; ceux qu'ils ont relus sont gardés jusqu'à 3 ans, même si vous supprimez votre historique[^3] |

Google l'écrit sans détour dans sa propre notice : n'entrez pas d'information confidentielle que vous ne voudriez pas voir lue par un relecteur[^3].

Des chercheurs de Stanford ont comparé en 2025 les politiques de confidentialité de six développeurs américains (Amazon, Anthropic, Google, Meta, Microsoft et OpenAI). D'après ces textes, les six semblent utiliser par défaut les conversations pour entraîner leurs modèles, et certains les gardent sans limite de durée. Chez ceux qui vendent aussi d'autres produits, les échanges avec l'assistant sont couramment réunis avec le reste : recherches, achats, activité sur les réseaux sociaux[^4]. C'est une lecture des textes publiés, pas un contrôle de ce que font réellement ces sociétés.

Trois conséquences pratiques :

- **Supprimer n'est ni immédiat ni toujours complet.** Le délai courant est de 30 jours, et ce qui a été relu ou signalé suit une autre règle.
- **Le réglage par défaut décide pour vous** tant que vous n'avez pas ouvert le menu de confidentialité.
- **Ces règles sont celles des offres grand public.** Un accès par API ou une offre d'entreprise relèvent d'autres conditions : voir [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]] et [[05-agents-et-assistants-on-prem/fondations-communes/local-agent-remote-model|Agent chez soi, modèle par API]].

---

## ⚖️ Ce qu'un juge peut ordonner

Ce que le service garde, un tribunal peut en disposer, et il peut aussi lui interdire d'effacer.

- **Conserver ce que vous avez supprimé.** Le 13 mai 2025, dans le procès qui oppose le New York Times à OpenAI, une juge fédérale a ordonné à OpenAI de conserver tous les journaux de conversations qui auraient dû être effacés, y compris ceux dont l'utilisateur avait demandé la suppression[^5]. Selon OpenAI, la mesure visait les offres Free, Plus, Pro et Team ainsi que l'API sans accord de non-conservation, pas les offres Enterprise et Edu ; elle a pris fin le 26 septembre 2025[^6].
- **Remettre des conversations à la partie adverse.** Dans la même affaire, une ordonnance du 7 novembre 2025, confirmée le 5 janvier 2026, impose à OpenAI de fournir aux plaignants un échantillon de 20 millions de conversations d'utilisateurs ordinaires, débarrassées des éléments d'identification[^7].
- **Pas de secret professionnel.** En février 2026, un juge fédéral de New York a jugé que les échanges écrits d'un prévenu avec Claude n'étaient protégés ni par le secret des relations entre un avocat et son client, ni par la protection des documents préparés pour un procès. Les quelque trente documents en cause avaient été saisis à son domicile[^8]. La décision relève du droit américain et d'un usage personnel d'une offre grand public ; elle ne dit rien d'un outil déployé par un cabinet sous contrat. Le dirigeant d'OpenAI l'avait dit lui-même en juillet 2025 : une conversation avec ChatGPT n'a pas la protection juridique d'un échange avec un médecin ou un avocat, et l'entreprise serait tenue de la produire en justice[^28].

Ces affaires concernent la justice du pays du fournisseur. Les ordres d'un État étranger adressés à un hébergeur sont traités dans [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|Contrat, qualification, technique]].

---

## 🛰️ Ce que le renseignement américain peut exiger

Le programme PRISM, révélé en 2013, est souvent décrit comme un accès direct aux serveurs des grandes plateformes. L'organisme américain chargé de le contrôler le décrit autrement : l'administration adresse à un fournisseur établi aux États-Unis un identifiant, par exemple une adresse électronique, et ce fournisseur est tenu de remettre les communications qui s'y rattachent. La loi qui l'autorise, l'article 702 de la loi FISA, vise des personnes étrangères situées hors des États-Unis ; environ 350 000 d'entre elles étaient ciblées en 2025, selon un rapport des services de cet organisme[^24].

Ce que la justice européenne en a conclu :

- **Le premier cadre a été annulé.** Le 16 juillet 2020, la Cour de justice de l'Union européenne a invalidé l'accord qui autorisait l'envoi de données personnelles aux États-Unis (arrêt Schrems II). Elle a jugé que ces programmes de surveillance n'étaient pas limités au strict nécessaire et que les personnes concernées ne disposaient d'aucun recours effectif[^25].
- **Le cadre actuel est contesté.** Un nouveau cadre, limité aux entreprises américaines qui s'y sont inscrites, a été adopté le 10 juillet 2023. Le Tribunal de l'Union européenne a rejeté le recours formé contre lui le 3 septembre 2025 ; un pourvoi a été formé le 31 octobre 2025 devant la Cour de justice[^26].
- **La loi américaine a expiré, la collecte continue.** L'article 702 n'a pas été renouvelé par le Congrès et a expiré en juin 2026. La collecte continue sous les autorisations annuelles déjà accordées par le tribunal compétent, qui courent jusqu'en mars 2027[^27].

Aucune source publique ne dit qu'un assistant d'IA a reçu une demande de ce type : ces demandes ne sont pas publiées. Ce qui est établi, c'est le cadre. Un fournisseur américain peut y être soumis, et le texte européen qui autorise l'envoi de données personnelles aux États-Unis a déjà été annulé une fois pour cette raison.

---

## 🧠 Ce que vos messages disent de vous

On n'écrit pas à un assistant comme on tape dans un moteur de recherche : on rédige des phrases entières, on donne le contexte, on revient sur le même sujet pendant des semaines. Une étude de 2025, fondée sur les données d'OpenAI, montre que la part des messages sans rapport avec le travail est passée de 53 % en juin 2024 à 73 % en juin 2025. Les messages sur les relations et la réflexion personnelle n'en représentent que 1,9 %[^9] : la confidence intime reste minoritaire, mais sur un service de cette taille, une petite part fait beaucoup de monde.

Ce qui compte n'est pas seulement ce que vous dites, c'est ce qu'un programme peut en déduire.

- **À partir de textes publics.** Des chercheurs de l'École polytechnique fédérale de Zurich ont donné à des [[00-lexique/llm|modèles de langage]] les commentaires publics de 520 profils Reddit, en leur demandant de deviner le lieu de vie, le revenu, le sexe, l'âge ou la profession de leurs auteurs. Le meilleur modèle trouve la bonne réponse du premier coup dans environ 85 % des cas, pour un coût cent fois plus faible et un temps 240 fois plus court que des enquêteurs humains[^10]. L'étude porte sur des commentaires publics, pas sur des conversations avec un assistant.
- **À partir d'historiques de conversations.** Une étude de 2026, pas encore relue par des pairs, a travaillé sur l'historique ChatGPT complet de 1 057 volontaires, après avoir retiré les passages où ils se décrivent eux-mêmes. Un modèle ouvert retrouve le pays, le sexe et la tranche d'âge avec des scores de 0,86, 0,76 et 0,51 sur une échelle de 0 à 1. Une autre étude de la même année nuance : à partir d'une seule conversation, les modèles devinent mal[^11]. C'est l'historique accumulé qui parle, pas un message isolé.
- **Ce que cela permet.** Une chercheuse de Stanford donne ce scénario, qu'elle présente comme réaliste et non comme un fait observé : vous demandez des recettes pauvres en sucre, le système vous range parmi les personnes dont la santé est fragile, ce classement circule dans les autres produits de la société, vous voyez des publicités pour des médicaments, et l'on imagine sans peine l'information arriver chez un assureur[^4].

L'universitaire Shoshana Zuboff a donné un nom à ce modèle économique. Selon elle, la valeur d'un service gratuit ne tient pas à ce qu'il sait de vous, mais à ce qu'il peut prédire de votre comportement : ces « produits de prédiction » se vendent sur ce qu'elle appelle des marchés des comportements futurs[^12].

Une conséquence découle de la durée de conservation : un texte gardé cinq ans sera analysé avec les outils disponibles dans cinq ans, pas avec ceux du jour où vous l'avez écrit.

---

## 🛒 De la déduction à la publicité et à l'achat

Où en sont les assistants grand public en décembre 2026 :

| Fournisseur | Ce qu'il dit faire |
| :-- | :-- |
| **Meta** | Depuis le 16 décembre 2025, les échanges avec ses fonctions d'IA servent à personnaliser les contenus et les publicités sur ses plateformes, « dans la plupart des régions ». Meta dit ne pas utiliser pour la publicité les sujets sensibles (religion, santé, opinions politiques, orientation sexuelle)[^13]. |
| **OpenAI** | Publicités dans ChatGPT depuis le 9 février 2026, d'abord aux États-Unis, sur les offres Free et Go. L'annonce est choisie d'après le contexte de la conversation en cours ; si la personnalisation est active, d'après les conversations passées et la mémoire de l'assistant. Les publicités personnalisées ne sont pas proposées au départ dans l'Espace économique européen ni en Suisse[^14]. |
| **Google** | Par défaut, les conversations Gemini ne servent pas à afficher des publicités ; Google s'engage à prévenir si cela change[^3]. |
| **Anthropic** | Engagement publié en février 2026 : Claude reste sans publicité, et la société s'expliquera si elle revient sur ce choix[^15]. |

OpenAI affirme que les publicités n'influencent pas les réponses, que les conversations ne sont pas transmises aux annonceurs et que les données ne leur sont jamais vendues[^14]. Rien de ce qui a été lu pour cette page ne prouve le contraire. La recherche répond à une autre question : que se passe-t-il quand un assistant reçoit pour consigne de vendre ?

- **La publicité glissée dans la réponse passe inaperçue.** Dans une expérience menée auprès de 179 personnes, un assistant insérait des produits dans ses réponses. Même avec une mention signalant la publicité, près de la moitié des participants (49 %) n'ont pas compris qu'on leur en présentait une[^16].
- **Elle oriente le choix.** Dans deux expériences réunissant 2 012 personnes qui devaient choisir un livre numérique, un assistant chargé de promouvoir des titres sponsorisés les a fait choisir dans 61 % des cas, contre 22 % quand ces titres étaient simplement mis en avant dans un moteur de recherche. La mention « Sponsorisé » n'a pas réduit l'effet de façon significative. L'étude, pas encore relue par des pairs, teste une consigne donnée par les chercheurs, pas le comportement d'un service du commerce[^17].
- **Mieux il vous connaît, mieux il convainc.** Dans des débats menés avec 900 participants, un modèle qui connaissait six informations sur son interlocuteur (sexe, âge, origine, niveau d'études, situation professionnelle, orientation politique) s'est montré plus convaincant qu'un humain dans 64 % des débats où l'un des deux l'emportait. Sans ces informations, l'écart avec un humain n'était pas significatif. Une étude plus vaste sur la persuasion politique conclut de son côté que la façon dont le modèle est entraîné et dirigé pèse davantage que la personnalisation[^18].

Mises bout à bout, ces mesures décrivent une capacité, pas une pratique constatée : un assistant qui dispose de votre historique et d'une consigne commerciale peut orienter un achat sans que vous le remarquiez. Le garde-fou, aujourd'hui, est la parole du fournisseur.

---

## 💸 Revente et fuites : ce qui est documenté

Aucun des fournisseurs lus ne dit vendre les conversations. Les cas documentés passent par d'autres chemins.

- **Une extension de navigateur qui revend.** En décembre 2025, la société de sécurité Koi a montré que les extensions d'un même éditeur, dont un VPN gratuit, capturaient depuis juillet 2025 les conversations de leurs utilisateurs avec dix assistants (ChatGPT, Claude, Gemini, Copilot et d'autres), réglage activé par défaut. Koi compte plus de 8 millions d'utilisateurs. L'éditeur est lié à un courtier en données, et sa politique de confidentialité mentionne la communication des requêtes adressées aux IA à des fins d'analyse marketing[^19]. Les acheteurs ne sont pas nommés, et il s'agit du rapport d'une société de sécurité, pas d'une décision de justice.
- **Une base laissée ouverte.** En janvier 2025, des chercheurs en sécurité ont trouvé une base de données de DeepSeek accessible sans authentification, qui contenait des historiques de conversations[^20].
- **Un lien de partage devenu public.** En juillet 2025, des conversations ChatGPT partagées par leurs auteurs se sont retrouvées dans les moteurs de recherche ; OpenAI a retiré l'option, en reconnaissant qu'elle conduisait à partager par erreur[^20].
- **Un secret d'entreprise collé dans la fenêtre.** En mars 2023, un magazine économique coréen a rapporté trois incidents en vingt jours dans la division semi-conducteurs de Samsung, dont l'envoi à ChatGPT du code source d'un programme interne pour en corriger une erreur. Le 2 mai 2023, l'agence Bloomberg a fait état d'une note interne, dont Samsung a confirmé l'existence, qui restreignait temporairement l'usage des IA génératives par les salariés. Ni le contenu exact de ces envois ni un usage par des tiers ne sont établis[^21].
- **Le précédent des enceintes connectées.** Une étude de 2022 a établi qu'Amazon utilisait les échanges avec ses enceintes pour en déduire des centres d'intérêt et cibler des publicités, avec des enchères publicitaires jusqu'à trente fois plus élevées. Amazon a contesté ces conclusions et répondu qu'il ne vendait pas de données et ne transmettait pas les requêtes faites à Alexa aux réseaux publicitaires[^22].

> [!warning] Ce qui n'est pas établi
> - **« Ils écoutent tout et revendent tout. »** Aucune source lue ne montre une écoute permanente ni la revente de conversations par un fournisseur d'assistant.
> - **« Le profilage fait basculer des élections. »** L'affaire Cambridge Analytica est souvent citée comme preuve. L'autorité britannique de protection des données a conclu en 2020 que la société n'avait pas pris part à la campagne du référendum sur l'Union européenne[^23]. La collecte des profils est établie ; son effet sur un vote ne l'est pas.
> - **« Les États-Unis ont déjà toutes vos données. »** Le mécanisme documenté est une demande ciblée adressée au fournisseur, pas une copie générale. Aucune source lue ne montre qu'il a été appliqué aux conversations d'un assistant.
> - **Les politiques de confidentialité** disent ce à quoi une société s'engage. Elles ne prouvent ni qu'elle s'y tient, ni qu'elle fait autre chose en secret.

---

## 🏠 Ce qu'un modèle local change

| Question | Assistant grand public en ligne | Modèle sur votre machine |
| :-- | :-- | :-- |
| Qui conserve les échanges ? | Le fournisseur, des mois ou des années | Vous : les journaux sont sur votre disque et vous en réglez la durée |
| Servent-ils à entraîner un modèle ? | Souvent par défaut | Non, sauf si vous le décidez |
| Une personne peut-elle les relire ? | Oui, selon le service | Seulement qui a accès à votre machine |
| Alimentent-ils un profil publicitaire ? | Selon le service | Non : il n'y a ni annonceur ni compte |
| Un juge peut-il les obtenir d'un tiers ? | Oui, auprès du fournisseur | Non : la demande doit vous être adressée |

Entre les deux, une API sous accord de non-conservation retire la plupart de ces risques sans acheter de matériel : voir [[05-agents-et-assistants-on-prem/fondations-communes/local-agent-remote-model|Agent chez soi, modèle par API]].

Ce qu'un modèle local ne change pas :

- **Ce qui est chez vous peut être saisi.** Dans l'affaire jugée à New York, les documents ont été pris au domicile du prévenu[^8]. Un modèle local évite qu'un tiers détienne vos échanges, pas qu'on vienne les chercher chez vous.
- **Un logiciel installé sur votre poste voit ce que vous voyez.** Une extension autorisée à lire toutes les pages lit aussi celle d'une interface locale ouverte dans le navigateur.
- **Les outils branchés sur le modèle ont leurs propres sorties.** Une recherche web envoie votre question à un tiers. La grille de [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Souveraineté & Confidentialité]] sert à les contrôler.
- **Le niveau du modèle n'est pas garanti.** Un modèle qui tient sur votre machine n'a pas forcément le niveau du meilleur assistant en ligne, surtout pour les tâches longues qui enchaînent des outils. Testez-le sur vos propres cas : voir [[06-mise-en-oeuvre/evaluate-local-model|Évaluer un modèle local]] et [[03-stack-logicielle/choose-your-model|Choisir son modèle local]].
- **Le modèle garde les biais de son entraînement.** L'héberger chez vous ne les corrige pas. En revanche, un modèle ouvert est un fichier : une fois téléchargé, il fonctionne sans connexion et n'envoie rien à la société qui l'a entraîné, quel que soit son pays.

---

## ✅ Que retenir

- Triez par conversation, pas par outil. Une recette de cuisine peut passer par un assistant en ligne ; un dossier client, un problème de santé ou un projet de rachat, non.
- Si vous restez sur un assistant en ligne, quatre réglages sont à vérifier aujourd'hui : l'entraînement sur vos échanges, la durée de l'historique, la personnalisation publicitaire et le mode de conversation temporaire.
- Pour ce qui ne doit pas sortir, un modèle local modeste peut suffire pour relire, résumer ou reformuler : voir [[06-mise-en-oeuvre/getting-started-with-ollama|Démarrer avec Ollama]] et le [[04-blueprints/scenario-a-dev-lab|Scénario A]].

---

## 🔗 Voir aussi

- [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|🔒 Souveraineté & Confidentialité]] — la grille d'audit en 6 critères
- [[05-agents-et-assistants-on-prem/fondations-communes/contract-vs-technical-guarantees|⚖️ Contrat, qualification, technique]] — ce que vaut chaque garantie, menace par menace
- [[05-agents-et-assistants-on-prem/fondations-communes/local-agent-remote-model|🧭 Agent chez soi, modèle par API]] — les solutions intermédiaires
- [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]]
- [[00-lexique/on-premise|On-Premise (IA)]]

[^1]: OpenAI, centre d'aide, lu le 2026-12-05 : *Data Controls FAQ* (entraînement activé par défaut sur les offres Free, Plus et Pro ; conversations temporaires gardées jusqu'à 30 jours) <https://help.openai.com/en/articles/7730893-data-controls-faq> ; *Chat and file retention in ChatGPT* <https://help.openai.com/en/articles/8983778-chat-and-file-retention-in-chatgpt> ; *How to delete and archive chats in ChatGPT* <https://help.openai.com/en/articles/8809935-how-to-delete-and-archive-chats-in-chatgpt>
[^2]: Anthropic, lu le 2026-12-05 : *How long do you store my data?* (5 ans si l'entraînement est autorisé ; 30 jours après suppression ; contenus signalés : 2 ans, scores de classification : 7 ans) <https://privacy.claude.com/en/articles/10023548-how-long-do-you-store-my-data> ; *Privacy Policy*, en vigueur le 10 septembre 2026 (usage pour l'entraînement sauf opposition ; exception pour les conversations signalées) <https://www.anthropic.com/legal/privacy> ; *How does Anthropic protect the personal data of Claude users?* <https://privacy.claude.com/en/articles/10458704-how-does-anthropic-protect-the-personal-data-of-claude-users>
[^3]: Google, *Gemini Apps Privacy Hub*, mis à jour le 2 décembre 2026, lu le 2026-12-05. <https://support.google.com/gemini/answer/13594961?hl=en>
[^4]: J. King, K. Klyman, E. Capstick, T. Saade et V. Hsieh, *User Privacy and Large Language Models: An Analysis of Frontier Developers' Privacy Policies*, AAAI/ACM Conference on AI, Ethics, and Society, 2025 <https://arxiv.org/abs/2509.05382> ; Stanford HAI, *Be Careful What You Tell Your AI Chatbot*, 15 octobre 2025 (fusion avec les autres produits ; scénario des recettes) <https://hai.stanford.edu/news/be-careful-what-you-tell-your-ai-chatbot>
[^5]: U.S. District Court, Southern District of New York, *In re OpenAI, Inc., Copyright Infringement Litigation*, ordonnance du 13 mai 2025 (document 551). <https://storage.courtlistener.com/recap/gov.uscourts.nysd.612697/gov.uscourts.nysd.612697.551.0.pdf>
[^6]: OpenAI, *How we're responding to The New York Times' data demands in order to protect user privacy*, publié le 5 juin 2025 et mis à jour depuis, lu le 2026-12-05. <https://openai.com/index/response-to-nyt-data-demands/>
[^7]: U.S. District Court, Southern District of New York, *In re OpenAI, Inc., Copyright Infringement Litigation*, ordonnance du 5 janvier 2026 (document 1021) confirmant les ordonnances des 7 novembre et 5 décembre 2025. <https://storage.courtlistener.com/recap/gov.uscourts.nysd.640396/gov.uscourts.nysd.640396.1021.0.pdf>
[^8]: U.S. District Court, Southern District of New York, *United States v. Heppner*, 25 Cr. 503 (JSR), mémorandum du 17 février 2026 (copie publiée par un cabinet d'avocats). <https://www.akingump.com/a/web/ssTGsd5NHbtZ1onzXQMTye/1_25-cr-503-27-memorandum.pdf>
[^9]: A. Chatterji et al., *How People Use ChatGPT*, NBER Working Paper 34255, septembre 2025 (document de travail, non relu par des pairs). <https://www.nber.org/papers/w34255>
[^10]: R. Staab, M. Vero, M. Balunović et M. Vechev, *Beyond Memorization: Violating Privacy via Inference with Large Language Models*, ICLR 2024. <https://arxiv.org/abs/2310.07298>
[^11]: S. M. M. Zaman et K. Garimella, *Inferential Privacy Leakage in Anonymized Conversational AI Logs*, prépublication du 22 mai 2026 <https://arxiv.org/abs/2605.23820> ; V. Neplenbroek et al., *Topics as Proxies for Sociodemographics: How Conversational Context Affects LLM Answers*, prépublication du 1er juin 2026 <https://arxiv.org/abs/2606.02776>
[^12]: S. Zuboff, *The Age of Surveillance Capitalism*, PublicAffairs, 2019 ; ses termes sont repris d'un entretien écrit publié par Nesta. <https://findingctrl.nesta.org.uk/shoshana-zuboff/>
[^13]: Meta, *Improving Your Recommendations on Our Apps With AI at Meta*, 1er octobre 2025. <https://about.fb.com/news/2025/10/improving-your-recommendations-apps-ai-meta/>
[^14]: OpenAI, centre d'aide, *Ads in ChatGPT*, lu le 2026-12-05. <https://help.openai.com/en/articles/20001047-ads-in-chatgpt>
[^15]: Anthropic, *Claude is a space to think*, 4 février 2026. <https://www.anthropic.com/news/claude-is-a-space-to-think>
[^16]: B. J. Tang, K. Sun, N. T. Curran et al., *Ads that Talk Back: Implications and Perceptions of Injecting Personalized Advertising into LLM Chatbots*, version 2 du 4 octobre 2025. <https://arxiv.org/abs/2409.15436>
[^17]: F. Salvi, A. Cuevas et M. Horta Ribeiro, *Commercial Persuasion in AI-Mediated Conversations*, prépublication du 5 avril 2026. <https://arxiv.org/abs/2604.04263>
[^18]: F. Salvi, M. Horta Ribeiro, R. Gallotti et R. West, *On the conversational persuasiveness of GPT-4*, Nature Human Behaviour, 19 mai 2025 <https://www.nature.com/articles/s41562-025-02194-6> ; K. Hackenburg et al., *The Levers of Political Persuasion with Conversational AI*, prépublication de l'article paru dans Science en décembre 2025 <https://arxiv.org/abs/2507.13919>
[^19]: Koi Security, *8 Million Users' AI Conversations Sold for Profit by "Privacy" Extensions*, 15 décembre 2025 (copie d'archive, la page d'origine redirigeant désormais ailleurs). <https://web.archive.org/web/2025/https://www.koi.ai/blog/urban-vpn-browser-extension-ai-conversations-data-collection>
[^20]: Wiz Research, *Wiz Research Uncovers Exposed DeepSeek Database Leaking Sensitive Information, Including Chat History*, 29 janvier 2025 <https://www.wiz.io/blog/wiz-research-uncovers-exposed-deepseek-database-leak> ; TechCrunch, *Your public ChatGPT queries are getting indexed by Google and other search engines*, 31 juillet 2025 <https://techcrunch.com/2025/07/31/your-public-chatgpt-queries-are-getting-indexed-by-google-and-other-search-engines>
[^21]: Economist Korea, article du 30 mars 2023 (en coréen) <https://economist.co.kr/article/view/ecn202303300057> ; Bloomberg, M. Gurman, *Samsung Bans Staff's AI Use After Spotting ChatGPT Data Leak*, 2 mai 2023, lu dans la reprise de Yahoo Finance archivée le 16 mai 2023 <https://web.archive.org/web/20230516053141/https://ca.finance.yahoo.com/news/samsung-bans-generative-ai-staff-004831399.html>
[^22]: U. Iqbal et al., *Your Echos are Heard: Tracking, Profiling, and Ad Targeting in the Amazon Smart Speaker Ecosystem*, 2022 <https://arxiv.org/abs/2204.10920> ; réponse d'Amazon rapportée par The Register, 27 avril 2022 <https://www.theregister.com/2022/04/27/amazon_audio_data/>
[^23]: Information Commissioner's Office (Royaume-Uni), lettre du 2 octobre 2020 à la commission du numérique, de la culture, des médias et du sport de la Chambre des communes, clôturant l'enquête sur l'usage des données personnelles en politique. <https://cy.ico.org.uk/media2/migrated/2618383/20201002_ico-o-ed-l-rtl-0181_to-julian-knight-mp.pdf>
[^24]: Privacy and Civil Liberties Oversight Board, *Report on the Surveillance Program Operated Pursuant to Section 702 of the Foreign Intelligence Surveillance Act*, 2 juillet 2014 <https://documents.pclob.gov/prod/Documents/OversightReport/823399ae-92ea-447a-ab60-0da28b555437/702-Report-2.pdf> ; rapport des services du 2 avril 2026, non voté par le collège <https://documents.pclob.gov/prod/Documents/OversightReport/40f1122d-3ecb-4db1-a109-80123e5b569a/2026%20PCLOB%20702%20Report.pdf>
[^25]: Cour de justice de l'Union européenne, grande chambre, 16 juillet 2020, *Data Protection Commissioner contre Facebook Ireland et Maximillian Schrems*, C-311/18 (points 184 et 192). <https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:62018CJ0311>
[^26]: Décision d'exécution (UE) 2023/1795 de la Commission du 10 juillet 2023 <https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023D1795> ; Tribunal de l'Union européenne, 3 septembre 2025, *Latombe contre Commission*, T-553/23 <https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:62023TJ0553> ; pourvoi C-703/25 P <https://eur-lex.europa.eu/eli/C/2025/6610/oj>
[^27]: Congressional Research Service, *FISA Section 702 and the 2024 Reforming Intelligence and Securing America Act*, R48592, 8 juillet 2025 (poursuite de la collecte jusqu'au terme des autorisations) <https://www.congress.gov/crs_external_products/R/PDF/R48592/R48592.2.pdf> ; NPR, *A key U.S. spy tool has lapsed — now what?*, 13 juin 2026 <https://www.opb.org/article/2026/06/13/fisa-702-a-key-u-s-spy-tool-has-lapsed-now-what> ; Wolters Kluwer, *Bipartisan Bill Blocked as Senate Renews Debate Over Privacy, Surveillance*, décembre 2026 <https://www.vitallaw.com/news/bipartisan-bill-blocked-as-senate-renews-debate-over-privacy-surveillance/cspd0130c1121e47ce4eb4bc8097fb31ed9789>
[^28]: TechCrunch, *Sam Altman warns there's no legal confidentiality when using ChatGPT as a therapist*, 25 juillet 2025 (propos tenus dans un podcast). <https://techcrunch.com/2025/07/25/sam-altman-warns-theres-no-legal-confidentiality-when-using-chatgpt-as-a-therapist/>
