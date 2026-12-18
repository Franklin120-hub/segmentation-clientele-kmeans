# Segmentation marketing — analyse et personas clients

Projet d'analyse exploratoire et de segmentation non supervisée à partir du jeu de données « Customer Personality Analysis » (fichier `marketing_campaign.csv`, également distribué sous le nom `marketing_campaign.xls`). L'objectif est d'identifier des profils de clients selon leurs caractéristiques, dépenses et habitudes d'achat, puis de proposer des pistes d'action marketing adaptées.

> **Périmètre et prudence :** les données décrivent les clients d'une entreprise de produits de consommation et couvrent les années 2012–2014. Les segments sont des profils exploratoires, pas des catégories naturelles ni des prédictions causales.

## Données et source

Le notebook fourni charge un fichier tabulé nommé `marketing_campaign.xls` avec `pandas.read_csv(..., sep="\t")`. Il n'est pas présent dans ce dépôt par défaut. Téléchargez le fichier depuis la page Kaggle [Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis), décompressez-le et placez-le à la racine sous le nom `marketing_campaign.xls` (ou adaptez le chemin et le nom dans le notebook).

La page Kaggle consultée indique une licence **CC0: Public Domain** pour ce jeu de données. Le notebook du projet est indiqué sous licence **Apache License 2.0**. Les licences s'appliquent à des éléments différents : vérifier les conditions de redistribution du fichier de données auprès de la fiche Kaggle correspondant exactement à la version téléchargée. Les résultats sont produits à partir du fichier fourni dans le notebook.

Le fichier comporte initialement **2 240 clients et 29 colonnes**. Après nettoyage — dont retrait des revenus manquants, valeurs aberrantes, statuts incohérents et profils dupliqués hors identifiant — l'analyse conserve **2 026 clients**. Aucun fichier source de données n'est redistribué ici.

## Méthode

1. **Exploration** : contrôle des types, valeurs manquantes, doublons, distributions, dépenses par catégorie, canaux et corrélations.
2. **Nettoyage** : suppression de 24 lignes sans revenu, d'un revenu extrême (`666 666`), de trois années de naissance aberrantes, de quatre modalités de statut marital incohérentes (`Absurd`/`YOLO`) et de 182 profils répétés après exclusion de `ID` et des constantes. Les modalités de statut marital et de niveau d'études sont regroupées pour faciliter l'interprétation.
3. **Variables dérivées** : `Age`, `Total_Spending`, `Total_Purchases`, `Total_Children`, `Customer_Tenure` et `Average_Spending`. Toutes les variables dérivées ne sont pas utilisées ensemble : les sommes redondantes sont écartées du clustering.
4. **Préparation** : standardisation des 16 variables comportementales et numériques retenues avec `StandardScaler`. La PCA est examinée pour comprendre la structure et visualiser les profils : 11 composantes sur 16 sont nécessaires pour atteindre 90 % de variance. Le clustering se fait sur les 16 variables standardisées, pas sur la projection PCA.
5. **Segmentation** : K-Means (`k=3`, `random_state=42`, `n_init=10`). La silhouette est calculée dans l'espace standardisé d'origine. Le t-SNE est utilisé uniquement pour visualiser.
6. **Interprétation** : les réponses aux campagnes sont exclues de la construction des clusters et analysées après coup. Trois personas sont nommés selon la dépense moyenne.

## Résultats

Les dépenses sont exprimées dans les unités monétaires du jeu de données (la devise n'est pas spécifiée dans le notebook). Parts de CA calculées à partir de la somme des six variables `Mnt*`.

| Persona | Clients | Part des clients | Part du CA | Dépense moyenne par client | Profil résumé |
|---|---:|---:|---:|---:|---|
| Petits budgets familiaux | 939 | 46,3 % | 7,4 % | 96,9 | Revenu moyen 35 242,3 ; 1,2 enfant ; nombreuses visites web (6,4/mois), mais environ 2,1 achats web |
| Familles chasseuses de promos | 549 | 27,1 % | 33,4 % | 748,1 | Revenu moyen 57 401,7 ; 1,2 enfant ; 3,9 achats promotionnels en moyenne ; clientèle ancienne (420 jours) |
| Gourmets premium | 538 | 26,6 % | 59,2 % | 1 355,1 | Revenu moyen 75 838,5 ; 0,2 enfant ; achats catalogue et magasin plus élevés, moins de promotions |

**Qualité et lecture :** silhouette `0,219` pour `k=3` : séparation modeste, cohérente avec un continuum de comportements. Le choix de trois segments est un compromis d'interprétabilité et de granularité, non la preuve de groupes parfaitement séparés. Taux d'acceptation de la dernière campagne observés après segmentation : 9,2 %, 14,8 % et 26,6 %, respectivement ; ils sont descriptifs, pas causaux.

## Recommandations business (hypothèses à tester)

- **Gourmets premium — fidéliser et valoriser :** privilégier un programme haut de gamme, des ventes privées, coffrets vin/viande et éditions limitées ; miser sur le catalogue et le magasin plutôt que sur des remises générales.
- **Familles chasseuses de promos — convertir et élargir le panier :** offres groupées et promotions ciblées, notamment pour diversifier les achats au-delà du vin ; activer web et e-mail, et valoriser l'ancienneté.
- **Petits budgets familiaux — convertir à faible coût :** automatisations web/e-mail/mobile et offres d'entrée de gamme ou coupons ciblés pour transformer les visites en achats ; éviter une dépense élevée d'acquisition sans validation du potentiel.

Ces recommandations sont des pistes : les tester par expérimentation (par exemple tests A/B) avant déploiement.

## Limites

- Silhouette faible (`0,219`) : profils chevauchants et frontière de segments incertaine.
- Données historiques (2012–2014) : elles ne reflètent pas nécessairement le comportement actuel.
- La suppression de profils identiques hors `ID` peut retirer des personnes distinctes mais partageant exactement les mêmes attributs observés ; la raison opérationnelle des répétitions n'est pas vérifiable dans le fichier.
- Les réponses aux campagnes sont observées après coup : aucune causalité ni efficacité incrémentale n'est démontrée.
- `Age` repose sur l'année de référence 2014 ; `Customer_Tenure` dépend de la dernière date d'inscription du fichier.
- La devise n'est pas précisée dans le notebook ; les montants sont laissés dans les unités d'origine.
- La provenance exacte de la copie téléchargée (et la correspondance entre édition Kaggle consultée et fichier fourni) doit être vérifiée lors de la préparation du dépôt.

## Installation et lancement

Prérequis : Python 3.9 ou supérieur recommandé, Git et le fichier de données mentionné plus haut.

```bash
git clone <URL_DU_DEPOT>
cd <NOM_DU_DEPOT>
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows PowerShell : .venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Placer `marketing_campaign.xls` à la racine, puis lancer :

```bash
jupyter notebook Projet_final_Segmentation_marketing.ipynb
```

Ou exécuter toutes les cellules sans interface :

```bash
jupyter nbconvert --to notebook --execute Projet_final_Segmentation_marketing.ipynb \
  --output Projet_final_Segmentation_marketing_execute.ipynb
```

Pour générer un PDF, consulter [`export_pdf.md`](export_pdf.md). Les chemins relatifs supposent que Jupyter est lancé depuis la racine du dépôt.

## Structure du dépôt

```text
.
├── Projet_final_Segmentation_marketing.ipynb  # notebook d'analyse
├── marketing_campaign.xls                    # données locales, à télécharger (non incluses)
├── requirements.txt                          # dépendances Python
├── justification_doublons.md                 # justification + cellule Markdown prête à coller
├── export_pdf.md                              # méthodes d'export PDF
└── images/                                    # visuels choisis pour illustrer le projet
```

## Visuels du projet

Ajouter 2 à 3 images exportées du notebook dans `images/`, puis remplacer les chemins et textes alternatifs ci-dessous. Ne pas ajouter le fichier de données ni d'informations personnelles.

![Répartition des clients et du chiffre d'affaires par persona](images/repartition_segments.png)

![Projection des segments sur les deux premières composantes principales](images/clusters_pca.png)

![Profils comparés des trois personas](images/profils_personas.png)

## Contact

- **Nom :** [Votre nom]
- **GitHub :** [Votre profil GitHub]
- **LinkedIn :** [Votre profil LinkedIn]
- **E-mail :** [Votre adresse e-mail]
