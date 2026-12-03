# Ndeye Penda SARR

### Business Analyst · Data & BI · Développeuse full stack

**Stagiaire Business Analyst – Digitalisation chez Maad** (Dakar) depuis décembre 2026. Étudiante en **Master 2 Business Intelligence** à l'Université Cheikh Anta Diop, formée au **Développement Data** à l'Orange Digital Center, lauréate du **2e prix du Force-N Innovation Challenge 2026**.

Je transforme des données dispersées en indicateurs fiables : modélisation, SQL, contrôles de qualité, tableaux de bord Power BI, et quand il le faut, l'application qui va avec.

📍 Dakar, Sénégal · [LinkedIn](https://www.linkedin.com/in/ndeyependasarr)

---

## 📊 Projets data et BI

### [Pipeline IMF](https://github.com/NdeyePendaSarr/imf-data-pipeline) — de l'opération bancaire aux états financiers
Projet individuel · institution de microfinance fictive · [Documentation dbt](https://ndeyependasarr.github.io/imf-data-pipeline/)
- Opérations brutes ingérées dans PostgreSQL, transformées par dbt en schéma en étoile, écritures en partie double, balances, compte de résultat et bilan (logique SYSCOHADA), KPI de portefeuille (PAR 30).
- Orchestration Airflow quotidienne (backfill d'un exercice complet) et tableau de bord Power BI.
- Même projet dbt porté sur BigQuery, avec comparaison automatique des deux moteurs (71 mesures, 0 écart) ; 395 tests de données dbt et 227 tests pytest en CI.

`Python` `SQL` `dbt` `PostgreSQL` `Airflow` `BigQuery` `Power BI` `Docker`

### [EduSmart Decision Platform](https://github.com/NdeyePendaSarr/edusmart-decision-platform) — plateforme BI de bout en bout
Projet individuel, Orange Digital Center
- Pipeline ELT depuis 5 sources (PostgreSQL, MySQL, CSV, MongoDB, Redis) vers un entrepôt en constellation : 8 faits, SCD 2.
- Portes de qualité de G0 à G6 : 159 946 anomalies détectées et tracées ; 399 tests en CI.
- 8 KPI et tableau de bord Power BI (Power Query, DAX).

`Python` `SQL` `ELT` `Data Warehouse` `Data Quality` `Power BI` `Docker`

### [Nataal Retail](https://github.com/rassoul01-byte/Yakaarou_Diaykaat_BI) — plateforme data pour un e-commerçant
Projet d'équipe, Orange Digital Center · **cheffe de groupe et contributrice principale** (143 commits sur 236, hors fusions)
- Traitements par lots et en flux : Kafka, catalogue MongoDB indexé dans Elasticsearch, DAG Airflow.
- Qualité des données (taux de rejet, quarantaine) et entrepôt PostgreSQL en étoile avec SCD 2 ; 948 tests, CI.
- Modèle de ré-achat à 180 jours (scikit-learn, 4 algorithmes comparés) et tableau de bord Power BI des ventes.

`Python` `Kafka` `Airflow` `PostgreSQL` `MongoDB` `Elasticsearch` `scikit-learn` `Power BI`

### [Student Data Pipeline](https://github.com/NdeyePendaSarr/student-data-pipeline) — ingestion et réconciliation de données
Projet individuel, Orange Digital Center
- Ingestion JSON → PostgreSQL idempotente : validation Pydantic, quarantaine motivée, journal des imports.
- Réconciliation de deux sources sans doublon ; API FastAPI, interface React, 76 tests en CI.

`Python` `FastAPI` `Pydantic` `PostgreSQL` `Pytest` `React`

---

## 💻 Applications

### [Cotiz](https://github.com/NdeyePendaSarr/cotiz-app-public) — trésorerie de tontines et de collectes
Projet personnel, conçu pour mon propre usage de trésorière (famille, tontines, collectes)
- Saisie des paiements Wave, Orange Money et espèces, rapprochement du soir, relances WhatsApp ; garde-fous sur l'argent.
- Next.js 16, React 19, TypeScript, Prisma, PostgreSQL (Supabase) avec RLS.
- 550 tests unitaires et 80 tests d'intégration en CI.

`Next.js` `React` `TypeScript` `Prisma` `PostgreSQL` `Supabase`

### [PharmaNPS](https://github.com/NdeyePendaSarr/pharmacy-management) — gestion de pharmacie
Projet académique en binôme (2025), repris et développé seule en 2026 · [Démo](https://pharmanps-aloucoding-b8ex.onrender.com/)
- Rôles Pharmacien et Vendeur, prix recalculés côté serveur, ordonnances contrôlées.
- Ventes simultanées sans survente : transactions, verrous et contrainte de stock en base.
- 176 tests, CI GitHub Actions.

`Django` `Python` `PostgreSQL` `GitHub Actions`

### [CV Reader](https://github.com/NdeyePendaSarr/cv-reader) — lecture de CV avec validation humaine
Projet personnel · [Démo](https://cv-reader-ruddy.vercel.app) (CV fictifs uniquement)
- Extraction d'un CV en PDF par un modèle de langage, fiche validée par schéma puis **vérifiée champ par champ par une personne**.
- Comparaison critère par critère avec une offre, chaque critère justifié par un extrait, sans score ni décision automatique.
- 270 tests Vitest en CI, en-têtes de sécurité.

`Next.js` `TypeScript` `API Claude` `Zod` `Vitest`

### [Teranga Table](https://github.com/NdeyePendaSarr/teranga-table) — réservation de restaurant
Projet personnel, restaurant fictif · [Démo](https://teranga-table.vercel.app)
- API Node.js (routes Next.js), validation zod partagée, PostgreSQL (Neon, Drizzle), e-mails Brevo.
- Admin protégé par JWT, limitation de débit par IP ; fonctionne sans JavaScript.
- 164 tests Vitest en CI.

`Next.js` `Node.js` `TypeScript` `PostgreSQL` `Drizzle` `zod` `Vitest`

### [FocusDay](https://github.com/NdeyePendaSarr/focus-day) — carnet d'apprentissage
Projet personnel · [Démo sans compte](https://focus-day-demo.vercel.app/) · en production depuis le 31 août 2026
- Supabase / PostgreSQL avec RLS, migrations versionnées, mises à jour optimistes avec restauration.
- Next.js 16, React 19, TypeScript ; 128 tests Vitest en CI.

`Next.js` `React` `TypeScript` `Supabase` `PostgreSQL` `Vitest`

### Autres projets web

| Projet | En bref | Stack | Démo |
|---|---|---|---|
| [**Daba Glow**](https://github.com/NdeyePendaSarr/daba-glow) | Site vitrine d'un salon de beauté à Mbour (projet bénévole) | Next.js · Tailwind | [Ouvrir](https://daba-glow.vercel.app/) |
| [**Bourse Hub**](https://github.com/NdeyePendaSarr/bourse-hub) | Annuaire de bourses d'études pour étudiants sénégalais | JavaScript | [Ouvrir](https://ndeyependasarr.github.io/bourse-hub/) |
| [**AgenceImmo**](https://github.com/NdeyePendaSarr/real-estate-management) | Gestion immobilière, projet de Licence repensé (MVC, rôles, sécurité) | PHP · MySQL | [Ouvrir](https://agence-immo.42web.io/) |

🏆 **CashBrain**, 2e prix du Force-N Innovation Challenge 2026 : application mobile de recouvrement pour commerçants (React Native, SQLite hors ligne, saisie vocale), développée en équipe.

---

## 🛠️ Compétences

| Domaine | Outils |
|---|---|
| Analyse et BI | SQL · Excel · Power BI · Power Query · DAX · modélisation dimensionnelle (étoile, constellation, SCD 2) · qualité des données |
| Data Engineering | Python · dbt · Airflow · Kafka · ETL / ELT · Docker · BigQuery |
| Bases de données | PostgreSQL · MySQL · MongoDB · Redis · Elasticsearch |
| Développement | FastAPI · Django · React · Next.js · TypeScript · React Native · Node.js · Prisma · Drizzle · Supabase |
| Qualité logicielle | Pytest · Vitest · GitHub Actions · Git |

---

## 🎓 Parcours

- **Stagiaire Business Analyst – Digitalisation** — Maad, Dakar (depuis décembre 2026)
- **Master 2 Business Intelligence** — Université Cheikh Anta Diop (en cours)
- **Développement Data, parcours Data Engineer** — Orange Digital Center (2026)
- **Master 1 Informatique** — Université Cheikh Anta Diop
- **Licence Informatique** — Université Cheikh Anta Diop
