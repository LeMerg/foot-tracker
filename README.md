# 🏆 FanLog

Site entre potes pour suivre tous les matchs qu'on regarde : foot, NBA et F1.
Chacun a son pseudo, coche ce qu'il a vu, et on se compare au classement.

👉 **En ligne : https://foot-tracker.pages.dev**

## Compétitions

- **Foot** : Premier League, La Liga, Bundesliga, Ligue 1, Serie A, Ligue des Champions, Ligue Europa, Conference League, Eredivisie, Jupiler Pro League, Liga Portugal
- **NBA**
- **Formule 1** (week-ends de course complets)

## Fonctionnalités

- Calendrier par jour, semaine ou mois (grille), avec filtres par ligue
- Statut des matchs en direct (à venir, live, terminé, reporté, annulé)
- Détail d'un match au clic : mi-temps et arbitre au foot, quart-temps en NBA, classement complet en F1
- Classement entre amis, filtrable par sport
- Profil avec stats perso : équipe la plus regardée, série de jours
- Ajout manuel d'un match qui manque
- Même profil sur plusieurs appareils
- Récaps automatiques sur Discord après chaque soirée de matchs, un salon par sport
- Version mobile avec barre de navigation en bas

## Stack

React, Vite, Tailwind CSS, Supabase (base de données, Edge Functions, cron), Cloudflare Pages.
Données : football-data.org, Highlightly, balldontlie, OpenF1.

---

© 2026 LeMerg. Tous droits réservés. Code consultable uniquement, voir [LICENSE](LICENSE).
