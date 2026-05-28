---
title: HACS - Tableau de bord
---

## Mini-graph-card

[https://github.com/kalkih/mini-graph-card](https://github.com/kalkih/mini-graph-card)

Une carte permettant d'afficher des graphiques minimalistes et personnalisables pour Lovelace

![Image title](assets/mini-graph-card.png){ align=left }


## lovelace-auto-entities

[https://github.com/Lint-Free-Technology/lovelace-auto-entities](https://github.com/Lint-Free-Technology/lovelace-auto-entities)

Remplissage automatique des cartes Lovelace avec les entités correspondant à certains critères.

```
type: custom:auto-entities
card:
  type: entities
  title: Prises Ikea
  show_header_toggle: false
filter:
  include:
    - entity_id:
        custom: switch.ikea_plug_*
        active_choice: custom
  exclude:
    - entity_id:
        custom: "*child_lock"
        active_choice: custom
sort:
  method: state
  reverse: true
```