# Architecture — couche de traduction

## Point d'entrée unique

Toute la traduction passe par un seul appel : donner une consigne système, le
texte à traduire, l'image de la page (le modèle voit la planche) et une taille de
réponse ; recevoir une traduction structurée en JSON. Le reste du pipeline
(détection, effacement, lettrage) ignore quel moteur répond.

## État actuel

Un seul paramètre de configuration choisit le moteur :

- **Gemini** (par défaut, offre gratuite) : le code tente plusieurs modèles dans
  l'ordre (par ex. un modèle rapide, puis un modèle plus léger), bascule tout seul
  quand un modèle est saturé (erreur 429 par minute), marque les modèles dont le
  quota du jour est épuisé, et répète avec des pauses. C'est déjà une logique de
  repli, mais interne à un seul fournisseur.
- **Claude** (option payante) : même interface, pour la meilleure qualité quand on
  en a besoin.

Les clés d'API restent hors du dépôt (fichier d'environnement local).

## Cible : vraie abstraction multi-fournisseurs

Garder le même point d'entrée et ajouter des adaptateurs interchangeables :

- **Fournisseurs distants** : Gemini, OpenAI, Anthropic, Mistral. Chaque
  adaptateur traduit l'interface commune vers l'API du fournisseur et renvoie, en
  plus de la traduction, un indicateur de confiance.
- **Modèle maison local** : un modèle de traduction exécuté sur le GPU, spécialisé
  sur le vocabulaire et le ton visés (registres, honorifiques, conventions de
  ponctuation). Même interface, sans appel réseau ni coût par page.

## Politique de sélection et de repli

1. Le modèle maison traite le segment en premier (coût nul, hors-ligne,
   confidentiel).
2. Si sa confiance est basse, ou si le segment est marqué difficile (langue rare,
   jeu de mots, onomatopée), on bascule vers un fournisseur distant.
3. En cas d'échec ou d'indisponibilité d'un moteur, on passe au suivant dans un
   ordre de repli défini — en réutilisant la logique de bascule et de quota déjà
   présente pour Gemini, mais étendue à l'ensemble des fournisseurs.

Le moteur et les seuils de confiance sont des paramètres, pas du code en dur, pour
pouvoir comparer les moteurs sans rien réécrire.

## Cohérence sur une page

La traduction dépend du contexte : noms propres, tutoiement, registre. On traduit
donc une page entière avec son image et le glossaire de la série en contexte,
plutôt que bulle par bulle isolée.

## Boucle d'amélioration du modèle maison

L'interface de correction produit, pour chaque bulle corrigée, un triplet
précieux : texte source, traduction proposée, traduction validée. Collectés, ces
triplets forment un corpus propre au style du projet, utilisable pour affiner le
modèle maison et réduire progressivement le recours aux fournisseurs distants.

## Mesure de la qualité

Garder quelques pages de référence traduites à la main permet de comparer
objectivement les moteurs entre eux (fournisseurs distants et modèle maison) à
chaque évolution.
