# Traduction manga / webtoon — pipeline IA

Application locale qui traduit un chapitre (coréen, anglais, japonais, chinois
vers le français) **sans abîmer le dessin**, puis le met en forme et le publie.
Elle tourne entièrement sur le PC (127.0.0.1, protégée par mot de passe) et
s'appuie sur un GPU NVIDIA pour les modèles de vision.

Ce dépôt documente l'**architecture** du projet au niveau conception (pas de code
ni de secret) : c'est un exemple d'orchestration d'une chaîne IA multi-étapes et
multi-fournisseurs.

> Projet personnel de R&D. L'implémentation tourne en local (GPU) ; ce dépôt en
> présente la conception.

## Chaîne de traitement

1. **Détection** — un détecteur spécialisé bande dessinée (RT-DETR-v2, entraîné
   sur des milliers de pages manga / webtoon / comics) repère chaque bulle, le
   texte dans les bulles et le texte hors bulle ; un OCR (EasyOCR) extrait les
   lignes exactes et leur langue.
2. **Effacement (inpainting)** — une bulle unie est repeinte avec sa couleur
   exacte ; le texte posé sur le dessin est reconstruit par un modèle LaMa
   affiné sur un grand corpus manga / anime, sur le GPU local.
3. **Traduction** — un LLM reçoit la page entière (pour saisir qui parle, le ton,
   le contexte) et le glossaire de la série, puis renvoie les traductions en JSON.
4. **Lettrage** — le français épouse la forme réelle de la bulle (lignes plus
   courtes en haut et en bas), avec une taille de police homogène sur la page.
5. **Relecture / correction** — une interface liste chaque bulle (texte d'origine
   relu + traduction) ; on corrige ou on ignore une zone, puis on re-lettre la
   page instantanément, sans rappeler le LLM.
6. **Publication** — les pages validées sont poussées vers le dépôt du site, qui
   se redéploie tout seul.

## Glossaire par série

Un glossaire par série garde la cohérence d'un chapitre à l'autre : noms propres,
termes imposés, et notes de style (tutoiement, honorifiques). Il est enrichi au
fil des chapitres et passé en contexte au LLM.

## Évolution visée : multi-fournisseurs + modèle maison

Aujourd'hui la traduction passe par un moteur choisi en configuration (Gemini par
défaut, avec bascule automatique entre modèles Gemini quand l'un sature ; Claude
en option payante pour la meilleure qualité). L'objectif est d'ouvrir cette couche
à plusieurs fournisseurs (Gemini, OpenAI, Anthropic, Mistral) **et** à un modèle
maison local spécialisé, derrière une interface commune. Détail dans
[ARCHITECTURE.md](ARCHITECTURE.md).

## Pourquoi c'est un projet data / IA intéressant

- Orchestration d'une chaîne multi-étapes (vision, OCR, inpainting, NLP) avec
  reprise possible à chaque étape.
- Couche LLM unifiée, déjà tolérante aux pannes (bascule de modèles, gestion de
  quota, reprise), à étendre en vraie abstraction multi-fournisseurs.
- Boucle d'amélioration : les corrections de relecture forment un corpus propre au
  style du projet, réutilisable pour affiner un modèle maison.

## Stack & modèles

`RT-DETR-v2` (détection) · `EasyOCR` · `LaMa` (inpainting) · LLM multi-fournisseurs
(`Gemini`, `Claude` ; cible : OpenAI / Mistral + modèle maison local) · `Python` ·
GPU NVIDIA
