# Taste Skill — plugin Kimi Code

Portage du skill **tasteskill 2.5.1** de [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)
en plugin Kimi Code. Il fait construire des sites d'entreprise au niveau de `figma.com` et `x.ai` :
texte clair dans une voix propre, un système de design, une section par écran, bords gauche et droit
alignés, vraies photographies et vraie interface produit, entrée de héros, moments travaillés, effets
réservés aux pages tech et jeu, micro-interactions discrètes — le tout vérifié dans un vrai navigateur
par un contrôleur et une porte de finition.

## Contenu

```
taste-skill/
├── kimi.plugin.json              manifeste du plugin
├── locales/fr-FR.json            interface en français
├── LICENSE                       licence MIT d'origine
├── CHANGELOG.md                  journal des versions d'origine
└── skills/taste-skill/
    ├── SKILL.md                  le skill (règles, plan de page, déroulé)
    ├── references/               plans, copy, mise en page, effets, photos, porte…
    ├── scripts/                  gate, contrôleur, screenshots, perf, icônes, photos
    ├── assets/                   kit : starter, héros, sections, composants, scènes, UI
    └── library/                  palettes et couplets typographiques
```

## Prérequis

- **Node.js 22 ou plus** (`node --version`).
- **Chrome, Edge ou Chromium** installé : les scripts pilotent un navigateur sans interface. Si le
  navigateur n'est pas dans un emplacement standard, indiquez son chemin :

  ```bash
  export CHROME_PATH="/Applications/Brave Browser.app/Contents/MacOS/Brave Browser"
  export CHROME="$CHROME_PATH"   # effects.mjs lit CHROME
  ```

- `ffmpeg` est optionnel (vidéos).

## Installation

1. Ouvre `/plugins` dans Kimi Code, onglet **Custom** (« Install from a GitHub URL (or zip URL / local
   path) »).
2. Colle le chemin du dossier :

   ```
   /Volumes/D/PKG/plugins-kimi/taste-skill
   ```

3. Installe, puis relance Kimi Code (ou ouvre une nouvelle session) pour que le skill soit découvert.

Vérification : le skill doit apparaître sous le nom `design-taste-frontend`, et un prompt du type
« construis la page d'accueil d'un café » doit le charger.

## Utilisation

Demande simplement un site, une refonte, une page produit, une page d'accueil ou une revue de design.
Le skill s'active de lui-même sur ces tâches. Il travaille dans le dossier du projet :

```bash
# armer la porte avant d'écrire la première page
node "<plugin>/skills/taste-skill/scripts/gate.mjs" --start index.html \
  --kind <software|gaming|tech|product|service|place> \
  --category "<ce qui est vendu>" --primary "<action principale>"

# contrôler la page
node "<plugin>/skills/taste-skill/scripts/gate.mjs" index.html
```

La dernière ligne doit être `GATE: PASS` ou `GATE: OPEN` (trois tours au maximum). Les autres
contrôleurs (`consistency.mjs`, `assets/layout/check.mjs`, `shoot.mjs`, `perf.mjs`) sont décrits dans
`SKILL.md` et `references/gate.md`.

## Hook Stop (optionnel)

Le skill d'origine ajoutait la porte comme hook `Stop` via le frontmatter de `SKILL.md`. Kimi Code ne lit
pas les hooks d'un skill : ils se déclarent dans `config.toml`. Pour que la porte tourne automatiquement
à la fin d'un tour, ajoute ce bloc dans `~/.kimi-code/config.toml` (ou `$KIMI_CODE_HOME/config.toml`) :

```toml
[[hooks]]
event = "Stop"
command = 'node "/Volumes/D/PKG/plugins-kimi/taste-skill/skills/taste-skill/scripts/gate.mjs" --hook kimi'
timeout = 600
```

Le hook est global : il s'exécute dans toutes les sessions, mais la porte ne retient que les projets où
un build est armé (`.taste-skill/build.json`), sinon elle sort immédiatement. Un blocage est un code de
sortie 2 avec la raison sur stderr ; un arrêt autorisé n'affiche rien et sort en 0. Pour le retirer,
supprime le bloc `[[hooks]]` du fichier.

## Différences avec l'original

- `hooks:` retiré du frontmatter de `SKILL.md` (Kimi lit les hooks dans `config.toml`).
- `scripts/gate.mjs` accepte `--hook kimi` : blocage par code de sortie 2 + stderr, le protocole de
  Kimi, au lieu du JSON sur stdout utilisé par Claude Code et Codex.
- `references/gate.md` documente le hook Kimi à la place de Claude Code / Codex / Antigravity.
- Le reste des fichiers (références, scripts, assets, bibliothèque) est repris tel quel.

## Crédits

Skill original : **tasteskill 2.5.1**, © Leonxlnx, licence MIT — <https://github.com/Leonxlnx/taste-skill>.
Les exemples visuels et les crédits photo d'origine restent dans `assets/` et `CHANGELOG.md`.
