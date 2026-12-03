# Concevoir un agent métier adaptable : le contrôle social comme terrain d’expérimentation

**Cas situé — 3 décembre 2026 · Lucas Benavenuto / La KLE · Nexus OS**  
Conception et recette réalisées sur la matinée, avec réemploi de briques préparées pour un précédent atelier. Données de démonstration fictives ; observations agrégées anonymisées. Le contrat métier V0.3.1 clarifie la cible adaptative et reste une proposition à valider.

## 1. Le besoin : produire un contrôle exploitable

Le besoin métier est de produire un contrôle récurrent de cohérence sociale à partir d’exports de paie hétérogènes, selon l’entreprise, la période et les données disponibles. Les deux classeurs reçus ont servi de corpus d’enquête et de spécification pour formaliser une architecture adaptable : ils ne fixent pas la cardinalité, les colonnes ou les populations des futures entrées. Il s’agit de produire un classeur de contrôle vérifiable et un projet de compte rendu, puis de laisser au professionnel la décision et la transmission. Le contrôle historique sert de modèle de travail, pas d’entrée obligatoire de chaque traitement. Un second besoin de rapprochement de facturation a été identifié et reste distinct.

L’examen de deux classeurs a permis de relever 198 lignes de cotisations, 119 clés de rapprochement et 25 sections. Les 198 lignes satisfaisaient le rapprochement arithmétique cotisations salariales + patronales = total à un centime près ; 24 sous-totaux détaillés ont été rapprochés, un détail manquait. Des périmètres d’effectifs demandaient confirmation. Ces constats ont orienté le contrat : expliciter unité, période, population et preuve, éviter une conclusion quand les données sont insuffisantes.

## 2. Un prototype et une architecture métier distincts

**Atelier pédagogique.** Une interface web permet de configurer les compétences et de travailler sur trois dossiers fictifs. L’agent choisit les outils autorisés ; les fonctions déterministes effectuent les calculs, contrôlent les entrées et produisent le verdict. La personne examine les résultats et les traces. Le relais Codex CLI et les appels d’outils MCP reprennent une logique expérimentée dans le parcours assurance 3A. Le fournisseur IA hébergé initialement retenu a refusé les appels ; une reprise via le poste formateur a permis d’exécuter les essais réels depuis une préversion web. L’accès à l’inférence était limité à la séance ; l’interface peut rester consultable après sa fermeture.

**Agent métier cible.** Le contrat candidat V0.3.1 prévoit une chaîne de cinq fonctions :

1. Qualifier les exports reçus, détecter formats et schémas inconnus, identifier les unités et périmètres, proposer et faire valider les mappings sémantiques ; préserver les références aux sources.
2. Détecter les populations et catégories qui changent le contrôle, plutôt que présumer un découpage fixe.
3. Sélectionner des règles datées et contextualisées (réglementation, convention applicable, règles approuvées de l’entreprise).
4. Effectuer les rapprochements déterministes, générer un nouveau classeur de contrôle avec formules et traces.
5. Préparer un compte rendu distinguant concordance arithmétique, écart, vigilance et contrôle impossible, puis soumettre au professionnel.

La mémoire cible conserve les sources réglementaires communes, les conventions et les paramètres approuvés dans les espaces autorisés. OneDrive/Graph et les sources réglementaires sont des intégrations candidates. L’architecture organise l’accès, les versions et la preuve ; elle ne suppose pas de connecter les dossiers réels au démonstrateur.

## 3. Ce que les essais établissent

| Épreuve | Résultat observé | Périmètre |
|---|---|---|
| Harnais déterministe V0.2 | 21 tests synthétiques réussis ; référentiel passé de 29 à 37 règles candidates | Contrôles sur cas synthétiques ; pas validation de la V0.3 |
| Scénario A | Écart fictif de 100 € sans justification ; vérification humaine requise | Préversion web + session Codex CLI |
| Scénario B | Note fictive expliquant 100 € ; résiduel nul sous hypothèse, justificatif à contrôler | Préversion web + session Codex CLI |
| Scénario C | Montant manquant ; arrêt et demande de pièce complète | Préversion web + session Codex CLI |
| Frontières d’exécution | Refus code invalide, origine tierce et outil inconnu ; arrêt si lecture désactivée | Recette du relais |

Les trois appels de recette web ont duré de 24,7 à 29,2 secondes. Le journal MCP a enregistré les outils utilisés. La reprise de production a contrôlé la correspondance des fichiers servis, la navigation, le scénario C, l’import/export JSON et l’affichage mobile. Le relais a été relancé pendant la séance après indisponibilité locale. Ces observations qualifient le démonstrateur et le harnais ; elles ne certifient pas un service permanent.

## 4. Ce qui a changé pendant la matinée

La progression a produit un diagnostic, un référentiel versionné, un contrat technique, un harnais de recette, une plateforme de formation, un conducteur et des ressources de reprise. V0.1 a formalisé 29 règles candidates ; V0.2 en comptait 37 avec le harnais testé ; V0.3 a précisé la génération du classeur, la détection contextuelle et l’accès documentaire. V0.3.1 explicite le traitement de schémas d’export nouveaux, les mappings validés et la détection de dérive, avec abstention si la qualification est insuffisante. Le travail de la matinée s’appuie sur des briques préexistantes, notamment celles de 3A. Le temps de conception complet et les gains pour le métier n’ont pas été chronométrés.

La prochaine recette métier devra éprouver des exports nouveaux, y compris d’autres dispositions de colonnes, schémas et formats, des populations inédites, la génération du classeur sans modèle de contrôle fourni, la parité XLS/XLSX, les mappings ambigus ou non validés, une vigilance malgré un écart nul et les refus d’accès. Comparer les résultats au contrôle humain sur un dossier autorisé : couverture, erreurs, faux positifs, temps total et effort de reprise.

[Synthèse anonymisée révisée, deux pages](assets/Cadrage_public_agent_controle_paie_2026-12-03.pdf).

## 5. Filiation pédagogique et Nexus

La même démarche traverse plusieurs terrains : partir du geste professionnel, rendre visibles les données et les critères de décision, produire un essai, le faire vérifier puis permettre sa reprise. Nexus OS fournit les méthodes de gouvernance documentaire, provenance, contrats et qualification des résultats. Les sessions Codex CLI sont des exécutions situées dans leur environnement, distinctes du moteur Nexus OS.

- [Atelier IA paie — interface pédagogique](https://atelier-ia-paie.vercel.app/)
- [Copilot 3A — parcours assurance](https://atelier-copilot-3a.vercel.app/) : 12 modules, 5 modèles métiers, démonstrateur sur 270 mails fictifs et 55 PDF distincts.
- [MBway — veille stratégique](https://mbway-veille.vercel.app/) : 21 h, six séances, cours, cas et corrigés ; dossier de veille structuré en sept parties.
- [IPAC — gestion des flux](https://ipac-b3-flux-etudiants.vercel.app/) : parcours de six séances, diagnostic, exercices, corrigés, critères et reprise des productions.
- [EFS — management et animation](https://efs-rpms-management.kallosallr.chatgpt.site/) : carnet, remises et corrections, trois langues ; recette sur remises fictives.
- [Registre des preuves Nexus OS](https://github.com/lrafaelpeytavin-debug/nexus-os-showcase/blob/main/PROOF_OF_USE.md)

**Périmètre de diffusion.** Synthèse anonymisée des observations et des résultats de recette documentés le 3 décembre. Aucun classeur client, extrait individuel, code source, secret, configuration privée ou document contractuel original n’est publié. Les sources complètes et les traces d’exécution sont conservées dans leurs espaces autorisés.
