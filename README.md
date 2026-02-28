# TD2 — Circuits logiques (DUT-DI) — AU 2024–2025

**Filière :** DUT–DI — Semestre 1  
**Année universitaire :** 2024–2025  
**Module :** Circuits logiques / Informatique industrielle  
**TD :** N°2  
**Énoncé (PDF) :** `TD2.pdf`

---

## 🎯 Objectif
Ce TD vise à maîtriser l’analyse et la synthèse de fonctions logiques :
- tables de vérité,
- formes canoniques (SdP / PdS),
- mintermes / maxtermes,
- simplification algébrique et Karnaugh,
- implantation avec portes universelles (NON-ET, NON-OU),
- implantation avec multiplexeurs.

---

## 📌 Contenu du TD

### ✅ Exercice 1 — Table de vérité & fonction logique
- Compléter la table de vérité du circuit donné **S(C,B,A)** (avec **C = MSB**).
- Étudier une fonction **F(C,B,A)** :
  - trouver l’expression canonique **Somme de Produits (SdP)**,
  - donner une réalisation **uniquement en portes NON-ET (NAND)**.

---

### ✅ Exercice 2 — Mintermes/Maxtermes, conversions SdP ↔ PdS
- Déterminer les **mintermes** et **maxtermes actifs** à partir d’une table de vérité.
- Transformer des expressions :
  - **SdP → PdS** (et donner les numéros de mintermes/maxtermes),
  - **PdS → SdP** (et donner les numéros de mintermes/maxtermes).
- Fonctions données sous forme :
  - Σm(...) (somme de mintermes),
  - produits/sommes avec variables complétées.

---

### ✅ Exercice 3 — Karnaugh, expressions minimales, schémas logiques
- Démontrer que si tous les mintermes d’une table de Karnaugh valent 1, alors l’expression simplifiée vaut 1 (cas 4 variables).
- Pour des fonctions à 3–5 variables :
  - dresser la table de Karnaugh,
  - trouver l’expression **SdP minimale**,
  - trouver l’expression **PdS minimale**,
  - dessiner les schémas correspondants.
- Implantation d’une fonction en utilisant :
  - **uniquement des NAND (3 entrées)**,
  - **uniquement des NOR (3 entrées)**.

---

### ✅ Exercice 4 — Implantation avec multiplexeurs
- Implémenter une fonction **F(C,B,A)** avec un **MUX 2→1** (variable de sélection imposée).
- Implémenter une fonction **F(D,C,B,A)** avec un **MUX 4→1** :
  - tester plusieurs choix de bits de sélection (D,C) / (D,B) / (D,A) / (C,B) / (C,A) / (B,A),
  - choisir la solution **la plus simple** (méthode graphique).

---

## 📁 Structure recommandée du dépôt
