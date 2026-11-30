# SUPERVA — Supervision d'une flotte AGV

> Module **Conception d'interface** — YNOV Bordeaux · Bachelor 3 Robotique / Systèmes embarqués · Variante **ROBO**
> Formateur : Florian Guillemard · 2026-2027

SUPERVA est l'interface de supervision d'une flotte de **40 robots mobiles autonomes (AGV)** dans l'entrepôt B. Elle couvre le socle commun du cas transversal : **état système, alertes, actions opérateur, mission, arrêt d'urgence**.

Principe du projet : **concevoir avant de décorer**. Le parcours est validé en basse fidélité (structure, hiérarchie, sécurité des actions) avant tout travail visuel.

---

## Équipe

| _NGO Tao_ |
| _GIREAU Noah_ |

## Liens

| Ressource | Lien |
|---|---|
| Fichier Figma (cadrage, audit, wireframes annotés, prototype) | [TP Interfaces](https://www.figma.com/design/XAOqNC6unAqvC555IN0IfD/TP-Interfaces) |
| Rendu du TP1 | [RENDU-TP1.md](RENDU-TP1.md) |

**Dans Figma**

| Page | Contenu |
|---|---|
| `01 - Cadrage` | Persona, parcours critique, critères de succès · audit R1 → R4 en avant / après |
| `02 - Wireframes` | 6 écrans basse fidélité (1280 × 800) annotés lois + WCAG 2.1 AA · prototype cliquable (flux « Parcours alerte AGV-117 ») |

---

## Parcours critique

```mermaid
flowchart LR
  E1["E1 · Vue d'état"] -->|alerte levée| E2["E2 · Alerte"]
  E2 -->|Diagnostiquer| E3["E3 · Diagnostic"]
  E3 -->|Continuer| E4["E4 · Confirmer"]
  E4 -->|Annuler| E3
  E4 -->|Confirmer| E5["E5 · Retour à la normale"]
  E5 -->|Retour| E1
  E1 & E2 & E3 & E4 -.->|ARRÊT D'URGENCE| E4b["E4bis · Arrêt actif"]
  E4b -->|Réarmer| E5
```

![E2 — Détection d'alerte](<assets/wireframes/E2 – Détection d'alerte.png>)

---

## Contenu du dépôt

```text
.
├── README.md          ← ce fichier
├── RENDU-TP1.md       ← audit, cadrage, wireframes, checklist WCAG
└── assets/
    ├── audits/        ← captures AVANT / APRÈS des écrans R1 → R4
    └── wireframes/    ← exports des écrans E1 → E5 + E4bis
```

## Avancement

| Séance | Contenu | État |
|---|---|---|
| TP1 | Audit R1 → R4, cadrage, wireframes annotés, checklist WCAG 2.1 AA | ✅ |
| TP2 | Prototype interactif complet, design system minimal | ⏳ 25 janvier |
| TP3 | Test utilisateur (3 à 5 testeurs) et itération | ⏳ |
