## Résumé / Summary
<!-- Ce que ça change, et le ticket lié (Fixes #123). -->

## Cause
<!-- Pour un bug : quel chemin de code ou quel comportement du pilote. -->

## Impact sur le cache des shaders / Shader cache impact
- [ ] **AUCUN / NONE** : ne touche ni `crates/victory-shader/` ni les clés de pipelines
- [ ] **PARTIEL / PARTIAL** : quelques shaders seulement
- [ ] **TOTAL / FULL** : la traduction ou la clé du cache change, tout se repréchauffe

## Cible / Target
- [ ] Toutes les cartes / all GPUs
- [ ] AMD seulement (réservé à AMD dans le code, ou désactivé par défaut)
- [ ] NVIDIA seulement

## Tests
- [ ] `cargo test --offline --locked -p xtask` passe
- [ ] `cargo xtask policy` passe
- [ ] Testé en jeu : carte, pilote, processeur, réglages : ...
- [ ] Mesure A/B alternée, fps natifs **sans** génération d'images : référence ... / essai ...
- [ ] Ou : tests unitaires seulement (dire pourquoi)

## Hygiène
- [ ] Un seul changement dans cette PR
- [ ] Aucun fichier du jeu, exe, dll, pdb, capture du jeu, ni lien vers une copie
- [ ] AI-assisted: yes / no
