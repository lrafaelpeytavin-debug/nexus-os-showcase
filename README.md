# Nexus OS

**Un assistant documentaire éprouvé dans le cockpit interne de La KLE, et une architecture pour relier sources, travail humain et IA.** Présentation documentaire actualisée le **3 décembre 2026**.

## Le parcours démontré

Le 5 novembre, une personne authentifiée a posé une question utile sur un document de préparation du conseil d’administration. Une réponse candidate en trois points est apparue ; les trois passages cités ont été ouverts pour comparaison. Les reçus privés relient ce cas à une génération Ollama locale.

Ce premier usage documentaire prolonge la conversation générale déjà observée. Le contrôle intégral des versions sources, la reprise après interruption, d’autres profils et la charge simultanée restent à éprouver. L’accès documentaire du cockpit ne vaut pas accès à tout le Drive.

→ [Présentation web](https://lrafaelpeytavin-debug.github.io/nexus-os-showcase/) · [Cas documentaire](COCKPIT_DOCUMENTARY_PILOT.md) · [Preuves et maturité](PROOF_OF_USE.md)

Le 22 novembre, une nouvelle réponse documentaire et ses citations ont été examinées. La relecture a identifié deux extraits pertinents, une référence à corriger et une temporalité à préciser. [Détail de cette épreuve](PROOF_OF_USE.md#relecture-dune-réponse-documentaire-du-cockpit--22-novembre-2026).

Deux autres situations prolongent la démarche : restitution en atelier des Enquêtes du Vivant, avec Qwen local selon le facilitateur, et conception d’un [parcours Copilot et agentique pour des professionnels de l’assurance](https://atelier-copilot-3a.vercel.app/) avec relais Codex CLI sur données fictives. Ces terrains ont chacun leurs critères et leur environnement d’exécution.

## De l’usage situé aux livrables — 3 décembre 2026

L’ingénierie Nexus se prolonge dans des projets professionnels : découverte du besoin, qualification des sources et des droits, conception de workflows et de parcours pédagogiques, production de livrables, contrôle, suivi des productions et réemploi. Cette continuité de méthode n’implique pas que chaque projet utilise le moteur Nexus OS.

- **3A Assurances / VIAgence :** parcours Copilot, exercices et corrigés, démonstration agentique sur corpus fictif (270 mails, 55 PDF distincts), recette de suivi de dossier avec Codex CLI et contrôle humain. [Plateforme publique](https://atelier-copilot-3a.vercel.app/). Les effets sur les apprentissages et la productivité restent à évaluer.
- **Autres cadrages professionnels :** conception de workflows de contrôle documentaire avec règles déterministes et validation humaine ; conception de plateformes de pratique après la formation, avec réemploi des parcours. Ces travaux sont des cadrages et expérimentations, non des déploiements certifiés. Les noms, documents et conditions commerciales des projets non publics restent confidentiels.

**Architecture agentique de contrôle social — 3 décembre.** La co-conception métier est partie d’un corpus de deux classeurs (198 lignes, 119 clés, 25 sections) pour spécifier une capacité adaptable à des exports hétérogènes, et non un traitement lié à ce seul dossier. Le harnais V0.2 a passé 21/21 tests synthétiques ; trois scénarios fictifs CLI/MCP ont été exécutés depuis une préversion web (24,7–29,2 s), avec contrôles d’accès, arrêt sur donnée manquante et reprise du relais. Le contrat candidat V0.3.1 précise la découverte de schémas nouveaux, les mappings validés, les populations contextuelles, les règles datées et la génération du contrôle et du compte rendu. La recette multi-schémas et la génération intégrale restent à conduire. [Synthèse publique PDF](assets/Cadrage_public_agent_controle_paie_2026-12-03.pdf) · [Cas détaillé](CASE_AGENT_CONTROLE_PAIE_20261203.md) · [Interface pédagogique](https://atelier-ia-paie.vercel.app/). Le relais était limité au créneau de formation ; les preuves concernent le démonstrateur et le harnais.

**Plateformes pédagogiques livrées.** [MBway M1](https://mbway-veille.vercel.app/) : veille stratégique, 21 h en six séances, cours, cas, exercices corrigés et dossier de veille en sept parties. [IPAC B3](https://ipac-b3-flux-etudiants.vercel.app/) : gestion des flux en six séances, diagnostic, exercices, corrigés, critères et deux remises documentées. [EFS / Bahy](https://efs-rpms-management.kallosallr.chatgpt.site/) : management et animation, carnet, remises, corrections et trois langues ; recette sur remises fictives avec reçu et écriture vérifiés. Les effets d’apprentissage restent à évaluer.

Les huit profils publics sont actualisés le 3 décembre (CV IA en révision 4, autres profils en révision 3). Chaque profil présente d’abord l’apport au destinataire, les réalisations et leurs critères de recette ; la R&D Nexus reste un appui méthodologique. Les références confidentielles sont présentées par le type de mission.

## Comprendre le fonctionnement

La personne et ses droits → sources accessibles → contexte sélectionné → génération et références → réponse candidate → relecture et suite humaine.

Nexus organise ce parcours autour du modèle. La génération locale est attestée pour le cas présenté ; la sélection adaptative entre modèles dans le cockpit est une prochaine intégration, pas un acquis déclaré.

- [Architecture et portée des couches](ARCHITECTURE_OVERVIEW.md)
- [Capacités, méthodes et ressources d’exécution](CAPABILITY_AND_EXECUTION_MODEL.md)
- [Interfaces, interopérabilité et UX](SITES_INTEROPERABILITY_AND_UX.md)
- [Recherche-action et cas situés](RESEARCH_ACTION_CASES.md)
- [Frontières de publication et confidentialité](SECURITY_AND_BOUNDARIES.md)

## Lire les preuves dans leur contexte

| Repère | Ce qu’il établit | Limite |
|---|---|---|
| Cas cockpit du 5 novembre 2026 | Réponse documentaire reçue dans une session et citations consultables | Un usage situé, sans benchmark de charge ou de latence |
| Séquences historiques 31/31 et 34/34 | Réussite de scénarios instrumentés bornés, déjà publiés en octobre | Pas un nouveau test, ni une industrialisation |
| Inventaire historique de 14 542 fichiers / 15,37 Go | Travail de structuration sur un corpus hétérogène | Pas le corpus disponible dans le cockpit, ni une mesure de performance |
| Cas de recherche-action et dérivations | Réutilisation documentaire dans différents contextes | Bénéfice comparatif encore à mesurer |

Les prochaines validations portent sur la continuité, la fidélité documentaire, les autres utilisateurs et les délais vécus. Telegram, Discord, la mémoire Drive étendue et le routage de modèles conservent leurs chantiers distincts.

## Le terrain et le parcours

Lucas Rafael Benavenuto est fondateur de La KLE et cofondateur de Souveraineté en Action. **Au 5 novembre 2026, il déclare 447 personnes dans la communauté SA et 181 personnes avec le rôle « Travail Souverain » après validation du cadre.** Ces effectifs ne remplacent pas les participations historiques aux ateliers et ne constituent pas une mesure d’impact individuel.

Le règlement et le Contrat blanc pédagogique constituent le cadre de SA. [La KLE](https://lakle.fr), [Souveraineté en Action](https://sa.lakle.fr) et [Enquêtes du Vivant](https://enquetesduvivant.lakle.fr) conservent chacun leur fonction.

Intervenant en enseignement supérieur (MBway, IPAC), formation professionnelle en assurance (VIAgence / 3A Assurances) et management en CFA (École Française Supérieure via Bahy). Le portefeuille propose huit profils complémentaires, dont le développement stratégique et les partenariats.

→ [CV et entrées de parcours](CV_PORTFOLIO.md) · [CV général PDF](assets/Lucas_Benavenuto_CV_General_2026-12-03_V3.pdf)

[LinkedIn](https://www.linkedin.com/in/lucas-benavenuto-ba6775135/) · [Newsletter Résilience & Synergie](https://www.linkedin.com/newsletters/la-kle-r%C3%A9silience-synergie-7266945786234519552)

## Cette publication

Le showcase public expose des usages, une architecture et des limites. Il ne distribue ni moteur privé, ni corpus, ni capture de session, ni contrats permettant de reconstruire les mécanismes d’autorité. L’actualisation du 3 décembre enrichit les cas situés et les huit profils ; les sources techniques et les états antérieurs restent conservés. [Contrôles de la révision 3](PUBLICATION_QA_20261203_V3.md).

[Manifeste et filiation](SHOWCASE_MANIFEST.md) · [Contrôle du portefeuille du 27 novembre](PUBLICATION_QA_20261127.md) · [Contrôle historique du 5 novembre](PUBLICATION_QA_20261105.md) · [Notice](NOTICE.md) · [Copyright](COPYRIGHT.md)
