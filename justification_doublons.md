# Justification du traitement des doublons

## Paragraphe de justification

Le notebook détecte 182 profils répétés en comparant les lignes **après suppression de `ID`, `Z_CostContact` et `Z_Revenue`**, et en appelant `drop_duplicates()` avant le regroupement de catégories ou le retrait des réponses de campagne. `ID` est un identifiant unique et n'apporte aucune information comportementale au clustering ; le garder aurait empêché de repérer ces répétitions. Les constantes ne distinguent aucun client. Ainsi, les profils identiques sur toutes les autres colonnes encore présentes — y compris les caractéristiques, les comportements d'achat et les réponses aux campagnes — sont ramenés à une seule occurrence. Cette décision évite qu'un profil observé plusieurs fois ne pèse davantage dans les distances, centroïdes et affectations de K-Means, ce qui pourrait biaiser la segmentation en surreprésentant artificiellement ce profil. Toutefois, l'identité des variables observées ne prouve pas qu'il s'agit d'erreurs de saisie : il peut s'agir de clients distincts ayant exactement le même profil renseigné. La suppression est donc un choix de préparation des données, à documenter et à comparer idéalement avec une analyse de sensibilité sans déduplication ou après vérification de la source.

## Cellule Markdown prête à coller dans le notebook

```markdown
**Traitement des profils répétés.** L'identifiant `ID` et les colonnes constantes (`Z_CostContact`, `Z_Revenue`) sont retirés avant l'appel à `drop_duplicates()`. Les 182 répétitions désignent donc des lignes identiques sur toutes les autres colonnes encore présentes à cette étape, pas des ID dupliqués ni des lignes identiques avec l'identifiant inclus. Nous conservons une occurrence de chaque profil afin d'éviter qu'une répétition exacte ne surpondère artificiellement les distances et les centroïdes de K-Means. Cette décision comporte une limite : des personnes distinctes peuvent partager les mêmes attributs enregistrés. Les 182 lignes sont traitées comme des profils répétés pour l'analyse, sans pouvoir confirmer qu'il s'agit de doublons de saisie ; une analyse de sensibilité sans suppression serait utile.
```

## Vérification dans le code

L'ordre constaté dans le notebook est : suppression des 24 revenus manquants, des valeurs extrêmes et des statuts incohérents ; suppression de `ID`, `Z_CostContact` et `Z_Revenue` ; puis `df.drop_duplicates()`. La synthèse initiale indique qu'il n'y a aucune ligne entièrement identique lorsque `ID` est conservé et aucun ID dupliqué. Le décompte de 182 est celui de lignes retirées par `drop_duplicates()` à cette étape (pas nécessairement 182 groupes distincts).
