# Contribuer à TRIPLEX EDITION

*English below.*

Ce fork vise **30 fps natifs stables sur Radeon**, sans casser ce qui marche. Les règles
viennent de la méthode du projet larp, adaptées à un petit fork.

## Les branches

| Branche | Rôle |
|---|---|
| `main` | Version stable : ce que les releases contiennent. Ne doit jamais casser. |
| `test` | Essais : correctifs repris d'ailleurs, options nouvelles. On y teste en jeu avant `main`. |

Un correctif propre à un fabricant de carte reste réservé à ce fabricant (test du
fabricant dans le code) ou désactivé par défaut derrière une option.

## Règles des PR

1. **Une PR = un changement.** Un correctif, une optimisation ou une fonction. Une PR
   qui mélange plusieurs choses sera découpée : sinon, impossible de savoir laquelle a
   cassé quelque chose.
2. **Dire la cause.** Pour un bug : quel chemin de code ou quel comportement du pilote.
3. **Dire l'impact sur le cache des shaders.** Tout changement de `crates/victory-shader/`
   ou des clés de pipelines oblige les joueurs à repréchauffer :
   `AUCUN`, `PARTIEL` ou `TOTAL`. Chaque release l'indique.
4. **Dire honnêtement ce qui a été testé.** Carte, pilote, processeur, Windows, réglages,
   et la mesure : fps natifs **sans** génération d'images, mesurés en A/B alterné
   (référence, essai, référence, essai). Sinon, écrire « tests unitaires seulement ».
5. **Ce qui fait perdre des fps ou casse l'image est retiré**, même si l'idée était bonne.
6. **Avant chaque commit :** `cargo test --offline --locked -p xtask` et
   `cargo xtask policy` doivent passer.
7. **Aucun fichier du jeu**, aucun exe, dll, pdb, capture d'écran du jeu, clé ou lien
   vers une copie du jeu. Licence : GPL-3.0-or-later.
8. **Aide d'une IA :** l'indiquer (`AI-assisted: yes`).

## Signaler un bug

Ouvre un ticket avec le modèle « Bug » : il demande ta configuration et ton journal.
Les journaux sont dans `%LOCALAPPDATA%\revictory\logs\play-*.log` (le launcher a un
bouton pour ouvrir ce dossier). **Remplace ton nom d'utilisateur Windows** dans le
journal avant de l'envoyer.

---

## Contributing (English)

- `main` is stable (what releases ship); `test` is where changes are tried in game first.
- One PR = one change. State the root cause, the shader cache impact
  (`NONE` / `PARTIAL` / `FULL`), and exactly what was tested: GPU, driver, CPU, settings,
  and native fps **without** frame generation, measured as an alternated A/B. Otherwise say
  "unit-tested only".
- Vendor-specific fixes are gated to that vendor or off by default behind a switch.
- `cargo test --offline --locked -p xtask` and `cargo xtask policy` must pass.
- No game files, binaries, game screenshots, keys or links to copies of the game.
  GPL-3.0-or-later. Say `AI-assisted: yes` when it applies.
