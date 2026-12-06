# Analyse du Portefeuille Dalma Assurance (2021–2022)

Projet académique de *Business Intelligence* et d'analyse actuarielle sur **Power BI** portant sur l'analyse d'un portefeuille d'assurance animaux (chats et chiens) sur la période **2021–2022** : nettoyage et structuration des données, modélisation en étoile, création de mesures **DAX** et restitution via un tableau de bord interactif en deux pages[cite: 10, 11].

**Auteurs :** Dimitrice WABO & Michelle MAKAMTE[cite: 10, 11]

---

## Objectif du Projet

Évaluer la performance et la sinistralité du portefeuille de **Dalma Assurance** en rapprochant les primes collectées et les sinistres remboursés, afin d'identifier les leviers de rentabilité, l'impact des garanties (santé, prévention, accident, maladie) et les segments d'animaux ou de races à surveiller[cite: 10, 11].

---

## Démarche et Modélisation Power BI

1. **Nettoyage des données (Power Query) :** séparation de colonnes, suppression des doublons, correction des incohérences et traitement des valeurs `null`[cite: 10, 11].
2. **Modèle relationnel en étoile :**
   - **Tables de faits :** `Prime` (`total_hthc`, `total_ht`, `total_ttc`, `health_hthc`, `prevention_hthc`, etc.) et `Sinistre` (`claims_reimbursed`, `claim_type`, `claim_close_month`, etc.)[cite: 10, 11].
   - **Tables de dimension :** `Animal` (`pet_id`, race, espèce, tranche d'âge) et `Calendrier` (`Date`)[cite: 10, 11].
   - **Gestion des relations :** relation active sur la date principale et relation alternative activée dynamiquement via `USERELATIONSHIP` pour l'analyse par date de règlement[cite: 10, 11].
3. **Mesures DAX clés :**
   - **Primes & revenus :** `Prime HTHC`, `Prime HT`, `Prime TTC`, `Commission` (`[Prime HT] - [Prime HTHC]`), `Prime moyenne mensuelle`, `Commission annuelle par animal`[cite: 11].
   - **Volumétrie :** `Nb sinistres`, `Pet-mois`, `Animaux (distincts)`[cite: 11].
   - **Sinistralité & fréquence :** `S/P` (`DIVIDE([Sinistres], [Prime HTHC])`), `Fréquence mensuelle`, `Fréquence annualisée`, `Coût moyen`, ainsi que les déclinaisons `Sinistres Santé`, `Sinistres Prévention`, `Sinistres (date de règlement)`, `S/P (règlement)`, `S/P plafonné à 500 €` et `S/P cumulé`[cite: 11].

---

## Indicateurs Clés (KPI) du Portefeuille

| Indicateur | Valeur | Lecture rapide |
| :--- | :---: | :--- |
| **Nombre d'assurés** | **1 148** | Portefeuille jeune et en croissance (majorité < 1 an)[cite: 10, 11] |
| **Prime HTHC** | **147 037 €** | Croissance progressive des primes encaissées mois après mois[cite: 10, 11] |
| **Sinistres** | **141 592 €** | Consomment la quasi-totalité des primes reversées[cite: 10, 11] |
| **Loss Ratio (S/P)** | **96,30 %** | Équilibre fragile, mais en amélioration sur la période (baisse tendancielle)[cite: 10, 11] |
| **Fréquence annualisée** | **4,22** | Principal moteur de la sinistralité (incluant les actes de prévention)[cite: 10, 11] |
| **Coût moyen** | **54,13 €** | Montant moyen par sinistre relativement modéré[cite: 10, 11] |
| **Commission annuelle / animal** | **57,15 €** | Revenu net annuel moyen par animal[cite: 10, 11] |

---

## Principaux Enseignements

- **Dynamique du portefeuille :** montée en puissance des primes sur la période et baisse du *Loss Ratio* (d'environ `1,3` à `0,55` selon la période observée), accompagnée d'un taux de résiliation (*churn*) faible d'environ **4,36 %**[cite: 10].
- **Fréquence vs coût moyen :** la sinistralité est davantage tirée par la fréquence des sinistres que par leur coût moyen unitaire (`54,13 €`)[cite: 10].
- **Type de sinistres (focus chats) :** sur un total d'environ **103 560 €** remboursés pour les chats, la **maladie** représente **45 %** des remboursements, la **prévention** **33 %** (avec un *S/P* autour de `1,45` supérieur à celui de la santé autour de `0,8` et une forte volatilité) et l'**accident** **22 %**[cite: 10].
- **Dispersion par race :** certaines races présentent un *S/P* supérieur à `1` — notamment **Bengal** (`1,24`) et **Maine coon** (`1,27`) côté chats (pourtant gros contributeurs en primes), ainsi que **spitz allemand**, **bouledogue français** et **golden retriever** (autour de `1,7`) côté chiens — tandis que d'autres comme l'**européen** (`0,24`) et le **siamois** (`0,33`) affichent un *S/P* nettement plus faible[cite: 10].
- **Effet des délais de règlement :** le recul des indemnisations en fin de période s'explique en partie par les délais de traitement et de règlement des dossiers[cite: 10].

---

## Points de Vigilance et Recommandations

- **Surveiller la prévention et les races à fort S/P :** analyser plus finement les plafonds, franchises ou conditions de prise en charge sur la prévention et sur les races dépassant un *S/P* de `1,0`[cite: 10, 11].
- **Tenir compte des délais de règlement :** croiser systématiquement l'analyse par date de survenance et par date de règlement (`USERELATIONSHIP`) pour éviter de surinterpréter une baisse récente des sinistres[cite: 10, 11].
- **Confidentialité & données :** le fichier `.pbix` peut contenir des données ou paramètres locaux à vérifier avant publication ; veiller à ne diffuser aucune donnée sensible ou confidentielle[cite: 9].

---

## Structure du Projet

```text
├── Analyse_portefeuille_Dalma_Dimitrice&Michelle.pbix  # Rapport et modèle Power BI
├── screenshots/                                        # Captures d'écran du tableau de bord (optionnel)
├── .gitignore                                          # Exclusion des fichiers temporaires / lourds
└── README.md                                           # Documentation du projet
