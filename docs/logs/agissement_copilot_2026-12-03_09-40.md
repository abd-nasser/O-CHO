# Agissement Copilot

## Identite et horodatage

- Agent : Copilot SDK dans VS Code
- Debut : 2026-12-03 09:40 UTC
- Fin : 2026-12-03 09:40 UTC

## Objectif

Modifier le dossier de design pour qu'il corresponde a l'architecture technique
du plan strategique Django, sans conserver comme reference la maquette TanStack React.

## Fichiers crees / modifies

- Modifie : `PLANS/ocho_design.md`
- Cree : `docs/parcours.md`
- Cree : `docs/logs/agissement_copilot_2026-12-03_09-40.md`

## Details techniques et decisions

- Conservation des elements purement visuels de la maquette : marque, palette,
  typographie, responsive, catalogue, frais, statuts visibles et parcours UX.
- Remplacement de TanStack Start, React, Vite, Tailwind V4 React et Lovable Cloud
  par la stack imposee : Django 5.x, HTMX, Alpine.js, TailwindCSS, DaisyUI,
  Django Channels, Redis, PostgreSQL et pywebpush.
- Explicitement pose Django Templates et les partials HTMX comme architecture
  d'ecrans et d'interactions.
- Ajoute les contraintes de securite, les WebSockets, la PWA, les webhooks,
  les roles et les règles de stock du plan directeur.
- Mise en place initiale du parcours global au format de traçabilité demandé.

## Tests et vérifications

- Vérification du fichier Markdown apres remplacement.
- Aucun test applicatif lance : modification documentaire uniquement.

## Points d'attention

- Le plan directeur indique Django 5.x, alors que `requirements.txt` contient déjà
  Django 6.0.4 ; la compatibilite effective devra être vérifiée avant démarrage.
- Les prochaines implémentations doivent reprendre
  `plan_strat_gique_et_architecture_technique_o_cho.md`
  comme plan technique prioritaire.
