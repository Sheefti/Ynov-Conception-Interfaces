# Rendu TP1 — Auditer et structurer un parcours

> Projet **SUPERVA** · Variante ROBO · [Retour au README](README.md) · [Fichier Figma](https://www.figma.com/design/XAOqNC6unAqvC555IN0IfD/TP-Interfaces)

## Sommaire

1. [Méthode](#1-méthode)
2. [Audit des écrans R1 → R4](#2-audit-des-écrans-r1--r4)
3. [Cadrage](#3-cadrage)
4. [Wireframes basse fidélité](#4-wireframes-basse-fidélité)
5. [Checklist WCAG 2.1 AA](#5-checklist-wcag-21-aa)
6. [Difficultés et trade-offs](#6-difficultés-et-trade-offs)

---

## 1. Méthode

Chaque friction relevée est reliée à une loi du cours ou à un critère WCAG 2.1 AA.

| Loi / référentiel | Question posée à l'écran |
|---|---|
| **Fitts** | Les actions critiques sont-elles grandes, isolées et faciles à atteindre ? |
| **Hick** | Combien de choix simultanés ? Les options arrivent-elles au bon moment ? |
| **Miller** | L'information est-elle regroupée en blocs lisibles (chunking) ? |
| **Gestalt** | Proximité, similarité, continuité, clôture |
| **WCAG 2.1 AA** | Perceptible · Utilisable · Compréhensible · Robuste |

Dans Figma (page `01 - Cadrage`), chaque écran est présenté en **avant / après**. Les repères ①②③ placés sur les deux versions correspondent aux corrections principales listées ci-dessous.

---

## 2. Audit des écrans R1 → R4

### R1 · ArmCtl — bras robotisé 6 axes

| Avant | Après |
|---|---|
| ![R1 avant](<assets/audits/AVANT – R1 ArmCtl (capture d'origine, import PDF).png>) | ![R1 après](<assets/audits/APRÈS – R1 ArmCtl corrigé.png>) |

**Frictions relevées**

| Thème | Friction | Loi / critère |
|---|---|---|
| Sécurité | STOP et Reset sont collés : une action d'arrêt et une action de remise en marche sont à portée du même geste | Fitts · Gestalt proximité |
| Sécurité | STOP et Reset ont une taille similaire : la fonction de sécurité ne se démarque pas | Gestalt similarité |
| Sécurité | STOP placé dans l'en-tête, sans zone sécurité dédiée | Fitts · Gestalt clôture |
| Sécurité | STOP n'a pas la taille d'un bouton critique (pas plus grand que les autres) | Fitts |
| Sécurité | Libellé "Reset" ambigu : on ne sait pas ce qui est réinitialisé | WCAG 2.4.6 |
| Sécurité | Reset sans confirmation visible alors qu'il modifie l'état du robot | WCAG 3.3.4 (par analogie) |
| Jog | 12 boutons "− / +" affichés en même temps | Hick |
| Jog | Boutons "− / +" petits | Fitts |
| Jog | Boutons "− / +" collés : risque d'actionner le mauvais axe ou le mauvais sens | Fitts |
| Jog | Les 12 boutons sont identiques : seul le petit libellé J1, J2… distingue les axes | Gestalt similarité |
| Jog | Les 6 axes forment une liste plate, sans regroupement bras (J1-J2-J3) / poignet (J4-J5-J6) | Miller |
| Jog | Aucune limite ni plage d'angle affichée à côté des valeurs | Miller |
| Jog | Pas de logique de maintien appuyé (homme mort) visible | Fitts |
| Programme | Mode T1 et override 60 % relégués en petit texte de pied d'écran | Miller · Gestalt proximité |
| Programme | "Lancer le programme" est éloigné du bloc Programme qu'il exécute | Gestalt proximité |
| Programme | "Lancer le programme" ne rappelle ni le programme, ni le mode, ni la vitesse | WCAG 2.4.6 |
| Programme | Jog manuel et lancement automatique proposés en même temps : deux modes concurrents | Hick |
| Programme | État du programme non explicite (en cours, en pause, arrêté ?) à côté de "cycle 12/40" | Miller |
| Accessibilité | Vue 3D sans alternative textuelle (position, état de collision) | WCAG 1.1.1 |
| Accessibilité | "− / +" sans nom accessible contextualisé ("Diminuer J3") | WCAG 4.1.2 · 2.4.6 |
| Accessibilité | Petit texte de pied d'écran : contraste à risque | WCAG 1.4.3 |
| Accessibilité | STOP / Reset potentiellement distingués par la seule couleur | WCAG 1.4.1 |

**Corrections apportées (version après)**

1. **Zone sécurité dédiée** sur le bord droit : bouton `ARRÊT` de 160 × 160 px, isolé. `Réinitialiser les défauts…` déplacé dans la carte Programme, en taille secondaire. → *Fitts · Gestalt proximité*
2. **Jog simplifié** : sélection d'axe groupée Bras / Poignet, puis un seul couple `Diminuer J3` / `Augmenter J3` de 64 px, actif en maintien appuyé. → *Hick (12 → 2 choix) · Fitts · Miller*
3. **Carte Programme fermée** : le mode et la vitesse sont au-dessus du bouton `Lancer pick_place_v4 (Mode T1 · 60 %)`. → *Gestalt proximité, clôture*

---

### R2 · SkyLink — drone

| Avant | Après |
|---|---|
| ![R2 avant](<assets/audits/AVANT – R2 SkyLink (capture d'origine, import PDF).png>) | ![R2 après](<assets/audits/APRÈS – R2 SkyLink corrigé.png>) |

**Frictions relevées**

| Thème | Friction | Loi / critère |
|---|---|---|
| Commandes | 24 commandes affichées simultanément | Hick |
| Commandes | Toutes les commandes ont le même gabarit : aucune priorité visible | Fitts · Gestalt similarité |
| Commandes | Pilotage, caméra et sécurité mélangés dans la même grille | Gestalt proximité |
| Commandes | "Armer" et "Décoller" contigus et identiques aux autres boutons | Gestalt proximité · similarité · Fitts |
| Commandes | Commandes non contextuelles : "Armer" / "Décoller" restent proposés en vol, les commandes de vol au sol | Hick |
| Commandes | Paires séparées sur deux lignes (Yaw + en fin de ligne, Yaw − au début de la suivante) | Gestalt continuité |
| Commandes | Axes continus (yaw, pitch, roll, gaz) pilotés par boutons discrets : appuis répétés | Fitts |
| Commandes | Modes automatiques (Orbit, Follow, POI) mélangés aux commandes manuelles | Hick |
| Commandes | Cibles serrées dans la grille | Fitts |
| Sécurité | RH et AT (actions de sécurité) en fin de grille, les plus loin à atteindre | Fitts |
| Sécurité | RH et AT de la même taille que "Zoom −" | Fitts |
| Sécurité | Aucune zone sécurité encadrée | Gestalt clôture |
| Sécurité | Aucune commande d'arrêt d'urgence / coupure moteurs visible | Fitts |
| Libellés | RH, AT, "Gimbal dn" abrégés, incompréhensibles sans formation | WCAG 2.4.6 · 3.3.2 |
| Libellés | Mélange de langues (Armer, Décoller / Hover, Follow, Spd, Wind) | WCAG 3.1.2 (par analogie) |
| Télémétrie | 17 indicateurs au même niveau | Miller |
| Télémétrie | Indicateurs non regroupés (énergie, vol, retour, environnement) | Miller · Gestalt proximité |
| Télémétrie | Valeurs sans unité (Spd 6.2, Wind 3.1, Dist 210, Climb 0.2) | WCAG 3.3.2 |
| Télémétrie | Abréviations techniques (Spd, Hdg, RSSI, Climb) et mode "LOIT" cryptique | WCAG 2.4.6 |
| Télémétrie | Doublon GPS 14 / Sat 14 | Miller |
| Télémétrie | Lat / Lon au premier niveau alors qu'elles servent rarement en pilotage | Miller |
| Télémétrie | Batterie (critique) au même poids que la température | Miller |
| Accessibilité | "Link OK" petit, isolé en coin, état probablement porté par la couleur | WCAG 1.4.1 |
| Accessibilité | Télémétrie superposée au flux vidéo : contraste variable selon l'image | WCAG 1.4.3 · 1.4.11 |
| Accessibilité | Flux caméra sans information textuelle d'état (actif, perdu) | WCAG 1.1.1 |

**Corrections apportées (version après)**

1. **Commandes selon la phase de vol** : en vol, 4 commandes seulement ; la caméra est dans un panneau repliable. → *Hick · divulgation progressive*
2. **Zone sécurité fixe** au bord droit : `Retour au point de départ` et `Atterrir maintenant`, 64 px de haut, libellés complets. → *Fitts · Gestalt clôture*
3. **Télémétrie en 4 groupes** (Énergie & liaison, Vol, Retour, Environnement replié), unités affichées, sur fond opaque hors vidéo. → *Miller · WCAG 1.4.3*

---

### R3 · FleetWatch — flotte AGV

| Avant | Après |
|---|---|
| ![R3 avant](<assets/audits/AVANT – R3 FleetWatch (capture d'origine, import PDF).png>) | ![R3 après](<assets/audits/APRÈS – R3 FleetWatch corrigé.png>) |

**Frictions relevées**

| Thème | Friction | Loi / critère |
|---|---|---|
| État | 40 tuiles identiques affichées au même niveau | Miller |
| État | Aucun état lisible sur les tuiles : un AGV en défaut ne ressort pas | Gestalt similarité |
| État | Pas de synthèse globale (combien en mission, en alerte, à l'arrêt) | Miller |
| État | Identifiant (AGV-100 → 139) seule information : ni localisation ni mission | Miller |
| Alertes | Alertes reléguées dans un onglet séparé, loin de la vue principale | Fitts |
| Alertes | Onglet "Alertes" sans compteur : on ne sait pas qu'il y a une alerte | WCAG 4.1.3 (par analogie) |
| Alertes | Pas de tri par sévérité | Miller · Hick |
| Actions | 40 menus "⋯" : actions cachées et répétées 40 fois | Hick |
| Actions | Menus "⋯" petits | Fitts |
| Actions | Aucune commande d'arrêt d'urgence visible | Fitts |
| Navigation | Tuiles non regroupées par zone d'entrepôt | Miller · Gestalt proximité |
| Navigation | Ni filtre, ni recherche, ni pagination pour 40 éléments | Miller |
| Navigation | Pas de hiérarchie visuelle entre titre, navigation et contenu | Gestalt continuité |
| Accessibilité | État probablement porté par la couleur seule | WCAG 1.4.1 |
| Accessibilité | Menus "⋯" sans nom accessible distinct | WCAG 4.1.2 · 2.4.6 |

**Corrections apportées (version après)**

1. **Synthèse + file d'alertes en tête** : 4 compteurs (icône + mot + nombre) et alertes triées par sévérité sur la vue principale. → *Miller · WCAG 1.4.1*
2. **Une seule zone d'actions** pour l'AGV sélectionné, avec 3 actions explicites. → *Hick*
3. **Liste groupée par zone** avec filtres État / Zone et recherche ; lien "Aller aux alertes". → *Miller · WCAG 2.4.1*

---

### R4 · PathForge — éditeur de trajectoire

| Avant | Après |
|---|---|
| ![R4 avant](<assets/audits/AVANT – R4 PathForge (capture d'origine, import PDF).png>) | ![R4 après](<assets/audits/APRÈS – R4 PathForge corrigé.png>) |

**Frictions relevées**

| Thème | Friction | Loi / critère |
|---|---|---|
| Libellés | Libellés génériques "param_01" → "param_16" : impossible de savoir ce qu'on modifie | WCAG 3.3.2 · 2.4.6 |
| Libellés | Nommage incohérent ("param17" sans tiret bas) | Gestalt similarité |
| Libellés | Aucune unité (mm, °, mm/s…) | WCAG 3.3.2 |
| Libellés | Deux blocs X / Y / Z sans indiquer à quel waypoint ils appartiennent | Gestalt proximité |
| Lisibilité | Toutes les valeurs identiques (1.234567) : aucun repère pour lire ou comparer | Miller |
| Lisibilité | 17 champs dans une liste plate, sans groupe (position, orientation, process, avancé) | Miller · Gestalt clôture |
| Lisibilité | Précision à 6 décimales : surcharge de lecture | Miller |
| Lisibilité | Champs avancés et essentiels au même niveau (pas de divulgation progressive) | Hick |
| Lisibilité | Liste longue sans recherche ni navigation | Miller |
| Export | "Exporter" placé contre le titre, au début du parcours au lieu de la fin | Fitts · Gestalt continuité |
| Export | "Exporter" ne dit pas ce qui est exporté | WCAG 2.4.6 |
| Export | Export sans contrôle de validité ni confirmation | WCAG 3.3.4 (par analogie) |
| Saisie | Aucune plage autorisée affichée, pas de message d'erreur pour une valeur hors limites | WCAG 3.3.1 · 3.3.2 |

**Corrections apportées (version après)**

1. **Libellés métier avec unité** : vitesse d'avance (mm/s), angle de torche (°), intensité (A). → *WCAG 3.3.2*
2. **Groupes fermés** Position / Orientation / Process soudure / Avancé (replié), 2 décimales. → *Miller · Gestalt clôture · Hick*
3. **Export en fin de parcours** : `Exporter la trajectoire weld_seam_07` en bas à droite, bloqué tant qu'une erreur reste, message d'erreur près du champ. → *Fitts · WCAG 3.3.1*

### Synthèse : règles retenues pour nos wireframes

| Règle | Défaut observé | Appliquée dans SUPERVA |
|---|---|---|
| Arrêt d'urgence isolé | R1, R2, R3 | Zone sécurité fixe au bord droit, identique sur tous les écrans |
| ≤ 3 actions à la fois | R1, R2, R3 | Divulgation progressive, 3 choix maximum en diagnostic |
| Synthèse avant détail | R2, R3, R4 | 4 compteurs, données brutes repliées |
| Jamais la couleur seule | R1, R2, R3 | Tout état = texte + icône de forme distincte |
| Libellé = verbe + objet | R1, R2, R4 | "Diagnostiquer AGV-117", "Confirmer la replanification" |
| Confirmer les actions risquées | R1, R4 | Étape de confirmation avec conséquences ; l'arrêt d'urgence reste immédiat |

---

## 3. Cadrage

### Persona

| | |
|---|---|
| **Qui** | Nadia B., 41 ans, cheffe d'équipe supervision logistique |
| **Expérience** | 8 ans en entrepôt, 2 ans sur la flotte AGV |
| **Contexte** | Poste fixe + tablette durcie 10" en paysage dans les allées ; interruptions fréquentes |
| **Contraintes** | Gants anti-coupure, bruit ambiant élevé, reflets ; doit comprendre l'état en moins de 3 s |
| **Objectif** | Repérer ce qui bloque et rétablir le flux sans mettre personne en danger |
| **Frustration** | "Je dois chercher le robot en défaut parmi 40 cases." |

**Scénario** : à 10:42, AGV-117 détecte un obstacle dans l'allée C4 et s'arrête. L'alerte devient Majeure : la mission M-2231 prend du retard et deux AGV attendent derrière lui.

### Parcours critique

| Étape | Écran | Action de Nadia |
|---|---|---|
| 1 | E1 · Vue d'état globale | Vérifie en un coup d'œil que tout va bien |
| 2 | E2 · Détection d'alerte | Repère l'alerte → `Diagnostiquer AGV-117` |
| 3 | E3 · Diagnostic et choix | Comprend la cause, choisit 1 action parmi 3 → `Continuer` |
| 4 | E4 · Confirmer l'action | Vérifie les conséquences → `Confirmer la replanification` |
| 5 | E5 · Retour à la normale | Constate le succès → `Retour à la vue globale` |
| ⚠ | E4bis · Arrêt d'urgence | Depuis n'importe quel écran, 1 appui, puis réarmement contrôlé |

### Critères de succès (mesurés au TP3)

| ID | Critère | Seuil |
|---|---|---|
| CS-1 | Temps entre l'alerte (E2) et l'ouverture du diagnostic (E3) | ≤ 10 s (médiane) |
| CS-2 | Interactions entre E2 et la confirmation (E4) | ≤ 4, action adaptée pour 100 % des testeurs |
| CS-3 | Déclenchement de l'arrêt d'urgence | 1 interaction, ≤ 2 s, 0 déclenchement involontaire |
| CS-4 | Accessibilité | Checklist AA complète, parcours réalisable au clavier |

---

## 4. Wireframes basse fidélité

**Gabarit commun** (tablette 1280 × 800, thème sombre)

| Zone | Rôle |
|---|---|
| A · En-tête | Site, état de liaison, heure, opératrice |
| B · Synthèse | 4 compteurs : en mission · en charge · alerte · arrêt |
| C · Alertes | File d'alertes triée par sévérité |
| D · Travail | Plan de l'entrepôt, diagnostic, confirmation |
| Z · Sécurité | Bord droit, fixe : `ARRÊT D'URGENCE FLOTTE` 160 × 160 px |

Règles transverses : cibles ≥ 44 × 44 px (boutons d'action 56 px pour les gants) · tout état = texte + icône (rond = mission, demi-cercle = charge, triangle = alerte, carré = arrêt).

**Palette et contrastes mesurés** (valeurs relevées au pixel sur les exports PNG, ratio calculé selon la formule de luminance relative WCAG 2.1)

| Usage | Avant-plan | Fond | Ratio | Seuil AA | Résultat |
|---|---|---|---|---|---|
| Texte principal | `#F1F5F9` | `#0F172A` | 16,3:1 | 4,5:1 | ✅ |
| Texte secondaire (sur fond de page) | `#94A3B8` | `#0F172A` | 7,0:1 | 4,5:1 | ✅ |
| Texte secondaire (sur carte) | `#94A3B8` | `#1B2230` | 6,2:1 | 4,5:1 | ✅ |
| Bouton principal (`Diagnostiquer`, `Confirmer`) | `#FFFFFF` | `#2563EB` | 5,2:1 | 4,5:1 | ✅ |
| Bouton `ARRÊT D'URGENCE FLOTTE` | `#FFFFFF` | `#B91C1C` | 6,5:1 | 4,5:1 | ✅ |
| Icône alerte (triangle) | `#F59E0B` | `#0F172A` | 8,3:1 | 3:1 | ✅ |
| Icône arrêt (carré) | `#EF4444` | `#0F172A` | 4,7:1 | 3:1 | ✅ |
| Icône mission (rond) / bordure succès E5 | `#22C55E` | `#0F172A` / `#1B2230` | 7,8:1 / 7,0:1 | 3:1 | ✅ |
| Bordure des compteurs et cartes | `#64748B` | `#0F172A` / `#1B2230` | 3,8:1 / 3,4:1 | 3:1 | ✅ |
| Bordure de la modale E4 | `#475569` | `#0F172A` | 2,4:1 | 3:1 | ⚠ à corriger : passer à `#64748B` (3,8:1 sur la modale, 4,1:1 sur le voile) |
| Texte des boutons désactivés | `#64748B` | `#1C2535` | 3,2:1 | exempté (composant inactif) | — |

### E1 · Vue d'état globale

![E1](<assets/wireframes/E1 – Vue d'état globale.png>)

- **Miller** : 40 AGV résumés en 4 compteurs et 4 zones de plan, au lieu de 40 tuiles.
- **Hick** : écran de lecture, 2 actions secondaires seulement.
- **Fitts** : arrêt d'urgence de 160 px sur le bord droit, isolé de toute autre action.
- **Gestalt** : zones encadrées (clôture), ordre de lecture stable (continuité).

### E2 · Détection d'alerte

![E2](<assets/wireframes/E2 – Détection d'alerte.png>)

- **Fitts** : `Diagnostiquer AGV-117` pleine largeur, 56 px, dans la carte d'alerte.
- **Hick** : 2 choix seulement (diagnostiquer ou acquitter).
- **Miller** : carte de 5 informations dans un ordre fixe.
- **Gestalt** : le même triangle relie la carte d'alerte et la zone C du plan.

### E3 · Diagnostic et choix d'action

![E3](<assets/wireframes/E3 – Diagnostic et choix d'action.png>)

- **Hick** : 3 actions, dont une "Recommandé" avec sa justification, sans présélection.
- **Miller** : diagnostic en 3 blocs numérotés (Identité, Cause, Impact), données capteurs repliées.
- **Gestalt** : comprendre à gauche, décider à droite, valider en bas à droite.

### E4 · Confirmer l'action

![E4](<assets/wireframes/E4 – Confirmer l'action.png>)

- **Hick** : décision binaire, libellé exact "Confirmer la replanification", jamais "OK".
- **Miller** : 3 conséquences concrètes maximum.
- **Fitts** : boutons séparés de plus de 24 px ; le panneau ne recouvre pas la zone d'arrêt.

### E4bis · Arrêt d'urgence actif

![E4bis](<assets/wireframes/E4bis – Arrêt d'urgence actif.png>)

- **Fitts** : arrêt en 1 appui, sans confirmation, depuis n'importe quel écran.
- **Hick** : réarmement seulement après 2 conditions cochées, puis confirmation.
- **Gestalt** : le carré signifie "arrêt" partout (compteur, bandeau, bouton).

### E5 · Confirmation et retour à la normale

![E5](<assets/wireframes/E5 – Confirmation et retour à la normale.png>)

- **Gestalt** : résultat, heure, auteur et actions regroupés dans le même message.
- **Miller** : l'alerte traitée passe dans "Résolues aujourd'hui".
- **WCAG 2.2.1** : le message ne disparaît pas automatiquement.

---

## 5. Checklist WCAG 2.1 AA

Légende : ✅ pris en compte et vérifiable sur l'export · ◐ spécifié ci-dessous, à dessiner dans le prototype (TP2) · ⚠ défaut identifié, correction prévue · — non applicable

| Critère | E1 | E2 | E3 | E4 | E4bis | E5 |
|---|---|---|---|---|---|---|
| **1.4.3** Contraste du texte ≥ 4,5:1 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **1.4.11** Contraste des composants ≥ 3:1 | ✅ | ✅ | ✅ | ⚠ | ✅ | ✅ |
| **1.4.1** Pas d'information par la seule couleur | ✅ | ✅ | ✅ | — | ✅ | ✅ |
| **1.1.1** Alternative textuelle | ✅ | ✅ | ✅ | — | — | — |
| **2.3.1** Pas de clignotement | — | ✅ | — | — | ✅ | — |
| Taille des cibles ≥ 44 px (réf. 2.5.5) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **2.4.3** Ordre de tabulation logique (détail ci-dessous) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **2.4.6** Libellés explicites | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **2.4.7** Focus visible | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ |
| **3.3.2** Étiquettes ou instructions | — | — | ✅ | — | ✅ | — |
| **3.2.3 / 3.2.4** Navigation et identification cohérentes | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **4.1.3** Messages d'état | — | ✅ | — | — | ✅ | ✅ |

> WCAG 2.1 n'a pas de critère AA de taille de cible (2.5.5 est AAA). Nous adoptons 44 × 44 px comme seuil projet, et 56 px pour un usage avec gants.

**Précisions**

- **1.4.11 sur E4** : la bordure de la modale (`#475569`) n'atteint que 2,4:1 ; elle sera passée à `#64748B` dans Figma (voir tableau des contrastes, section 4).
- **2.4.7 Focus visible** : les wireframes ne montrent pas encore l'état focus. Spécification retenue : anneau de **3 px `#FDE047`**, décalé de 2 px à l'extérieur du composant. Il ressort à 13,5:1 sur `#0F172A` et 12,1:1 sur `#1B2230`, donc aussi autour des boutons bleus et du bouton rouge, qui sont posés sur ces fonds. Le focus ne disparaît jamais (pas de `outline: none`).
- **3.3.2 Étiquettes** : E3, le groupe de 3 options est étiqueté par la question « Que voulez-vous faire ? » (légende de groupe) et l'instruction « Choisissez une action pour continuer » ; E4bis, chaque case a un libellé cliquable, la liste a l'étiquette visible « Cause : », et la condition d'activation de `Réarmer la flotte` est écrite sous le bouton.

**Ordre de tabulation (2.4.3)**

L'ordre suit la lecture visuelle : en-tête → colonne gauche → colonne centrale → zone sécurité à droite.

| Écran | Ordre du focus |
|---|---|
| E1 | `Voir l'historique` → Zone A → Zone B → Zone C → Zone D → `Voir les missions` → `ARRÊT D'URGENCE FLOTTE` |
| E2 | `Diagnostiquer AGV-117` → `Acquitter` → Zone A → B → C → D → `Voir les missions` → `ARRÊT D'URGENCE FLOTTE` |
| E3 | `Vue globale` (fil d'Ariane) → `Afficher les données capteurs` → groupe d'options (une seule tabulation, flèches ↑ ↓ pour changer d'option) → `Retour` → `Continuer` → `ARRÊT D'URGENCE FLOTTE` |
| E4 | Focus initial sur `Annuler` (action sans risque) → `Confirmer la replanification` → `ARRÊT D'URGENCE FLOTTE` → retour à `Annuler`. Le focus reste dans la modale et la zone sécurité ; `Échap` = Annuler |
| E4bis | Case « Zones dégagées » → case « Cause identifiée » → liste `Cause` → `Réarmer la flotte` |
| E5 | Le message « Action réussie » est annoncé (message d'état, 4.1.3) → `Voir dans le journal` → `Retour à la vue globale` → `ARRÊT D'URGENCE FLOTTE` |

---

## 6. Difficultés et trade-offs

| Tension | Décision |
|---|---|
| Arrêt d'urgence sans confirmation vs appui accidentel | Un seul appui, mais bouton isolé (≥ 24 px de toute cible) et sans bascule marche / arrêt |
| Arrêt logiciel vs sécurité machine | L'interface complète les arrêts physiques des AGV, elle ne les remplace pas (ISO 13850) |
| Recommander une action vs biais d'automatisation | Étiquette "Recommandé" avec justification, mais aucune présélection |
| Grandes cibles (gants) vs densité d'information | Boutons de 56 px, densité compensée par le chunking et la divulgation progressive |
| Alarme sonore vs bruit ambiant | Son + texte + icône, sans clignotement |

**Difficulté rencontrée** : les contrastes des écrans audités (R1 → R4) n'ont pas pu être mesurés sur les PDF ; ils sont signalés comme risques et seront vérifiés au contrast checker. Les contrastes de nos propres wireframes, eux, ont été mesurés sur les exports (section 4).

---
