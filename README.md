<div align="center">

# 🧬 974 DEPARTEMENT de la Cytosine & Séquence GTAC

**Page pédagogique interactive unissant quatre niveaux de lecture · Structure chimique → Double hélice 3D · 1 base azotée · 4 nucléotides · 6 liaisons hydrogène · Simulateur séquentiel temps réel**

[![Démo](https://img.shields.io/badge/Démo-gunout.github.io%2Fcytosine-000091?style=for-the-badge)](https://gunout.github.io/cytosine/)
[![Licence MIT](https://img.shields.io/badge/Licence-MIT-E1000F?style=for-the-badge)](LICENSE)
[![GitHub Pages](https://img.shields.io/github/deployments/gunout/cytosine/github-pages?label=Pages&style=for-the-badge&color=16a34a)](https://github.com/gunout/cytosine/deployments)
[![Dernier commit](https://img.shields.io/github/last-commit/gunout/cytosine?style=for-the-badge&color=1212ff)](https://github.com/gunout/cytosine/commits/main)
[![Taille repo](https://img.shields.io/github/repo-size/gunout/cytosine?style=for-the-badge)](https://github.com/gunout/cytosine)
[![Issues](https://img.shields.io/github/issues/gunout/cytosine?style=for-the-badge&color=E1000F)](https://github.com/gunout/cytosine/issues)
[![Stars](https://img.shields.io/github/stars/gunout/cytosine?style=for-the-badge&color=f59e0b)](https://github.com/gunout/cytosine/stargazers)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/fr/docs/Web/JavaScript)
[![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![Sans build](https://img.shields.io/badge/Build-0-16a34a?style=flat-square)](index.html)
[![Responsive](https://img.shields.io/badge/Responsive-Oui-000091?style=flat-square)](index.html)
[![4 paires](https://img.shields.io/badge/Paires-4-6d28d9?style=flat-square)](#présentation)
[![Sources](https://img.shields.io/badge/Sources-EPFL%20%2F%20LibreTexts%20%2F%20NCBI-000091?style=flat-square)](https://www.ncbi.nlm.nih.gov/)

</div>

---

## EXPLICATION :

2080

1106.( 974 ) <<< ce pourquoi le Departement est concerné .

582.524.450

302.280.244.206

153.149.131.113.93

73.80.69.62.51.42

28.45.35.34.28.23.19

3.25.20.15.19.9.14.5 = ( Base 10 ) C.Y.T.O.S.I.N.E

---

## Sommaire

- [Présentation](#présentation)
- [Fonctionnalités](#fonctionnalités)
- [Démo](#démo)
- [Architecture](#architecture)
- [Technologies](#technologies)
- [Installation locale](#installation-locale)
- [Personnalisation](#personnalisation)
- [Contribution](#contribution)
- [Signaler un bug](#signaler-un-bug)
- [Licence](#licence)
- [Remerciements](#remerciements)

---

## Présentation

**Cytosine & Séquence GTAC** est une page web **statique** (100 % front-end) qui réunit, sur **une seule page pédagogique**, **quatre niveaux de lecture de l'information génétique** :

- 🔬 **La cytosine (C)** — base pyrimidique, formule C₄H₅N₃O, appariement avec la guanine par 3 liaisons hydrogène, rôle épigénétique (5-méthylcytosine)
- 🧪 **La séquence 5′-GTAC-3′** — tétranucléotide canonique, complémentaire 3′-CATG-5′, site de restriction RsaI
- 🔗 **L'appariement des bases** — règles A–T (2 liaisons H) et G–C (3 liaisons H), clé de la réplication semi-conservative
- 🎮 **Un simulateur séquentiel 3D** — double hélice interactive construite avec Three.js, parcours base par base (G → T → A → C) avec surbrillance, liaisons hydrogène et panneau d'information dynamique

Le projet est pensé comme une **ressource pédagogique** pour les étudiants en biologie, les enseignants, ou toute personne curieuse de génétique moléculaire. Le référentiel scientifique s'appuie sur les sources **EPFL GraphSearch**, **LibreTexts Chemistry** et **NCBI**.

Aucune clé API, aucun backend, aucun tracking. Tout tourne dans le navigateur.

Le projet combine :

- une **fiche structurée** en deux cartes côte à côte (cytosine / séquence GTAC)
- un **schéma d'appariement** G≡C et un diagramme double brin GTAC / CATG
- un **simulateur 3D séquentiel** avec lecture automatique, navigation pas à pas, vitesse réglable
- des **contrôles caméra** complets (orbite, zoom, rotation auto)
- un **panneau d'information dynamique** qui explique chaque paire au fil du parcours
- une **légende colorée** par base (G / C / A / T) et par brin

---

## Fonctionnalités

### Contenu scientifique (4 niveaux)

- **Cytosine (C)** : formule, découverte (Kossel & Neumann, 1894), nucléosides (cytidine / désoxycytidine), instabilité (désamination en uracile), épigénétique (5-méthylcytosine)
- **Séquence GTAC** : lecture 5′→3′, complémentaire CATG (3′→5′), enzyme de restriction RsaI, contexte génomique, code génétique
- **Appariement des bases** : A–T (2 liaisons H), G–C (3 liaisons H), rôle dans la réplication semi-conservative
- **Simulateur 3D** : double hélice, 4 paires de bases, 10 liaisons hydrogène (3+2+2+3)
- **Badge circulaire** par base : G (bleu), C (orange), A (vert), T (rouge)
- **Étiquettes 3D** lisibles en permanence (sprites canvas)

### Simulateur 3D interactif

- **Double hélice** : squelettes sucre-phosphate hélicoïdaux (tubes bleu et orange)
- **Paires de bases** : sphères colorées avec leurs lettres G / T / A / C
- **Liaisons hydrogène réalistes** : 3 cylindres pour G–C et C–G, 2 cylindres pour T–A et A–T
- **Lecture séquentielle** : bouton ▶ Lecture qui enchaîne les positions 1 → 4 en boucle
- **Navigation manuelle** : ◀ Précédent / Suivant ▶ / ⟲ Réinitialiser
- **Vitesse réglable** : curseur de 0,4 s à 2,8 s par étape
- **Surbrillance active** : la paire courante grossit et pulse (emissive), les autres s'estompent
- **Rotation automatique** : activable / désactivable
- **Navigation caméra** : glisser pour pivoter, molette pour zoomer (OrbitControls)

### Interface

- Design épuré et responsive (mobile / tablette / desktop)
- Cartes interactives avec effets de survol
- Panneau d'information dynamique à chaque étape
- Légende colorée par base et par brin
- Page 100 % hors-ligne (hors CDN Three.js)

---

## Démo

**https://gunout.github.io/cytosine/**

> Si GitHub Pages n'est pas encore activé, ouvre simplement `index.html` dans ton navigateur.

---

## Architecture

- `index.html` : page unique (HTML + CSS + JS + scène Three.js intégrés)
- `LICENSE` : licence MIT
- `README.md` : documentation du projet

---

## Technologies

- **HTML5 / CSS3 / JavaScript (ES6)** : zéro framework, zéro build, zéro dépendance de compilation
- **Three.js (r128)** : rendu 3D de la double hélice et des liaisons hydrogène
- **OrbitControls** : navigation caméra (orbite, zoom, rotation automatique)
- **Canvas 2D** : génération des étiquettes 3D (sprites G / T / A / C)
- **CatmullRomCurve3 + TubeGeometry** : construction des squelettes hélicoïdaux
- **EPFL GraphSearch** : référence structurelle cytosine
- **LibreTexts Chemistry** : appariement des bases, liaisons hydrogène
- **NCBI** : contexte génomique, enzyme RsaI
- **Shields.io** : badges du README
- **GitHub Pages** : hébergement statique gratuit

---

## Installation locale

    git clone https://github.com/gunout/cytosine.git
    cd cytosine
    python3 -m http.server 8000

Puis ouvrir **http://localhost:8000**

**Important** : ne pas ouvrir `index.html` directement en `file://` — certains navigateurs bloquent le chargement des modules Three.js par CORS.

**Note CDN** : Three.js et OrbitControls sont chargés depuis un CDN. Une connexion internet est nécessaire pour afficher la 3D.

---

## Personnalisation

| Paramètre | Fichier | Description |
|---|---|---|
| `SEQ` | index.html | Tableau des 4 paires de bases (`{ b, c }` — brin 5′ / brin 3′) |
| `BASE_COLORS` | index.html | Couleurs par base (`G`, `C`, `A`, `T`) |
| `BONDS` | index.html | Nombre de liaisons H par base (`G:3, C:3, A:2, T:2`) |
| `DESC` | index.html | Descriptions pédagogiques affichées dans le panneau d'information |
| `R_BACKBONE` | index.html | Rayon du squelette hélicoïdal (défaut `1.45`) |
| `R_BASE` | index.html | Rayon des bases (défaut `0.72`) |
| `SPACING` | index.html | Espacement vertical entre paires (défaut `1.55`) |
| `TWIST` | index.html | Angle de torsion par paire (défaut `π × 0.22`) |
| `stepDuration` | index.html | Durée d'affichage par étape (défaut `1400 ms`, réglable via curseur) |
| `controls.autoRotate` | index.html | Rotation automatique de la caméra (case à cocher) |

---

## Contribution

Les contributions sont les bienvenues.

1. Fork le projet
2. Créer une branche : `git checkout -b feat/ma-fonctionnalite`
3. Commiter : `git commit -m "feat: ajout de ma fonctionnalité"`
4. Pousser : `git push origin feat/ma-fonctionnalite`
5. Ouvrir une Pull Request

### Convention de commits

- `feat` : nouvelle fonctionnalité
- `fix` : correction de bug
- `docs` : documentation
- `style` : formatage
- `refactor` : refactorisation
- `chore` : maintenance
- `data` : mise à jour de données (séquences, descriptions, couleurs, liaisons)
- `ci` : intégration continue

---

## Signaler un bug

Ouvrir une issue : **https://github.com/gunout/cytosine/issues**

Merci de préciser :

- Navigateur et version
- Système d'exploitation
- Étapes pour reproduire
- Message d'erreur (console F12)
- Capture d'écran si possible

---

## Licence

Ce projet est sous licence **MIT**. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

## Remerciements

- **EPFL GraphSearch** : référence structurelle de la cytosine
- **LibreTexts Chemistry** : appariement des bases et liaisons hydrogène
- **NCBI** : contexte génomique et enzyme de restriction RsaI
- **Three.js** : moteur de rendu 3D open source
- **OrbitControls** : contrôle caméra Three.js
- **Shields.io** : badges du README
- **Communauté open source**

---

<div align="center">

**Liberté · Égalité · Fraternité**

République Française  

**© 2026 · RECHERCHES SANITAIRES · gunout**

</div>

---

<div align="center">

### 🇫🇷 Gunout · 2026

![Made in France](https://img.shields.io/badge/Made_in-France-002395?style=flat-square&labelColor=FFFFFF&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA5MDAgNjAwIj48cmVjdCB3aWR0aD0iOTAwIiBoZWlnaHQ9IjYwMCIgZmlsbD0iIzAwMjM5NSIvPjxyZWN0IHdpZHRoPSI5MDAiIGhlaWdodD0iNDAwIiB5PSIxMDAiIGZpbGw9IiNmZmYiLz48cmVjdCB3aWR0aD0iOTAwIiBoZWlnaHQ9IjIwMCIgeT0iNDAwIiBmaWxsPSIjZWQyOTM5Ii8+PC9zdmc+)
![GitHub](https://img.shields.io/badge/GitHub-gunout-181717?style=flat-square&logo=github&logoColor=white)
![Year](https://img.shields.io/badge/2026-ED2939?style=flat-square&labelColor=FFFFFF)

<sub>© 2026 <strong>Gunout</strong> — Tous droits réservés.</sub>

</div>
