# Prospect — Landing Page Réveil

> Document de prospection pour la landing page. Utilisable pour Figma + implémentation future.

---

## 1. Résumé du concept

| Élément | Description |
|--------|-------------|
| **Trigger** | Switch vers la démo |
| **Séquence** | Logo Reply (Naruto run) → court vers écran → se plonge dedans → effet prisme Pink Floyd |
| **Message** | Évolution positive, ouverture du possible, nostalgie |
| **Phrase** | "Cloud agnostic • LLM agnostic • ..." s'affiche progressivement |

---

## 2. Outils & faisabilité

### 2.1 Figma — Prototype & mockup

| Capacité | Oui/Non | Détails |
|----------|---------|---------|
| Créer des frames | ✅ | Frames pour chaque étape de l'animation |
| Smart Animate | ✅ | Position, scale, opacity, rotation entre frames |
| Prototype cliquable | ✅ | Déclencheur au switch démo |
| Limite | ⚠️ | Pas d'animations continues type "courir" — il faut du frame-by-frame ou des sprites |
| **Usage recommandé** | | Frames clés (run start, run mid, plunge, prism) + transitions Smart Animate |

**Workflow Figma suggéré :**
1. Créer 4–5 frames : `run-1`, `run-2`, `plunge`, `prism-appear`, `prism-full`
2. Dessiner le logo Reply en mode Naruto run (bras en arrière, corps penché)
3. Dessiner l'écran cible (rectangle/monitor)
4. Frame plunge : Reply qui "entre" dans l'écran (scale down + position)
5. Frame prism : fond sombre + triangles/rays rainbow (gradients)
6. Connecter avec Smart Animate (400–600ms, ease-out)
7. Export vidéo du prototype si besoin pour pitch

**Alternatif : Figma Make (AI)** — Décrire la transition en langage naturel, l'IA génère le motion.

### 2.2 Implémentation technique (pour code plus tard)

| Techno | Prisme | Naruto run | Phrase progressive |
|--------|--------|------------|---------------------|
| **CSS** | ✅ Gradients, `conic-gradient`, `blur` | ✅ `@keyframes` ou sprite | ✅ `animation` + `steps()` ou `opacity` |
| **SVG** | ✅ Beams + `linearGradient` (ref. Stack Overflow) | ✅ Paths animés, ou sprite | ✅ `<text>` + CSS |
| **Canvas** | ✅ Full contrôle | ✅ Sprite sheet | ✅ `fillText` progressif |
| **Lottie** | ✅ Si export Figma → Bodymovin | ✅ | ✅ |
| **GSAP** | ✅ Timeline, scrubbing | ✅ | ✅ `SplitText` ou custom |

**Refs techniques :**
- Prisme rainbow : [Stack Overflow — rainbow lens SVG/CSS](https://stackoverflow.com/questions/79847895/rainbow-lens-style-effect-using-svg-css) — 72 beams, gradients, blur 5px
- Naruto run : [naruto.netlify.app](https://naruto.netlify.app/) (sprite CSS), [animated-svg-stickman](https://github.com/mans-andersson/animated-svg-stickman)

---

## 3. Structure des frames (pour Figma)

```
┌─────────────────────────────────────────────────────────────┐
│ FRAME 1: run-start                                           │
│ [Logo Reply L] ────────────────► [    Écran/Monitor    ]     │
│                                              (à droite)      │
└─────────────────────────────────────────────────────────────┘
         │
         │ Smart Animate (400ms)
         ▼
┌─────────────────────────────────────────────────────────────┐
│ FRAME 2: run-mid                                             │
│        [Logo Reply L] ─────► [    Écran/Monitor    ]         │
└─────────────────────────────────────────────────────────────┘
         │
         │ Smart Animate (400ms)
         ▼
┌─────────────────────────────────────────────────────────────┐
│ FRAME 3: plunge                                              │
│                    [Logo Reply] → [████████████████]          │
│                    (scale down, entre dans l'écran)           │
└─────────────────────────────────────────────────────────────┘
         │
         │ Smart Animate (600ms)
         ▼
┌─────────────────────────────────────────────────────────────┐
│ FRAME 4: prism                                               │
│  Fond noir + triangle prism + rays rainbow (Pink Floyd)      │
│  "Cloud agnostic" visible                                    │
└─────────────────────────────────────────────────────────────┘
         │
         │ (delay 2s) + fade in
         ▼
┌─────────────────────────────────────────────────────────────┐
│ FRAME 5: prism-full                                          │
│  Prisme + "Cloud agnostic • LLM agnostic • ..."              │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Spécifications visuelles

### Logo Reply (Naruto run)
- Silhouette simplifiée : corps penché ~30°, bras tendus en arrière
- Peut être : SVG custom ou sprite si asset existant
- Couleur : à définir (brand Reply)

### Écran / Monitor
- Rectangle 16:9 ou 4:3
- Bordure fine, fond sombre au début
- Au moment du plunge : effet "absorption" (ripple ou glow)

### Effet prisme
- Référence : Dark Side of the Moon (Storm Thorgerson)
- Triangle/prism centré ou décalé
- Rays rainbow : rouge → orange → jaune → vert → bleu → violet
- Blur léger (3–5px)
- Fond : noir ou très sombre (#0a0a0f)

### Phrase "Cloud agnostic • LLM agnostic..."
- Options d'affichage :
  - **A** : Typing effect (lettre par lettre)
  - **B** : Mots qui apparaissent un par un (fade-in)
  - **C** : Glissement horizontal (marquee doux)
  - **D** : Répartition en cercles/coniques autour du prisme
- Recommandation : **B** pour lisibilité + effet progressif

---

## 5. Livrables de prospect

| Livrable | Statut |
|----------|--------|
| Ce document prospect | ✅ |
| Mockup HTML/CSS | ✅ → `mockups/landing-reveil/index.html` |
| README mockup | ✅ → `mockups/landing-reveil/README.md` |
| Frames Figma | À faire (template fourni en §3) |
| Vidéo prototype (export Figma) | Optionnel |

### Guide Figma (à créer manuellement)

1. **Créer un nouveau fichier** → ex. `Reply Landing Réveil`
2. **Frame 1 (run-start)** : Dessiner ou importer le logo Reply en pose Naruto run à gauche. Rectangle pour l'écran à droite. Fond sombre.
3. **Frame 2 (run-mid)** : Déplacer le logo au centre-gauche (même layer name).
4. **Frame 3 (plunge)** : Logo plus petit, positionné sur le bord de l'écran. L'écran peut avoir un léger glow.
5. **Frame 4 (prism)** : Nouveau frame full-screen. Fond noir. Triangle prism + rays rainbow (réutiliser les couleurs du mockup HTML). Texte "Cloud agnostic" visible.
6. **Frame 5 (prism-full)** : Même que 4 + "LLM agnostic • Open ecosystem".
7. **Prototype** : Connecter les frames avec "On click" → Smart Animate, 400–600ms, ease-out.
8. **Option** : Utiliser **Figma Make** (AI) pour décrire la transition en langage naturel.

---

*Document créé pour support à l'implémentation. Dernière MAJ : Fev 2025.*
