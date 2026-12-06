# Analyse du Portefeuille Dalma Assurance (2021–2022)

Projet académique de *Business Intelligence* et d'analyse actuarielle sur **Power BI** portant sur l'analyse d'un portefeuille d'assurance animaux (chats et chiens) sur la période **2021–2022** : nettoyage et structuration des données, modélisation en étoile, création de mesures **DAX** et restitution via un tableau de bord interactif en deux pages.

**Auteurs :** Dimitrice WABO & Michelle MAKAMTE

---

## Objectif du Projet

Évaluer la performance et la sinistralité du portefeuille de **Dalma Assurance** en rapprochant les primes collectées et les sinistres remboursés, afin d'identifier les leviers de rentabilité, l'impact des garanties (santé, prévention, accident, maladie) et les segments d'animaux ou de races à surveiller.

---

## Démarche et Modélisation Power BI

1. **Nettoyage des données (Power Query) :** séparation de colonnes, suppression des doublons, correction des incohérences et traitement des valeurs `null`.
2. **Modèle relationnel en étoile :**
   - **Tables de faits :** `Prime` (`total_hthc`, `total_ht`, `total_ttc`, `health_hthc`, `prevention_hthc`, etc.) et `Sinistre` (`claims_reimbursed`, `claim_type`, `claim_close_month`, etc.).
   - **Tables de dimension :** `Animal` (`pet_id`, race, espèce, tranche d'âge) et `Calendrier` (`Date`).
   - **Gestion des relations :** relation active sur la date principale et relation alternative activée dynamiquement via `USERELATIONSHIP` pour l'analyse par date de règlement.
3. **Mesures DAX clés :**
   - **Primes & revenus :** `Prime HTHC`, `Prime HT`, `Prime TTC`, `Commission` (`[Prime HT] - [Prime HTHC]`), `Prime moyenne mensuelle`, `Commission annuelle par animal`.
   - **Volumétrie :** `Nb sinistres`, `Pet-mois`, `Animaux (distincts)`.
   - **Sinistralité & fréquence :** `S/P` (`DIVIDE([Sinistres], [Prime HTHC])`), `Fréquence mensuelle`, `Fréquence annualisée`, `Coût moyen`, ainsi que les déclinaisons `Sinistres Santé`, `Sinistres Prévention`, `Sinistres (date de règlement)`, `S/P (règlement)`, `S/P plafonné à 500 €` et `S/P cumulé`.

---

## Indicateurs Clés (KPI) du Portefeuille

| Indicateur | Valeur | Lecture rapide |
| :--- | :---: | :--- |
| **Nombre d'assurés** | **1 148** | Portefeuille jeune et en croissance (majorité < 1 an) |
| **Prime HTHC** | **147 037 €** | Croissance progressive des primes encaissées mois après mois |
| **Sinistres** | **141 592 €** | Consomment la quasi-totalité des primes reversées |
| **Loss Ratio (S/P)** | **96,30 %** | Équilibre fragile, mais en amélioration sur la période (baisse tendancielle) |
| **Fréquence annualisée** | **4,22** | Principal moteur de la sinistralité (incluant les actes de prévention) |
| **Coût moyen** | **54,13 €** | Montant moyen par sinistre relativement modéré |
| **Commission annuelle / animal** | **57,15 €** | Revenu net annuel moyen par animal |

---

## Principaux Enseignements

- **Dynamique du portefeuille :** montée en puissance des primes sur la période et baisse du *Loss Ratio* (d'environ `1,3` à `0,55` selon la période observée), accompagnée d'un taux de résiliation (*churn*) faible d'environ **4,36 %**.
- **Fréquence vs coût moyen :** la sinistralité est davantage tirée par la fréquence des sinistres que par leur coût moyen unitaire (`54,13 €`).
- **Type de sinistres (focus chats) :** sur un total d'environ **103 560 €** remboursés pour les chats, la **maladie** représente **45 %** des remboursements, la **prévention** **33 %** (avec un *S/P* autour de `1,45` supérieur à celui de la santé autour de `0,8` et une forte volatilité) et l'**accident** **22 %**.
- **Dispersion par race :** certaines races présentent un *S/P* supérieur à `1` — notamment **Bengal** (`1,24`) et **Maine coon** (`1,27`) côté chats (pourtant gros contributeurs en primes), ainsi que **spitz allemand**, **bouledogue français** et **golden retriever** (autour de `1,7`) côté chiens — tandis que d'autres comme l'**européen** (`0,24`) et le **siamois** (`0,33`) affichent un *S/P* nettement plus faible.
- **Effet des délais de règlement :** le recul des indemnisations en fin de période s'explique en partie par les délais de traitement et de règlement des dossiers.

---

## Points de Vigilance et Recommandations

- **Surveiller la prévention et les races à fort S/P :** analyser plus finement les plafonds, franchises ou conditions de prise en charge sur la prévention et sur les races dépassant un *S/P* de `1,0`.
- **Tenir compte des délais de règlement :** croiser systématiquement l'analyse par date de survenance et par date de règlement (`USERELATIONSHIP`) pour éviter de surinterpréter une baisse récente des sinistres.

---

## Structure du Projet

## Structure du Projet

```text
├── 1-2.png                                  # Capture d'écran du tableau de bord Power BI (page 1/2)
├── 2-2.png                                  # Capture d'écran du tableau de bord Power BI (page 2/2)
├── Powerpoint_Dalma.pptx                    # Présentation du projet et de l'analyse du portefeuille
├── Synthese_travail_pratique_Dalma.docx     # Synthèse détaillée (Power Query, modèle en étoile, mesures DAX)
└── README.md                                # Documentation complète du projet
