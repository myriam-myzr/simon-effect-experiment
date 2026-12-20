# Effet Simon — Expérience de psychologie cognitive

Projet universitaire · Licence MIASHS · Janvier 2026

## Objectif

Mettre en œuvre un protocole expérimental pour étudier l'effet de compatibilité spatiale sur la rapidité et l'exactitude des réponses. Le participant doit répondre à la couleur d'un stimulus indépendamment de sa position.

## Protocole expérimental

- Stimulus : carré rouge ou vert affiché à gauche ou à droite de l'écran.
- Réponse manuelle : touche Q pour le rouge, P pour le vert.
- Deux conditions : compatible (position du stimulus et côté de la réponse concordants) et incompatible (côtés opposés).
- 16 essais d'entraînement et 160 essais de test, présentés en ordre aléatoire ; 75 % compatibles et 25 % incompatibles.
- Point de fixation de 750 ms, puis présentation du stimulus pendant 100 ms.
- Signal sonore conditionnel en cas d'erreur, bilan de la précision et du temps de réponse après l'entraînement.

## Mise en œuvre technique

Le protocole est conçu avec OpenSesame 4.1.0, en combinant des boucles d'essais, des écrans de stimulation, le recueil des réponses clavier, un sampler conditionnel et un logger.

Les variables enregistrées permettent de comparer les temps de réponse et les taux d'erreur selon la compatibilité spatiale.

## Validation

La version finale utilise un signal sonore WAV PCM 16 bits, testé avec succès, sans modification de la logique expérimentale. Le projet démontre la construction d'un protocole utilisable et la résolution d'un problème de feedback audio.

Il ne présente pas de conclusion statistique sur l'effet Simon : les fichiers de collecte bruts et les essais incomplets ne sont pas publiés.

## Compétences mobilisées

**OpenSesame · Psychologie cognitive · Contrôle expérimental · Randomisation · Gestion des stimuli · Mesure des temps de réponse · Débogage · Collecte de données**

Le fichier d'expérience final (.osexp) pourra être ajouté à ce dépôt.
