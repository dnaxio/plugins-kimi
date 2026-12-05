# Frontend Design — plugin Kimi Code

Portage du skill **frontend-design** d'[anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/frontend-design)
en plugin Kimi Code. Le skill demande de concevoir comme un directeur artistique de studio : une
identité visuelle propre au sujet du brief, pas les recettes qui font reconnaître une page générée.
Il couvre la direction esthétique, la typographie, la mise en page et la rédaction des textes
d'interface, avec un travail en deux passes — plan de design, puis revue du plan contre le brief
avant d'écrire la moindre ligne de code.

## Contenu

```
frontend-design/
├── kimi.plugin.json                    manifeste du plugin
├── locales/fr-FR.json                  interface en français
├── LICENSE                             licence Apache 2.0 d'origine
└── skills/frontend-design/
    ├── SKILL.md                        le skill (principes, process, critique, rédaction)
    └── LICENSE.txt                     licence citée par le frontmatter du skill
```

Le `SKILL.md` est repris tel quel depuis le dépôt d'origine, à une exception près : une courte
section **Checking your work in Kimi Code** a été ajoutée à la fin pour la vérification visuelle
dans le navigateur intégré (captures aux largeurs 1440, 1024, 768 et 390 px, navigation au clavier,
mouvement réduit). Aucun autre passage n'a été modifié.

## Installation

1. Ouvre `/plugins` dans Kimi Code, onglet **Custom** (« Install from a GitHub URL (or zip URL / local
   path) »).
2. Colle le chemin du dossier :

   ```
   /Volumes/D/PKG/plugins-kimi/frontend-design
   ```

3. Installe, puis relance Kimi Code (ou ouvre une nouvelle session) pour que le skill soit découvert.

Vérification : le skill doit apparaître sous le nom `frontend-design`, et un prompt du type
« crée la page d'accueil d'un studio de céramique » doit le charger.

## Utilisation

Demande simplement une nouvelle interface, une refonte, un changement de style ou une revue de
design. Le skill s'active de lui-même sur ces tâches et suit ce déroulé :

1. **Cadrer le sujet** — si le brief ne dit pas ce qu'est le produit, proposer un sujet concret,
   un public et un objectif principal, et confirmer.
2. **Plan de design** — 4 à 6 couleurs nommées en hexadécimal, une ou deux familles typographiques
   avec leurs rôles, un concept de mise en page (prose + wireframes ASCII, alignement), et les
   principes qui rendent la page propre à ce brief.
3. **Revue du plan** — repérer ce qui ressemble encore au rendu par défaut d'une page quelconque,
   corriger, expliquer ce qui a changé et pourquoi, puis seulement écrire le code.
4. **Construction et autocritique** — dépenser l'audace à un seul endroit, respecter le plancher de
   qualité (responsive jusqu'au mobile, focus clavier visible, `prefers-reduced-motion`, couleurs
   accessibles), et corriger la page à partir de captures d'écran.

Le skill ne comporte ni script ni dépendance : aucun prérequis au-delà de Kimi Code.

## Licence

Le contenu d'origine est publié par Anthropic sous **Apache License 2.0** (voir `LICENSE` et
`skills/frontend-design/LICENSE.txt`). Le manifeste, la locale française, le README et la section
ajoutée au `SKILL.md` sont des ajouts du portage et restent sous la même licence.
