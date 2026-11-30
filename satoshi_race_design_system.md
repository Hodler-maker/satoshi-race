---
name: "Satoshi Race — Arcade Showcase"
description: "Système de design lumineux et dynamique inspiré de la course arcade et de l'univers Bitcoin pour la vitrine mobile de Satoshi Race."
---

## Overview

Satoshi Race marie l'énergie d'une borne d'arcade rétro-moderne à la clarté éditoriale d'une page vitrine mobile. Le ton est vif, direct et accessible : des surfaces chaudes façon asphalte clair contrastées par l'ambre Bitcoin et le vert circuit, avec une hiérarchie typographique large et des chiffres tabulaires pour les scores et multiplicateurs.

## Colors

La palette repose sur un fond chaud façon papier-asphalte (`#FBF9F6`), un orange Bitcoin profond et lisible (`#944600`) pour les actions principales, et un vert circuit (`#2F6A39`) en couleur secondaire inspiré des bas-côtés de la piste. Le doré `#F7931A` est réservé aux accents décoratifs et icônes de satoshis.

```yaml
colors:
  primary: "#944600"
  on-primary: "#FFFFFF"
  primary-container: "#B95A00"
  on-primary-container: "#FFFBFF"
  secondary: "#2F6A39"
  on-secondary: "#FFFFFF"
  secondary-container: "#AEEFB1"
  on-secondary-container: "#336F3D"
  tertiary: "#005EA4"
  on-tertiary: "#FFFFFF"
  tertiary-container: "#0077CD"
  on-tertiary-container: "#FDFCFF"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#93000A"
  bitcoin-gold: "#F7931A"
  lightning-yellow: "#FFDD00"
  nitro-orange: "#FF4400"
  shield-cyan: "#00D4FF"
  magnet-magenta: "#C026D3"
  surface: "#FBF9F6"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#F5F3F0"
  surface-container: "#EFEEEB"
  surface-container-high: "#EAE8E5"
  on-surface: "#1B1C1A"
  on-surface-variant: "#564337"
  outline: "#897265"
  outline-variant: "#DDC1B2"
  inverse-surface: "#30312F"
  inverse-on-surface: "#F2F0ED"
```

## Typography

Une combinaison à fort contraste : **Syne** pour les titres larges et expressifs, **DM Sans** pour la lecture fluide sur mobile, et **Space Mono** pour les scores, distances, multiplicateurs de combo et raccourcis.

```yaml
typography:
  display-lg:
    fontFamily: "Syne"
    fontSize: 44px
    fontWeight: 800
    lineHeight: 48px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Syne"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Syne"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Syne"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-sm:
    fontFamily: "Syne"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "DM Sans"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "DM Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "DM Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "DM Sans"
    fontSize: 15px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Space Mono"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.4px
  mono-stat:
    fontFamily: "Space Mono"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: -0.3px
```

## Layout & Spacing

Grille fluide centrée pour mobile portrait (390px) avec marges latérales de `20px` et rythme vertical aéré de `32px` entre les sections principales. Les écarts internes suivent une échelle stricte de `4px`.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 20px
```

## Elevation & Depth

Hiérarchie par couches tonales douces (`surface` -> `surface-container-low` -> `surface-container-lowest`) et ombres ambiantes très diffuses teintées d'ambre sur les cartes principales, sans bordures lourdes ni effets glassmorphism.

## Shapes

Cartes d'arcade douces à `16px` sans bordure visible, boutons principaux en pilule complète (`9999px`) pour une prise en main tactile immédiate, et badges de télémétrie à `8px`.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  full: 9999px
```

## Motion & Micro-interaction

Réactivité arcade immédiate : les retours tactiles sur boutons et sélecteurs réagissent en `100ms`, tandis que les cartes et panneaux entrent avec une décélération franche en `220ms`. Aucune animation de boucle décorative.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Ton** : énergique, direct, complice — en français naturel, sans jargon crypto complexe ni anglicismes superflus (« sats », « bouclier », « aimant », « nitro ×2 »).
- **Casse** : phrase normale pour les titres et boutons, majuscules réservées aux badges mono courts (`COMBO ×2`, `TOP 5`).
- **Actions** : verbes d'action courts et concrets (« Jouer maintenant », « Voir les règles », « Lancer une course »).
- **Chiffres** : toujours formatés avec `tabular-nums` (`14 820 sats`, `1 240 m`, `14×`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
