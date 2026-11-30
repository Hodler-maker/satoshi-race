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

## Circuits & Mondes (Paysages & Thématiques)

Chaque circuit rend hommage à un pionnier de la cryptographie et de Bitcoin, avec une atmosphère visuelle, un paysage procédural, un atout de gameplay et une palette dédiée :

1. **Ville de Satoshi** (Satoshi City) :
   - *Paysage* : Mégalopole cyberpunk, gratte-ciel scintillants aux vitres ambre et or, toits d'antennes relais aux balises rouges, enseignes holographiques « 21M » et trottoirs cybernétiques.
   - *Palette* : Asphalte anthracite sombre (`#1A1B1E`), bordures ambre Bitcoin (`#F7931A`), accotements noir obsidienne (`#101216`).
   - *Atout* : Vitesse max +10% & sats dorés plus fréquents.

2. **Hal Finney** (Crêtes Cypherpunk) :
   - *Paysage* : Forêts alpines de conifères givrés, sommets embrumés, congères moelleuses et pylônes de relais P2P aux balises vertes en hommage au tweet « Running bitcoin » (10 janv. 2009).
   - *Palette* : Asphalte givré bleu nuit (`#1E2836`), bordures cyan polaire (`#00D4FF`), accotements blanc givré (`#D2E4F0`).
   - *Atout* : Bouclier cryogénique protecteur (+30% de durée).

3. **Ron Rivest** (Rivest Cryptoplex) :
   - *Paysage* : Canyons de circuits imprimés aux pistes cuivrées et pastilles dorées, monolithes de serveurs quantiques noirs gravés des clés 🔑 RSA et de formules mathématiques (`p × q = n`, `e=65537`), cascades de données binaires (0/1).
   - *Palette* : Asphalte technique vert jade (`#0C1E18`), bordures néon matrix (`#00FF88`), accotements vert sombre (`#06130E`).
   - *Atout* : Algorithme de combo surpuissant (+45% de temps de maintien du combo).

4. **Nick Szabo** (Canyons Bit Gold) :
   - *Paysage* : Gorges et mesas de grès rouge, colonnes de temples antiques cybernétiques gravées de smart contracts algorithmiques, pépites d'or brut étincelantes et poussière dorée en suspension.
   - *Palette* : Asphalte terre cuite (`#3D261E`), bordures or solaire (`#FFA000`), accotements ocre désertique (`#C96A32`).
   - *Atout* : Filon d'or numérique (+2 SATS bonus par paquet de pièces).

5. **Adam Back** (Hashcash Highlands) :
   - *Paysage* : Crêtes basaltiques volcaniques, failles de magma en fusion incandescent, tours de refroidissement géothermiques fumantes alimentant les rigs de minage et tourbillons d'étincelles ardentes.
   - *Palette* : Asphalte noir basalte (`#141416`), bordures rouge lave (`#FF3D00`), accotements magma brûlé (`#380F07`).
   - *Atout* : Propulsion Nitro volcanique (+50% d'accélération et durée allongée).

6. **Wei Dai** (B-Money Oasis) :
   - *Paysage* : Lagons d'eau turquoise cristalline ondulante, pontons marins high-tech, palmiers cybernétiques aux frondes luminescentes, dômes géodésiques solaires et bulles holographiques.
   - *Palette* : Asphalte ardoise nautique (`#1E2C3A`), bordures turquoise étincelant (`#00E5FF`), accotements lagon profond (`#0B5666`).
   - *Atout* : Champ magnétique étendu (+35% de rayon d'aimant à sats).

