# 📋 FICHE DE RÉVISION - RÉSEAUX DE PETRI (LNC)
## Guide Pratique pour l'Examen

---

## 🎯 1. CONSTRUIRE UN RÉSEAU DE PETRI

### Éléments de base
- **Places (cercles)** : États ou conditions du système
- **Transitions (rectangles/barres)** : Événements ou actions
- **Arcs orientés** : Relient places → transitions ou transitions → places
- **Jetons (points noirs)** : Ressources ou états actifs
- **Poids sur les arcs** : Nombre de jetons consommés/produits (si absent = 1)

### Méthodologie de construction
1. **Identifier les états/ressources** → Créer les places
2. **Identifier les événements/actions** → Créer les transitions
3. **Relier avec des arcs** :
   - Place → Transition : condition préalable (précondition)
   - Transition → Place : résultat (postcondition)
4. **Placer les jetons initiaux** → Marquage initial M₀

### Exemple pratique : Producteur-Consommateur
```
Places : P1 (buffer vide), P2 (buffer plein), P3 (producteur prêt), P4 (consommateur prêt)
Transitions : T1 (produire), T2 (consommer)

P3 → T1 → P2
P1 → T1 (consomme place vide)
T1 → P3 (producteur redevient prêt)

P2 → T2 → P1
P4 → T2
T2 → P4
```

---

## 🔥 2. FRANCHISSEMENT DES TRANSITIONS

### Règle de franchissement (CRUCIAL)
Une transition T est **franchissable** (tirable) si :
- **Toutes** les places d'entrée ont **au moins** le nombre de jetons requis (poids de l'arc)

### Comment franchir une transition
1. **Vérifier** : Chaque place d'entrée a ≥ poids de l'arc
2. **Retirer** : Enlever les jetons des places d'entrée (selon poids)
3. **Ajouter** : Ajouter les jetons aux places de sortie (selon poids)

### Exemple
```
Marquage : M = (2, 0, 1)  → P1 a 2 jetons, P2 a 0, P3 a 1

Transition T1 : P1(poids 2) → T1 → P2(poids 1)
- Franchissable ? P1 a 2 jetons ≥ 2 → OUI
- Après franchissement : M' = (0, 1, 1)
```

---

## 📊 3. GRAPHE DE MARQUAGE (GRAPHE D'ACCESSIBILITÉ)

### Pourquoi le construire ?
Pour analyser **tous les états possibles** du système et détecter les problèmes.

### Méthode de construction
1. **Nœud initial** : Marquage initial M₀
2. **Pour chaque marquage** :
   - Identifier toutes les transitions franchissables
   - Calculer les nouveaux marquages après franchissement
   - Créer des arcs étiquetés avec les transitions
3. **Arrêter** quand tous les marquages sont explorés (ou détection de boucle infinie)

### Notation
```
M₀ = (1, 0, 2)  → État initial
    ↓ T1
M₁ = (0, 1, 2)  → État après franchissement de T1
    ↓ T2
M₂ = (1, 0, 1)  → État après franchissement de T2
```

### Exemple complet
```
RdP : P1 → T1 → P2 → T2 → P1
M₀ = (1, 0)

Graphe :
(1,0) --T1--> (0,1) --T2--> (1,0)
  ↑                            |
  └────────────────────────────┘
```

---

## ⚠️ 4. DÉTECTER UN BLOCAGE (DEADLOCK)

### Définition
Un marquage est **bloquant** si **aucune transition n'est franchissable**.

### Comment détecter ?
1. **Construire le graphe de marquage**
2. **Chercher les nœuds terminaux** (sans arc sortant)
3. **Vérifier** : Si un nœud terminal n'est pas un état final souhaité → BLOCAGE

### Exemple de blocage
```
Marquage M = (0, 0, 1)
Transitions :
- T1 nécessite 1 jeton de P1 → Non franchissable (P1 = 0)
- T2 nécessite 1 jeton de P2 → Non franchissable (P2 = 0)

→ BLOCAGE détecté !
```

### Indicateurs de blocage dans le graphe
- **Nœud sans successeur** qui n'est pas l'état final voulu
- **Interblocage** : Plusieurs transitions attendent mutuellement des ressources

---

## 🛠️ 5. RÉSOUDRE UN BLOCAGE

### Techniques principales

#### A. Ajouter des jetons au marquage initial
```
Avant : M₀ = (1, 0, 0) → Blocage possible
Après : M₀ = (1, 1, 0) → Plus de ressources disponibles
```

#### B. Ajouter une place de contrôle (MUTEX)
```
Problème : Deux processus accèdent à une ressource critique simultanément

Solution : Ajouter une place "Mutex" avec 1 jeton
- Chaque transition consomme le jeton avant d'accéder
- Le remet après utilisation
```

#### C. Modifier la structure du réseau
- **Ajouter des arcs** pour créer des chemins alternatifs
- **Ajouter des transitions** pour débloquer des situations
- **Fusionner des places** pour partager des ressources

#### D. Utiliser des arcs inhibiteurs (si autorisés)
```
Arc inhibiteur : Place --o Transition
Signification : La transition est franchissable SI la place est VIDE
```

### Exemple pratique : Philosophes dîneurs
```
Problème : Blocage si tous prennent leur fourchette gauche

Solution : Ajouter une place "Salle" avec N-1 jetons
- Un philosophe doit obtenir un jeton "Salle" avant de manger
- Maximum N-1 philosophes dans la salle → Au moins 1 peut manger
```

---

## 🔄 6. MODIFIER UN COMPORTEMENT

### Cas d'usage typiques

#### A. Limiter la capacité d'une place
```
Ajouter une place complémentaire :
- Place P (capacité max = 3)
- Place P' avec 3 jetons initialement
- Chaque ajout à P retire 1 jeton de P'
- Chaque retrait de P ajoute 1 jeton à P'
```

#### B. Synchroniser des processus
```
Ajouter une transition commune :
- Les deux processus doivent franchir ensemble
- Utiliser des arcs depuis les deux places vers la transition
```

#### C. Créer une exclusion mutuelle
```
Ajouter une place "Verrou" :
- 1 jeton initial
- Consommé par la transition d'entrée en section critique
- Produit par la transition de sortie
```

#### D. Ajouter une priorité
```
Utiliser des arcs inhibiteurs :
- T1 prioritaire sur T2
- Ajouter arc inhibiteur de P1 vers T2
- Si P1 a des jetons, T2 ne peut pas se déclencher
```

---

## 📐 7. PROPRIÉTÉS À VÉRIFIER

### A. Vivacité (Liveness)
**Question** : Toutes les transitions peuvent-elles être franchies infiniment ?

**Comment vérifier** :
1. Construire le graphe de marquage
2. Vérifier que chaque transition apparaît dans au moins un cycle
3. Si une transition n'apparaît jamais → Transition morte

**Niveaux de vivacité** :
- **L0 (morte)** : Jamais franchissable
- **L1** : Franchissable au moins une fois
- **L2** : Franchissable k fois (k ≥ 1)
- **L3** : Franchissable infiniment souvent
- **L4** : Franchissable à partir de tout marquage

### B. Bornitude (Boundedness)
**Question** : Le nombre de jetons dans chaque place est-il limité ?

**Comment vérifier** :
1. Construire le graphe de marquage
2. Pour chaque place, noter le nombre max de jetons observés
3. Si le graphe est infini → Non borné
4. Si tous les marquages sont finis → Borné

**Types** :
- **k-borné** : Chaque place a ≤ k jetons
- **Sauf** : Place a exactement 0 ou 1 jeton
- **Borné** : k existe pour toutes les places

### C. Réversibilité
**Question** : Peut-on revenir au marquage initial depuis tout état ?

**Comment vérifier** :
1. Dans le graphe de marquage
2. Vérifier qu'il existe un chemin de chaque nœud vers M₀

### D. Absence de blocage
**Question** : Existe-t-il un marquage sans transition franchissable ?

**Comment vérifier** :
1. Chercher les nœuds terminaux dans le graphe
2. Si nœud terminal ≠ état final voulu → Blocage

---

## 🧮 8. ÉQUATION D'ÉTAT ET MATRICE D'INCIDENCE

### Matrice d'incidence W
**Construction** :
- **Lignes** : Places (P₁, P₂, ..., Pₙ)
- **Colonnes** : Transitions (T₁, T₂, ..., Tₘ)
- **Valeur W[i,j]** : Jetons produits - jetons consommés par Tⱼ dans Pᵢ

**Formule** :
```
W[i,j] = W⁺[i,j] - W⁻[i,j]
où :
- W⁺[i,j] = jetons produits (arcs sortants de Tⱼ vers Pᵢ)
- W⁻[i,j] = jetons consommés (arcs entrants de Pᵢ vers Tⱼ)
```

### Équation d'état
```
M' = M + W · σ

où :
- M = marquage actuel (vecteur)
- M' = nouveau marquage
- W = matrice d'incidence
- σ = vecteur de franchissement (nombre de fois chaque transition est franchie)
```

### Exemple
```
RdP : P1 --2--> T1 --1--> P2
      P2 --1--> T2 --3--> P1

Matrice W :
        T1   T2
P1  [  -2    3  ]
P2  [   1   -1  ]

M₀ = (4, 0)
Franchir T1 une fois : σ = (1, 0)

M₁ = (4, 0) + [(-2, 3), (1, -1)] · (1, 0)
   = (4, 0) + (-2, 1)
   = (2, 1)
```

### Utilité
- **Vérifier l'accessibilité** : M' accessible depuis M ?
- **Calculer rapidement** les marquages sans dessiner
- **Analyser les invariants**

---

## 🔍 9. INVARIANTS

### A. Invariants de place (P-invariants)
**Définition** : Combinaison linéaire de places dont la somme pondérée reste constante.

**Comment trouver** :
1. Résoudre : **Y^T · W = 0** (Y est un vecteur ligne)
2. Y^T est un invariant de place

**Interprétation** :
```
Si Y = (y₁, y₂, ..., yₙ), alors :
y₁·M(P₁) + y₂·M(P₂) + ... + yₙ·M(Pₙ) = constante

→ Conservation de ressources
```

**Exemple** :
```
Y = (1, 1) signifie : M(P₁) + M(P₂) = constante
→ Le nombre total de jetons dans P₁ et P₂ ne change jamais
```

### B. Invariants de transition (T-invariants)
**Définition** : Séquence de franchissements qui ramène au marquage initial.

**Comment trouver** :
1. Résoudre : **W · X = 0** (X est un vecteur colonne)
2. X est un invariant de transition

**Interprétation** :
```
Si X = (x₁, x₂, ..., xₘ), alors :
Franchir T₁ x₁ fois, T₂ x₂ fois, ..., Tₘ xₘ fois
→ Retour au marquage initial
```

**Utilité** :
- Prouver la **vivacité** : Si tous les T-invariants couvrent toutes les transitions
- Identifier les **cycles** du système

---

## 🎨 10. EXTENSIONS DES RÉSEAUX DE PETRI

### A. Réseaux de Petri colorés
**Ajout** : Jetons ont des **couleurs** (types, identités)

**Utilité** :
- Modéliser des ressources différentes
- Réduire la taille du réseau (factorisation)

**Exemple** :
```
Au lieu de : P1_rouge, P1_bleu, P1_vert
Utiliser : P1 avec jetons colorés (rouge, bleu, vert)
```

### B. Réseaux de Petri temporisés
**Ajout** : **Durées** associées aux transitions ou places

**Types** :
- **Transitions temporisées** : Délai avant franchissement
- **Places temporisées** : Jetons indisponibles pendant un temps

**Utilité** :
- Modéliser des systèmes temps réel
- Analyser les performances

### C. Réseaux de Petri stochastiques
**Ajout** : **Probabilités** de franchissement

**Utilité** :
- Modéliser des systèmes avec incertitude
- Calculer des métriques de performance

### D. Arcs spéciaux

#### Arc inhibiteur (--o)
```
Place --o Transition
→ Transition franchissable SI place VIDE
```

#### Arc de lecture/test (double arc)
```
Place ←→ Transition
→ Transition lit le jeton SANS le consommer
```

#### Arc de réinitialisation
```
Place -->> Transition
→ Transition vide complètement la place
```

---

## 📝 11. MÉTHODOLOGIE POUR L'EXAMEN

### Exercice type 1 : "Modéliser un système"
1. **Lire attentivement** la description
2. **Identifier** :
   - Les ressources/états → Places
   - Les événements/actions → Transitions
   - Les contraintes (capacité, exclusion, etc.)
3. **Dessiner** le RdP avec marquage initial
4. **Vérifier** : Le comportement correspond-il à la description ?

### Exercice type 2 : "Analyser un RdP donné"
1. **Construire le graphe de marquage** (complet ou partiel)
2. **Vérifier les propriétés** :
   - Blocage ? → Chercher nœuds terminaux
   - Vivacité ? → Toutes transitions dans des cycles ?
   - Bornitude ? → Nombre max de jetons par place ?
3. **Calculer** la matrice d'incidence si demandé
4. **Trouver** les invariants si demandé

### Exercice type 3 : "Corriger un blocage"
1. **Identifier le blocage** dans le graphe de marquage
2. **Analyser la cause** :
   - Manque de ressources ?
   - Interblocage (attente circulaire) ?
   - Mauvaise synchronisation ?
3. **Proposer une solution** :
   - Ajouter des jetons ?
   - Ajouter une place de contrôle ?
   - Modifier la structure ?
4. **Redessiner** le RdP modifié
5. **Vérifier** : Construire le nouveau graphe de marquage

### Exercice type 4 : "Modifier le comportement"
1. **Comprendre** le comportement actuel
2. **Identifier** ce qui doit changer
3. **Appliquer** la technique appropriée :
   - Limiter capacité → Place complémentaire
   - Exclusion mutuelle → Place verrou
   - Priorité → Arc inhibiteur
   - Synchronisation → Transition commune
4. **Dessiner** le nouveau RdP
5. **Expliquer** la modification

---

## 🚀 12. ASTUCES ET PIÈGES À ÉVITER

### ✅ À FAIRE
- **Toujours vérifier** qu'une transition est franchissable avant de la franchir
- **Compter soigneusement** les jetons (erreur fréquente !)
- **Explorer tous les chemins** dans le graphe de marquage
- **Nommer clairement** les places et transitions
- **Vérifier la cohérence** : Le modèle reflète-t-il la réalité ?

### ❌ À ÉVITER
- **Oublier les poids** sur les arcs (si ≠ 1)
- **Confondre** arc inhibiteur et arc normal
- **Négliger** les marquages intermédiaires
- **Arrêter trop tôt** l'exploration du graphe
- **Modifier sans justification** : Toujours expliquer pourquoi

### 🎯 Checklist avant de rendre
- [ ] Tous les éléments sont clairement dessinés
- [ ] Le marquage initial est indiqué
- [ ] Les poids sur les arcs sont notés (si ≠ 1)
- [ ] Le graphe de marquage est complet
- [ ] Les propriétés demandées sont vérifiées
- [ ] Les modifications sont expliquées
- [ ] Les calculs sont vérifiés (matrice, équation d'état)

---

## 📚 13. EXEMPLES CLASSIQUES À CONNAÎTRE

### A. Producteur-Consommateur avec buffer borné
```
Places : Vide(n), Plein(0), Mutex_P(1), Mutex_C(1)
Transitions : Produire, Consommer

Contraintes :
- Buffer de capacité n
- Exclusion mutuelle pour producteur et consommateur
```

### B. Lecteurs-Rédacteurs
```
Contraintes :
- Plusieurs lecteurs simultanés OK
- 1 seul rédacteur à la fois
- Pas de lecteur si rédacteur actif

Solution : Place "Accès" avec n jetons
- Lecteur consomme 1 jeton
- Rédacteur consomme n jetons
```

### C. Philosophes dîneurs
```
5 philosophes, 5 fourchettes
Problème : Interblocage si tous prennent fourchette gauche

Solutions :
1. Place "Salle" avec 4 jetons
2. Numérotation des fourchettes (impair/pair)
3. Philosophe prend les 2 fourchettes atomiquement
```

### D. Allocation de ressources
```
n processus, m ressources
Contraintes :
- Chaque processus demande k ressources
- Éviter le blocage

Solution : Limiter le nombre de processus actifs
```

---

## 🔢 14. FORMULES CLÉS

### Franchissement
```
M'(p) = M(p) - W⁻(p,t) + W⁺(p,t)
```

### Équation d'état
```
M_k = M_0 + W · σ
où σ = vecteur de franchissement cumulé
```

### Accessibilité
```
M' ∈ R(M) ⟺ ∃σ : M' = M + W · σ et σ ≥ 0
```

### Invariant de place
```
Y^T · W = 0  ⟹  Y^T · M = constante
```

### Invariant de transition
```
W · X = 0  ⟹  M_k = M_0 après séquence X
```

---

## 🎓 15. VOCABULAIRE ESSENTIEL

| Terme | Définition courte |
|-------|-------------------|
| **Marquage** | Distribution des jetons dans les places |
| **Franchissement** | Tir d'une transition |
| **Sensibilisation** | Transition franchissable |
| **Conflit** | Plusieurs transitions franchissables partageant une place |
| **Concurrence** | Transitions franchissables indépendantes |
| **Blocage** | Aucune transition franchissable |
| **Vivacité** | Capacité à franchir les transitions |
| **Bornitude** | Limitation du nombre de jetons |
| **Accessibilité** | Marquage atteignable depuis M₀ |
| **Réversibilité** | Retour possible à M₀ |

---

## ✨ CONSEILS FINAUX

1. **Pratiquez** : Refaites tous les exercices du TD sans regarder les corrections
2. **Visualisez** : Dessinez toujours le graphe de marquage, même partiellement
3. **Vérifiez** : Comptez et recomptez les jetons
4. **Expliquez** : Justifiez chaque modification apportée
5. **Gérez votre temps** : Commencez par les questions que vous maîtrisez

**Bonne chance pour votre examen ! 🍀**
