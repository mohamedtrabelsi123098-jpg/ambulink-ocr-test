# Test PFE ING-02 : onboarding intelligent par OCR (AmbuLink)

À partir de la **photo ou du scan d'une fiche d'entreprise, en français ou en arabe**, le pipeline extrait automatiquement les champs **nom de l'entreprise**, **matricule fiscal** et **adresse**, puis les renvoie en **JSON** avec des indicateurs de confiance.

> Toutes les données sont **fictives** : les entreprises, les matricules et les adresses ont été inventés pour ce test.

## Résultats en bref

| Jeu d'évaluation | Champs exacts (normalisés) | Précision caractères |
|---|---|---|
| 4 images principales (FR/AR, propre + scan), **baseline** Tesseract brut | 8/12 (67 %) | 76,7 % |
| 4 images principales, **pipeline complet** | **12/12 (100 %)** | **100 %** |
| Test de robustesse **v2** (20 dégradations aléatoires jamais vues) | **50/60 (83 %)** | **99,2 %** |
| Matricule fiscal seul, sur tous les jeux | **100 %** | 100 % |

Le résultat de 100 % sur les 4 images principales est **optimiste**, puisque les règles ont été mises au point sur ces images. Le chiffre honnête est celui du jeu v2 : **83 % de champs parfaitement exacts**. Les erreurs restantes portent sur un ou deux caractères, presque toujours des **points diacritiques arabes perdus sous le flou** (voir « Difficultés »).

## Installation et exécution

```bash
# Tesseract 5 + modèles fra, ara (eng est inclus par défaut)
sudo apt install tesseract-ocr tesseract-ocr-fra tesseract-ocr-ara
pip install -r requirements.txt

python src/generate_fiches.py                       # 1. crée les 4 images dans images/
python src/ocr_pipeline.py images/fiche_ar_scan.jpg # 2. extraction -> JSON
python src/evaluate.py                              # 3. précision vs vérité terrain (+ baseline)
python src/stress_test.py 10 7000 v2                # 4. robustesse sur dégradations aléatoires
```

Exemple de sortie (`results/fiche_ar_scan.json`) :

```json
{
  "fichier": "fiche_ar_scan.jpg",
  "langue_detectee": "ar",
  "nom_entreprise": "شركة النور للخدمات الصحية",
  "matricule_fiscal": "1749263B/P/M/000",
  "adresse": "نهج الياسمين عدد 25. طريق المهدية كلم 3, 3000 صفاقس",
  "controles": {
    "matricule_fiscal_format_valide": true,
    "confiance": { "nom_entreprise": 1.0, "matricule_fiscal": 0.77, "adresse": 0.26 },
    "passes_ocr": 16,
    "mode": "pipeline"
  }
}
```

## Structure

```
data/ground_truth.json   vérité terrain (valeurs fictives écrites sur les fiches)
images/                  fiche_fr / fiche_ar : version propre (.png) + version scannée (.jpg)
src/generate_fiches.py   génération des fiches et simulation de scan
src/ocr_pipeline.py      pipeline d'extraction (CLI)
src/evaluate.py          métriques : exact strict, exact normalisé, 1 - CER ; baseline vs pipeline
src/stress_test.py       robustesse sur dégradations aléatoires de sévérité croissante
results/                 JSON extraits, metrics.md / metrics.json, stress_test_v1/v2.json
```

## Démarche

### 1. Données de test

Je ne voulais pas tester sur une seule image parfaite. Chaque fiche existe donc en **deux versions** :

- **propre** : export numérique à 200 dpi ;
- **scan** : rotation de 2 à 3°, flou, bruit gaussien, éclairage non uniforme, résolution réduite à 70 % et JPEG qualité 55. Cela simule une photo prise au téléphone pendant un onboarding.

Pour rendre le test réaliste, les fiches contiennent aussi des **pièges** :

- des champs distracteurs, comme l'identifiant RNE `1587342K`, qui est le préfixe du matricule fiscal, un téléphone ou une date ;
- un filigrane « SPÉCIMEN » ;
- un cachet ;
- en arabe, des libellés à droite et un matricule en caractères latins au milieu du texte arabe (bidirectionnel).

### 2. Prétraitement (`preprocess_variants`)

1. **Mise à l'échelle** à environ 2400 px de large, car Tesseract est le plus fiable avec des caractères d'environ 30 px de hauteur.
2. **Redressement (deskew)** par maximisation de la variance du profil de projection horizontal, sur des angles de -6° à +6° par pas de 0,25°.
3. **Correction d'éclairage** : l'image est divisée par une estimation du fond (dilatation + flou médian).
4. **Débruitage** par Non-Local Means.
5. **Binarisation**, de deux façons : Otsu (globale) et gaussienne adaptative (locale).

On obtient 4 variantes (gris, débruitée, Otsu, adaptative). Aucune variante n'est la meilleure partout, c'est pourquoi on les combine ensuite par vote.

### 3. Détection de langue et routage par champ

Une passe rapide mesure la proportion de caractères arabes pour décider si la fiche est en français ou en arabe. Un test m'a montré quelque chose d'important :

- avec le modèle `ara+eng`, le matricule fiscal (latin) est bien lu, mais certains mots arabes deviennent du latin (`نهج` → `agi`) ;
- avec `ara` seul, l'arabe est bien lu, mais le matricule est détruit (`17492638/0/11/000`).

J'ai donc mis en place un **routage par champ** : `ara+eng` sert uniquement au matricule, `ara` sert au nom et à l'adresse.

### 4. Extraction

- **Ancrage sur les libellés** : par exemple « Raison sociale », « Matricule fiscal », « اسم الشركة », « المعرف الجبائي ». La comparaison est floue (rapidfuzz) sur un texte normalisé (accents, casse, variantes arabes ة/ه, ى/ي, أ/ا), ce qui tolère les erreurs d'OCR (`السركه` est reconnu comme `الشركة`). Le libellé doit être en **début de ligne**.
- Si la valeur passe à la ligne suivante, elle est récupérée, sauf si cette ligne est le libellé d'un autre champ.
- **Règles de secours**, quand le libellé est illisible :
  - une regex sur la structure du matricule ;
  - des mots-clés d'adresse (`Rue`, `Route`, `Km`, `نهج`, `طريق`, code postal à 4 chiffres) ;
  - des marqueurs de nom (`SARL`, `SA`, `شركة`) ;
  - le libellé de la forme juridique (« شركة ذات مسؤولية محدودة ») est exclu, pour éviter de le prendre pour le nom.

### 5. Normalisation du matricule fiscal

Format tunisien : `0000000X/X/X/000`, soit 7 chiffres, une lettre clé, un code TVA (A, P, B, D, N), une catégorie (M, C, P, N, E) et un numéro d'établissement à 3 chiffres.

La structure est connue, donc on corrige les **confusions OCR selon la position** du caractère :

- dans une position de chiffre : `O→0`, `B→8`, `I→1`, etc. ;
- dans une position de lettre : `8→B`, etc. ;
- les espaces parasites sont supprimés (`174926 38/P/m/o00` → `1749263B/P/M/000`).

Le JSON indique ensuite si le format est valide. C'est l'étape qui donne **100 % sur le matricule dans tous les tests**.

Je n'ai pas implémenté le calcul de la lettre clé : l'algorithme n'est pas publié officiellement et je ne voulais pas l'inventer. Seule la structure est vérifiée.

### 6. Vote multi-passes

On lance 4 variantes × 2 modes de segmentation Tesseract (`--psm 4` et `--psm 6`), soit 8 passes (16 en arabe à cause du routage). Chaque candidat reçoit un poids :

| Type de candidat | Poids |
|---|---|
| Ancré sur un libellé | 2 |
| Matricule valide | 3 |
| Trouvé par une règle de secours | 0,3 à 1 |

Pour chaque champ, on retient la valeur normalisée qui a le poids total le plus élevé. La part de ce poids dans le total donne un **score de confiance**, qui permet de décider quand demander une vérification humaine.

## Évaluation

Trois métriques sont calculées par champ (`src/evaluate.py`) :

- **exact strict** : la chaîne extraite est identique caractère par caractère ;
- **exact normalisé** : identique après normalisation de la casse, de la ponctuation (`,` / `،`), des espaces et des variantes de lettres arabes. C'est la métrique pertinente pour un onboarding ;
- **précision caractères** = 1 − CER, où CER est la distance de Levenshtein divisée par la longueur attendue.

### Images principales : baseline vs pipeline (`results/metrics.md`)

| Mode | Exact strict | Exact normalisé | Précision caractères |
|---|---|---|---|
| Baseline (1 passe Tesseract, image brute) | 8/12 | 8/12 | 76,7 % |
| Pipeline | 10/12 | **12/12** | **100 %** |

- Sur la fiche **française**, la baseline fait déjà 100 %, car Tesseract est très bon sur un texte latin net.
- Tout le gain est sur l'**arabe** : la baseline perd les libellés bleus en gras et, sur le scan, confond l'adresse avec le nom.
- Les deux « exact strict » ratés sont uniquement la virgule arabe `،` lue comme `,`.

### Robustesse (`src/stress_test.py`)

On applique des dégradations aléatoires de sévérité croissante :

| Paramètre | Sévérité minimale | Sévérité maximale |
|---|---|---|
| Rotation | ±1° | ±5° |
| Flou (sigma) | 0,4 | 2,2 |
| Bruit (écart-type) | 5 | 25 |
| Résolution | 90 % | 50 % |
| Qualité JPEG | 80 | 30 |

| Jeu v2 (tenu à l'écart, 20 images) | Exact normalisé | Précision car. |
|---|---|---|
| FR, nom / matricule / adresse | 10/10, 10/10, 8/10 | 100 %, 100 %, 99,0 % |
| AR, nom / matricule / adresse | 7/10, 10/10, 5/10 | 98,4 %, 100 %, 97,8 % |
| Sévérité légère / moyenne / forte | 24/24, 15/18, 11/18 | 100 %, 99,2 %, 98,1 % |

**Note sur la rigueur.** Le jeu v1 (seed 1000) m'a servi à découvrir un bug : le libellé « التسمية » correspondait par erreur à « الياسمين » dans l'adresse, donc l'adresse était prise pour le nom. Après la correction (ancrage du libellé en début de ligne, et pénalité pour un « nom » qui ressemble à une adresse), j'ai évalué **une seule fois** un nouveau jeu v2 (seed 7000), sans retoucher le code ensuite. C'est ce chiffre qui est rapporté plus haut.

## Difficultés rencontrées

1. **Arabe et points diacritiques (i'jam).** Presque toutes les erreurs restantes sont des lettres qui ne diffèrent que par leurs points, perdus quand l'image est floue ou basse résolution : `نهج` → `نهح` (ج/ح), `الصحية` → `الصحبة` (ي/ب), `صفاقس` → `صفافس` (ق/ف). Le CER reste faible (environ 2 %), mais le champ n'est plus exact.
2. **Modèle multilingue ou modèle unique.** `ara+eng` « latinise » des mots arabes, alors que `ara` seul détruit le matricule latin. La solution a été le routage par champ.
3. **Texte bidirectionnel.** Tesseract insère des marques invisibles (U+200E et U+200F) autour du texte latin dans une ligne arabe. Il faut les supprimer avant toute regex.
4. **Mise en page en colonnes.** Avec un grand espace entre le libellé et la valeur, certains modes de segmentation (`psm 4`) séparent les deux ou perdent les libellés en couleur. Combiner plusieurs modes et ajouter des règles de secours compense ce problème.
5. **Faux positifs de la correspondance floue.** Une recherche floue « n'importe où dans la ligne » est trop permissive. L'ancrer en début de ligne a corrigé le bug du jeu v1.
6. **Distracteurs.** L'identifiant RNE est le préfixe du matricule fiscal. On ne le confond pas grâce à l'exigence de la structure complète `X/X/X/000`.
7. **Rendu des données de test.** Avec la première police arabe (un sous-ensemble Noto), les espaces et les chiffres s'affichaient comme des carrés vides. Je m'en suis rendu compte en vérifiant l'image, et j'ai changé de police (DejaVu Sans couvre l'arabe, le latin et les chiffres).
8. **Limite du test.** Il n'y a que 2 mises en page, générées par moi, avec une police propre. De vraies fiches (patente, extrait RNE, carte d'identification fiscale) auront des mises en page, des polices et du texte manuscrit très variés. Les chiffres ci-dessus ne garantissent donc pas une performance en production.

## Pistes d'amélioration pour le PFE

- **Post-correction lexicale arabe** : dictionnaire des villes, délégations et types de voies tunisiens (`صفاقس`, `نهج`, `طريق`…) avec une correction contrainte par la distance d'édition. Cela corrigerait la majorité des erreurs ج/ح, ق/ف observées.
- **Moteurs OCR plus forts en arabe**, comparés sur le même protocole : PaddleOCR, EasyOCR, ou un modèle vision-langage (VLM) qui extrait directement le JSON. Garder le pipeline actuel comme baseline mesurable.
- **Détection de mise en page** (zones libellé et valeur) plutôt que le texte ligne par ligne, pour gérer des documents variés.
- **Contrôle humain** déclenché quand la confiance est faible ou que le format du matricule est invalide. C'est essentiel dans un onboarding : mieux vaut demander une confirmation que d'enregistrer un mauvais matricule.
- **Vérification croisée** avec le registre RNE public quand c'est possible : le préfixe du matricule fiscal correspond à l'identifiant unique.
- Un **jeu de test plus large et plus réaliste** : plusieurs gabarits et polices, des photos réelles de documents fictifs imprimés, et des métriques par type de document.

## Environnement testé

Python 3, Tesseract 5.3.4, OpenCV 5.0, Pillow 12.3, rapidfuzz 3.14, NumPy 2.5. Temps de traitement : environ 6 s par fiche française et 12 s par fiche arabe sur CPU (8 et 16 passes OCR).
