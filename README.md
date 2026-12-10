# traduction-manga-ia

**Pipeline de localisation manga / webtoon** — traduit une page (coréen, anglais, japonais, chinois → français) **sans abîmer le dessin**, en chaînant plusieurs modèles spécialisés. Projet personnel, tourne en local sur GPU.

> Vitrine technique. L'application complète (interface FastAPI, récupération et mise en ligne) reste privée ; ce dépôt documente l'architecture et l'orchestration du pipeline.

## Le pipeline

```mermaid
flowchart LR
    A[Page source] --> B[Détection<br/>RT-DETR-v2]
    B --> C[OCR<br/>EasyOCR]
    C --> D[Traduction contextuelle<br/>LLM + glossaire]
    D --> E[Effacement<br/>LaMa / repeinte]
    E --> F[Lettrage<br/>adapté à la bulle]
    F --> G[Export WebP]
```

## Les choix techniques (et le pourquoi)

**Détection — RT-DETR-v2 spécialisé BD.** Un détecteur affiné sur ~11 000 pages de manga / webtoon / comics repère séparément les bulles, le texte *dans* les bulles et le texte *hors* bulle (onomatopées, narration). Un détecteur générique confond ces catégories ; les distinguer conditionne tout le reste — quoi traduire, quoi effacer, quoi laisser intact. EasyOCR extrait ensuite les lignes exactes.

**Effacement — deux stratégies.** Une bulle unie est repeinte avec sa couleur de fond exacte (aucune trace). Le texte posé *sur le dessin* est reconstruit par **LaMa** (inpainting), affiné sur ~300 000 images manga / anime pour reconstruire un fond cohérent plutôt que du flou. Sur GPU.

**Traduction — le contexte avant tout.** Le LLM ne reçoit pas des bulles isolées mais **la page entière** : qui parle, le ton, l'enchaînement — plus un **glossaire par série** (noms propres, honorifiques, choix de style) respecté d'un chapitre à l'autre. Bascule automatique entre modèles quand l'un est saturé.

**Lettrage — le français épouse la bulle.** Le texte traduit est remis en forme selon la géométrie *réelle* de chaque bulle (lignes plus courtes en haut et en bas), avec une taille de police homogène sur la page. Les très longues bandes webtoon sont découpées à l'export **sans jamais couper une bulle en deux**.

## Architecture logicielle

Package modulaire, une responsabilité par fichier :

| Module | Rôle |
|---|---|
| `detect` | détection des zones (RT-DETR-v2) + OCR |
| `inpaint` | effacement / reconstruction du fond (LaMa) |
| `translate` | appel LLM contextuel + glossaire de série |
| `typeset` | lettrage adapté à la forme de la bulle |
| `pipeline` | orchestration page par page, jobs persistés |

Chaque chapitre est un *job* persisté (reprise possible). Correction humaine dans la boucle : on peut relire / éditer une bulle et **re-lettrer instantanément, sans rappeler le LLM**.

## Extrait — l'orchestration (`pipeline.py`)

```python
# Pour chaque page : détection → traduction contextuelle → effacement → lettrage
for k, p in enumerate(pages):
    img = np.asarray(Image.open(self.dir / "orig" / p["orig"]).convert("RGB"))

    blocks = detect.detect_blocks(img, lang)          # bulles + texte (RT-DETR-v2 + OCR)
    if blocks:
        translate.translate_page(                     # le LLM voit la page entière + le glossaire
            img, blocks, lang, slug,
            f"Chapitre {self.data.get('chapitre', '?')}, page {p['n']}/{n}.",
        )

    todo = [b for b in blocks if translate.should_render(b)]
    clean = inpaint.inpaint(img, todo)                # effacement : repeinte unie ou LaMa
    for b in todo:
        b.area, b.dark_bg = typeset.find_area(clean, b)

    self._render_page(p, clean)                       # lettrage + export WebP
    self.save()
```

## Stack

Python · PyTorch (GPU) · RT-DETR-v2 · EasyOCR · LaMa (inpainting) · LLM (Gemini / Claude) · Pillow · NumPy · FastAPI
