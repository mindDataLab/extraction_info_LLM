# Contexte de création du projet

Source : [Google Doc "Sprint IA des rédactions"](https://docs.google.com/document/d/1OK0Cx6ivh4hVnxd9jSM3mxbfRlefZ2fyRhOOk4iFFAY/edit) — journal de bord du projet, alimenté d'octobre 2025 à avril 2026. Ce fichier en est une synthèse ; se référer au doc source pour le détail (captures d'écran de bugs, formulation exacte des retours utilisateurs).

## Origine

Projet initié par **Samuel Adonai** (développeur du Groupe mind) en **octobre 2025**, dans le cadre du **"Sprint IA des rédactions"** — pas une formation isolée, un chantier suivi dans la durée. Premier prototype sur **LM Studio en local** avec un modèle **Mistral AI**. Aymeric a repris la main en **décembre 2025** (compte Streamlit Cloud `mindDataLab`, redéploiement).

## Objectif métier

Remplacer la saisie manuelle de brèves dans des bases de données (Google Sheet, Baserow) par une extraction automatisée via LLM — tâche jugée chronophage et à faible valeur ajoutée (exemple cité : ~30 min pour saisir 4 brèves de levées de fonds à la main).

Cas d'usage envisagés :
- **mind Health** — levées de fonds des start-up e-santé (cas principal, le seul réellement validé en usage courant ; testeuse : **Coralie Baumard**).
- **mind Fintech** — initiatives des GAFAM/BATX dans la finance ("Techfin").
- **mind Media** — tracker "Gains de budgets" (changements d'agence des annonceurs).

Référence éditoriale citée dans le doc : l'article d'Adrian Holovaty sur l'intérêt de structurer les données journalistiques plutôt que de les laisser en texte libre.

## Choix techniques motivés dans le doc

- **Streamlit** retenu car l'app est "full Python" (pas de compétence JS requise côté cellule Data & Lab).
- **Repo GitHub public** : contrainte du plan gratuit Streamlit Cloud ("pour être déployée, le repository doit rester public"). Samuel envisageait une bascule vers une offre payante (Snowflake ou autre) pour pouvoir le passer en privé le jour où ce serait nécessaire.
- **Python 3.11** imposé par une dépendance qui ne supportait pas encore 3.13 à l'époque.
- **Supabase** utilisé comme hébergement PostgreSQL — compte hébergé chez **Samuel**, pas sur un compte de la cellule Data & Lab (raison du choix non explicitée dans le doc).
- Prompting n-shot limité à 3 exemples en local sur LM Studio par manque de puissance machine — motivation implicite du passage à OpenAI en production (plus d'exemples possibles, pas de serveur à maintenir).

## Point de vigilance : repo public

**Le repo GitHub de ce projet doit rester public pour que le déploiement Streamlit Cloud gratuit fonctionne.** Ça ne contredit pas la contrainte "jamais de contenu abonnés accessible sans authentification" du `CLAUDE.md` racine de `Data_et_Lab` : l'app elle-même a sa propre authentification (users/password, voir `database.py`), et ce que contient le repo (code, prompts, templates de config) n'est pas du contenu éditorial réservé aux abonnés. Mais rester vigilant si un jour un prompt ou un exemple contient des extraits d'articles non publics, ou si le `.env`/`credentials.json` finissait par être commité par erreur (voir section "Fichiers sensibles" du `CLAUDE.md`).

## Suivi utilisateurs

- **4 décembre 2025** — test avec Coralie (mind Health) : bugs identifiés sur le filtre "Mot-clé" WordPress (cherchait dans le texte libre, aurait dû chercher dans les Tags) et sur l'export Google Sheets (dépendances `gspread`/`oauth2client` manquantes) — corrigés par Samuel.
- **17 décembre 2025** — whitelist par email mise en place pour bloquer les accès externes à l'app déployée. Test d'ampleur par Coralie sur 15 brèves : 8 extractions sur 12 sans erreur, gain de temps estimé à 15-30 min par rapport à la saisie manuelle.
- **4 mars puis 8 avril 2026** — retours de **Raphaële** (mind Media) sur le tracker "Gains de budgets" : conclusion que l'outil n'apporte pas forcément de gain pour ce cas d'usage précis, car l'essentiel du travail de Raphaële porte sur des informations absentes du communiqué de presse (ancienne agence, montant, groupe annonceur — nécessite des recherches Google/RECMA/mail), pas sur l'extraction du communiqué en elle-même. Raphaële serait plutôt intéressée par un bot de veille sur le BOAMP (marchés publics) — piste non développée dans ce projet.

## Idées évoquées, non implémentées

- Détecter dans les articles des mouvements/nominations de personnalités déjà fichées, pour alerter qu'une fiche référentiel est à mettre à jour (recoupe la skill `veille_nominations` et le projet `IA/Fiches_societes_personnalites`).
- Comparer des brèves/articles de rachats-M&A avec le référentiel de fiches sociétés.
- Extraire des données depuis les accords d'entreprise surveillés sur Légifrance (recoupe la skill `qualification_accords_entreprise`).
- Enrichir automatiquement des fiches sociétés à partir d'articles.
- Résumer par IA les documents du bot de surveillance entreprises (bilans, PV d'AG) — jugé hors périmètre direct de ce projet (recoupe plutôt `Sujets_transverses/Outil_surveillance_entreprises`, skill `analyse_alertes_entreprises`).

## Administration

Accès admin Streamlit Cloud via le compte **datalab@mind.eu.com**. Les clés API utilisées en production sont celles de Samuel, renseignées dans les secrets Streamlit (voir `STREAMLIT_CLOUD_DEPLOY.md`, non commité).
