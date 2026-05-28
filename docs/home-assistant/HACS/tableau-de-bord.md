---
title: HACS - Tableau de bord
tags:
- home-assistant
---

## Mini-graph-card

[https://github.com/kalkih/mini-graph-card](https://github.com/kalkih/mini-graph-card)

Une carte permettant d'afficher des graphiques minimalistes et personnalisables pour Lovelace

![mini-graph-card](assets/mini-graph-card.png){ align=left }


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

## battery-state-card

[https://github.com/maxwroc/battery-state-card](https://github.com/maxwroc/battery-state-card)

Carte d'état de la batterie pour Home Assistant. Elle affiche le niveau de batterie des appareils (entités) de façon colorée.

![mini-graph-card](assets/battery-state-card.png){ align=left }

## lovelace-fold-entity-row

[https://github.com/thomasloven/lovelace-fold-entity-row](https://github.com/thomasloven/lovelace-fold-entity-row)

Pliez et cachez les rangées dans les cartes Lovelace.

## lovelace-meteofrance-weather-card

[https://github.com/hacf-fr/lovelace-meteofrance-weather-card](https://github.com/hacf-fr/lovelace-meteofrance-weather-card)

Cette carte vous permet d'afficher les données de Météo France issue de l'[https://www.home-assistant.io/integrations/meteo_france/](intégration officielle HA Météo France).

## lovelace-entity-progress-card

[https://github.com/francois-le-ko4la/lovelace-entity-progress-card](https://github.com/francois-le-ko4la/lovelace-entity-progress-card)

Cete carte permets d'afficher des barres de progression dans vos entités

![lovelace-entity-progress-card](assets/entity-progress-card.png){ align=left }
