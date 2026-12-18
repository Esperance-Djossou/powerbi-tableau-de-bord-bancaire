# Tableau de bord bancaire – Power BI

Tableau de bord de pilotage d'une banque de détail régionale fictive (Occitanie), réalisé sous **Power BI Desktop** : préparation des données sous Power Query, modèle en étoile, mesures DAX et rapport interactif de 3 pages.

> Les données sont **simulées** : elles ne concernent aucune banque ni aucun client réel.

![Vue d'ensemble](vue_ensemble.png)

---

## Objectif

Donner à une direction d'agence une vision claire de trois sujets :

1. **L'activité des comptes** : volume d'opérations, dépenses, revenus et flux net.
2. **Le risque de crédit** : encours, prêts en impayé ou en contentieux, montants octroyés.
3. **Le portefeuille clients** : profil des clients, équipement en produits, suivi par conseiller.

## Données

7 tables au format CSV, en français :

| Table | Contenu |
|---|---|
| `agences` | Agences de la banque (ville, département, région) |
| `conseillers` | Conseillers et agence de rattachement |
| `clients` | 800 clients (profession, segment, revenu mensuel…) |
| `produits` | Produits bancaires (comptes, épargne, assurances, crédits) |
| `contrats` | Contrats détenus par les clients (actifs ou résiliés) |
| `prets` | 257 prêts (montant, taux, durée, statut, impayés) |
| `transactions` | 315 431 opérations sur 2024 et 2025 |

Une table de dates `Dim_Date` a été ajoutée pour l'analyse dans le temps.

## Préparation des données (Power Query)

- Suppression des doublons dans les transactions.
- Traitement des valeurs manquantes : les catégories vides sont regroupées en « Non catégorisé » et les professions vides en « Non renseignée », pour ne perdre aucun client ni aucune opération.
- Normalisation des libellés (villes mal saisies) et typage des colonnes.

## Modèle de données

Modèle en étoile, avec des relations « un à plusieurs » :

- `agences` → `clients`, `conseillers` → `clients`
- `clients` → `contrats` → `transactions`
- `clients` → `prets`, `produits` → `contrats`, `produits` → `prets`
- `Dim_Date` → `transactions[date_operation]` (relation active)
- `Dim_Date` → `prets[date_octroi]` (relation **inactive**, activée dans les mesures avec `USERELATIONSHIP`)

La relation `conseillers` → `agences` est désactivée pour éviter un double chemin de filtrage entre `agences` et `clients`.

## Mesures DAX principales

| Thème | Mesures |
|---|---|
| Activité | `Nb Transactions`, `Total Débits`, `Total Crédits`, `Flux Net` |
| Dépenses | `Dépenses` et `Revenus` (hors virements et épargne), `Dépenses Mois Précédent`, `Variation Dépenses %` |
| Crédit | `Nb Prêts`, `Nb Prêts à Risque`, `Taux Impayés %`, `Encours Crédit`, `Montant Impayés`, `Montant Octroyé par Date Octroi` |
| Clients | `Nb Clients`, `Revenu Mensuel Moyen`, `Nb Contrats Actifs`, `Produits par Client`, `Clients Multi-équipés`, `% Multi-équipés` |

Exemples :

```DAX
Dépenses = CALCULATE([Total Débits], NOT transactions[categorie] IN {"Virements sortants", "Épargne"})

Dépenses Mois Précédent = CALCULATE([Dépenses], DATEADD(Dim_Date[Date], -1, MONTH))

Montant Octroyé par Date Octroi = CALCULATE([Montant Octroyé], USERELATIONSHIP(Dim_Date[Date], prets[date_octroi]))
```

## Le rapport

### 1. Vue d'ensemble
Indicateurs clés, évolution mensuelle des dépenses et des revenus, dépenses par catégorie, filtres par année et par agence.

### 2. Crédits
Encours par type de prêt, taux d'impayés par agence, montants octroyés par année, répartition des prêts par statut.

![Crédits](2_credits.png)

### 3. Clients et agences
Revenu moyen par profession, clients par segment, portefeuille par conseiller avec une mise en forme conditionnelle sur le taux d'impayés.

![Clients et agences](3_clients_agences.png)

## Principaux enseignements

- **Saisonnalité** : les dépenses connaissent un pic chaque année en octobre, expliqué par la catégorie « Impôts ». Ce mois-là, le flux net devient négatif.
- **Structure des dépenses** : le logement représente environ un quart des dépenses, devant l'alimentation et les remboursements de crédit.
- **Crédit** : un encours de 11,2 M€, porté surtout par le crédit immobilier. Environ 3 % des prêts sont en impayé ou en contentieux.
- **Concentration du risque** : les impayés se concentrent sur quelques agences et sur quelques portefeuilles de conseillers, dont deux dépassent 20 %, contre 3,1 % en moyenne.
- **Clientèle** : en moyenne 2,9 produits actifs par client, et environ 65 % de clients multi-équipés (au moins 3 produits).

## Contenu du dépôt

```
├── Banque_Dashboard.pbix                         # Rapport Power BI
├── Banque_Dashboard.pdf                          # Export PDF du rapport
├── Theme_Banque_Sombre_Vert_GrandesPolices.json  # Thème de couleurs
├── vue_ensemble.png, 2_credits.png, 3_clients_agences.png  # Captures
└── README.md
```

## Outils

Power BI Desktop · Power Query · DAX · modélisation en étoile

## Auteur

**Espérance Djossou**, étudiant en Master 1 Statistique et Sciences des Données, Université de Montpellier
esperancedjoss@gmail.com
