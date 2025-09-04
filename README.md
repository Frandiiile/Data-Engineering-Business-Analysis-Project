# Delivery Reliability & Returns Audit (local)

Projet 100% local pour pratiquer FastAPI (exposer des KPIs), pandas (analyse & data quality) et produire un rapport “business” en notebook.
Les données sont des CSV synthétiques réalistes (France, 2025) placés dans `data/`.

## Objectifs
- Construire une table d'analyse (orders × shipments × deliveries) avec pandas.
- Mesurer des KPIs: OTD (on-time delivery), lead time, AOV, revenue, return rate.
- Réaliser un audit qualité: complétude, intégrité référentielle, règles temporelles, duplicats, outliers.
- Exposer vos métriques via une API FastAPI.
- Rédiger des insights & recommandations directement dans un notebook.

## Structure du projet
delivery-audit-local/
  data/                         # CSV: orders, shipments, deliveries, customers
  api/
    main.py                     # FastAPI: KPIs, qualité, exploration
  lib/
    dq.py                       # Fonctions de DQ & KPIs (réutilisées par l'API)
  notebooks/
    00_step_by_step_business_report.ipynb  # pas-à-pas guidé
    01_business_report.ipynb                # version “propre”
  tests/
    test_dq.py                  # tests de base (chargement, DQ score, intégrité)
  requirements.txt
  README.md

## Démarrage rapide

### 1) Installer les dépendances
pip install -r requirements.txt

### 2) Lancer l'API FastAPI
uvicorn api.main:app --reload
# Ouvrir la doc: http://127.0.0.1:8000/docs

Endpoints principaux
- GET /health — statut & nombre de lignes chargées
- GET /kpi/overview?start=YYYY-MM-DD&end=YYYY-MM-DD
- GET /kpi/otd_by_region?start=YYYY-MM-DD&end=YYYY-MM-DD
- GET /kpi/returns_summary?start=YYYY-MM-DD&end=YYYY-MM-DD
- GET /quality/report — score DQ + composants
- GET /orders?limit=100&region=Île-de-France&carrier=LaPoste

Exemples
curl "http://127.0.0.1:8000/kpi/overview?start=2025-03-01&end=2025-05-31"
curl "http://127.0.0.1:8000/kpi/otd_by_region?start=2025-03-01&end=2025-05-31"
curl "http://127.0.0.1:8000/quality/report"

### 3) Ouvrir le notebook pas-à-pas
jupyter notebook notebooks/00_step_by_step_business_report.ipynb
- Suivre l’ordre des cellules : chargement → audit qualité → KPIs → découpages → insights.
- Personnaliser la section Recommandations avec vos chiffres.

### 4) Lancer les tests (optionnel)
pytest -q

## Modèle d’analyse (rappels)
- OTD (On-Time Delivery Rate): delivery_date <= promised_date
- Lead time: delivery_date - order_date (médiane, p95)
- AOV (Average Order Value): panier moyen
- Return rate: status == 'return' (+ top return_reason)

Data Quality (exemples de règles)
- Complétude: % de NaN par colonne
- Intégrité référentielle: shipments.order_id ⊆ orders.order_id, idem pour deliveries
- Temporalité: order_date <= ship_date <= delivery_date <= promised_date + 2j
- Duplicats: unicité de order_id
- Outliers: lead_time_days > 2 × p95

## Extensions rapides
- Endpoint /insights qui retourne automatiquement 4–5 recommandations calculées (seuils configurables).
- Auth simple API Key (en-tête) + rate limit.
- Export d’un executive summary en HTML/Markdown depuis le notebook.
- Tests supplémentaires: cas d’erreurs, règles de DQ spécifiques.

## Pitch (CV)
Delivery Reliability & Returns Audit (local) — API FastAPI exposant KPIs (OTD, lead time, AOV, return rate) et rapport qualité (complétude, intégrité, temporalité). Notebook business avec insights & recommandations (SLA ciblé, transporteurs, re-routing entrepôts). Résultats: 3 leviers priorisés (+2–4 pts OTD, −8–12% retours estimés).
