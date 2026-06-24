# Rapport d'Analyse de Stationnarité des Séries Temporelles ($X_1$, $X_2$, $X_3$)

Ce rapport présente une analyse approfondie des tests de stationnarité effectués sur trois séries temporelles ($X_1$, $X_2$ et $X_3$) à l'aide de la stratégie séquentielle d'**Augmented Dickey-Fuller (ADF)**. L'analyse s'appuie sur vos notes manuscrites et sur les résultats d'estimations EViews présents dans le dossier.

---

## I. Rappel Théorique : La Stratégie Séquentielle de Dickey-Fuller

Pour tester la stationnarité d'une série $Y_t$, on estime séquentiellement jusqu'à trois modèles de Dickey-Fuller :

### 1. Les Trois Modèles de Référence
*   **Modèle 3 (Avec Constante et Tendance Temporelle) :**
    $$\Delta Y_t = \alpha + \beta t + \gamma Y_{t-1} + \sum_{i=1}^{p} \delta_i \Delta Y_{t-i} + \epsilon_t$$
*   **Modèle 2 (Avec Constante, sans Tendance) :**
    $$\Delta Y_t = \alpha + \gamma Y_{t-1} + \sum_{i=1}^{p} \delta_i \Delta Y_{t-i} + \epsilon_t$$
*   **Modèle 1 (Sans Constante, sans Tendance) :**
    $$\Delta Y_t = \gamma Y_{t-1} + \sum_{i=1}^{p} \delta_i \Delta Y_{t-i} + \epsilon_t$$

### 2. Procédure de Test Séquentielle (Algorithme de décision)

```mermaid
graph TD
    M3[Démarrer avec le Modèle 3] --> T3{Tester H0: gamma = 0 <br> avec la t-statistique}
    T3 -- "Rejet (Stationnaire)" --> Stat3[Série Stationnaire avec tendance]
    T3 -- "Non Rejet (Unit Root)" --> F3{Tester la tendance <br> jointement H0: gamma=beta=0 <br> avec F3}
    F3 -- "Rejet (Tendance significative)" --> TS[Série non-stationnaire de type TS]
    F3 -- "Non Rejet" --> M2[Passer au Modèle 2]
    
    M2 --> T2{Tester H0: gamma = 0 <br> avec la t-statistique}
    T2 -- "Rejet (Stationnaire)" --> Stat2[Série Stationnaire avec constante]
    T2 -- "Non Rejet (Unit Root)" --> F2{Tester la constante <br> jointement H0: gamma=alpha=0 <br> avec F2}
    F2 -- "Rejet (Constante significative)" --> DS_drift[Série non-stationnaire de type DS avec dérive]
    F2 -- "Non Rejet" --> M1[Passer au Modèle 1]
    
    M1 --> T1{Tester H0: gamma = 0 <br> avec la t-statistique}
    T1 -- "Rejet (Stationnaire)" --> Stat1[Série Stationnaire sans constante ni tendance]
    T1 -- "Non Rejet (Unit Root)" --> DS[Série non-stationnaire de type DS pur]
```

### 3. Les Statistiques de Test Jointes ($F_3$ et $F_2$)
Pour tester la significativité des termes déterministes (tendance dans le Modèle 3, constante dans le Modèle 2) sous l'hypothèse de racine unitaire, on utilise des statistiques de type Fisher :
*   **Test de la tendance ($F_3$) :**
    $$F_3 = \frac{(SCR_{3c} - SCR_3) / 2}{SCR_3 / (T - 3)}$$
    *Où $SCR_3$ est la somme des carrés des résidus du Modèle 3, $SCR_{3c}$ est celle du Modèle 2 (Modèle 3 contraint sous la restriction $\beta=\gamma=0$), et $T$ est le nombre d'observations.*
    *   Si $F_3 > \phi_3^{critique}$ (valeur tabulée, environ **6.30** à 5%), la tendance est significative $\rightarrow$ Type TS.
    *   Si $F_3 < \phi_3^{critique}$, la tendance n'est pas significative $\rightarrow$ On passe au Modèle 2.

*   **Test de la constante ($F_2$) :**
    $$F_2 = \frac{(SCR_{2c} - SCR_2) / 2}{SCR_2 / (T - 2)}$$
    *Où $SCR_2$ est la somme des carrés des résidus du Modèle 2, $SCR_{2c}$ est celle du Modèle 1 (Modèle 2 contraint sous la restriction $\alpha=\gamma=0$).*
    *   Si $F_2 > \phi_1^{critique}$ (valeur tabulée, environ **4.61** à 5%), la constante est significative $\rightarrow$ Type DS avec dérive.
    *   Si $F_2 < \phi_1^{critique}$, la constante n'est pas significative $\rightarrow$ On passe au Modèle 1.

---

## II. Analyse Détaillée par Variable

### 1. Analyse de la Variable $X_1$

#### A. Inspection Visuelle
Le graphique de $X_1$ ([WhatsApp Image 2026-06-24 at 19.55.07.jpeg](file:///c:/Users/HP/Desktop/sousou/WhatsApp%20Image%202026-06-24%20at%2019.55.07.jpeg)) montre une tendance haussière claire, ce qui suggère une non-stationnalité.

#### B. Étape 1 : Modèle 3 (Constante + Tendance)
*   **Résultats EViews** ([WhatsApp Image 2026-06-24 at 19.55.08.jpeg](file:///c:/Users/HP/Desktop/sousou/WhatsApp%20Image%202026-06-24%20at%2019.55.08.jpeg)) :
    *   $t_{stat} (ADF) = -2.501550$ (p-value = $0.3273$).
    *   Valeur critique à 5% = $-3.424926$.
    *   $SCR_3 = 1128.913$.
*   **Décision :** Puisque $-2.50 > -3.42$ (la statistique est supérieure à la valeur critique négative), **on ne rejette pas $H_0$** (présence d'une racine unitaire).
*   **Test de la tendance ($F_3$) :**
    *   Sous l'hypothèse de contrainte (Modèle 2), $SCR_{3c} = 1150.785$.
    *   $F_3 = \frac{(1150.785 - 1128.913) / 2}{1128.913 / 297} = \frac{10.936}{3.801} = 2.874$ (conforme à vos notes).
    *   Puisque $2.874 < 6.30$, la tendance n'est pas significative. **On passe au Modèle 2.**

#### C. Étape 2 : Modèle 2 (Constante)
*   **Résultats EViews** ([WhatsApp Image 2026-06-24 at 19.55.09.jpeg](file:///c:/Users/HP/Desktop/sousou/WhatsApp%20Image%202026-06-24%20at%2019.55.09.jpeg)) :
    *   $t_{stat} (ADF) = 0.622257$ (p-value = $0.9902$).
    *   Valeur critique à 5% = $-2.870996$.
    *   $SCR_2 = 1155.968$.
*   **Décision :** Puisque $0.62 > -2.87$, **on ne rejette pas $H_0$** (présence d'une racine unitaire).
*   **Test de la constante ($F_2$) :**
    *   > [!NOTE]
        > **Alerte Incohérence dans les notes manuscrites :**
        > Dans vos notes ([WhatsApp Image 2026-06-24 at 19.53.54.jpeg](file:///c:/Users/HP/Desktop/sousou/WhatsApp%20Image%202026-06-24%20at%2019.53.54.jpeg)), le calcul écrit est :
        > $$F_2 = \frac{(1127.578 - 1155.968)/2}{1155.968/298} = -3.65$$
        > Or, une statistique de Fisher ne peut pas être négative (les contraintes augmentent toujours la somme des carrés des résidus, donc $SCR_{contraint} \ge SCR_{non-contraint}$).
        > 
        > **Calcul Théorique Correct :**
        > Le modèle contraint sans constante (Modèle 1) a un $SCR_{1} = 1160.316$ ([WhatsApp Image 2026-06-24 at 19.55.10 (1).jpeg](file:///c:/Users/HP/Desktop/sousou/WhatsApp%20Image%202026-06-24%20at%2019.55.10%20(1).jpeg)).
        > $$F_2 = \frac{(1160.316 - 1155.968)/2}{1155.968/297} = \frac{2.174}{3.892} = 0.558$$
        
    *   Dans les deux cas (le calcul écrit de $-3.65$ ou le calcul correct de $0.558$), la statistique est **inférieure à la valeur critique de $4.61$**. La constante n'est pas significative. **On passe au Modèle 1.**

#### D. Étape 3 : Modèle 1 (Sans Constante, sans Tendance)
*   **Résultats EViews** ([WhatsApp Image 2026-06-24 at 19.55.10 (1).jpeg](file:///c:/Users/HP/Desktop/sousou/WhatsApp%20Image%202026-06-24%20at%2019.55.10%20(1).jpeg)) :
    *   $t_{stat} (ADF) = 4.168223$ (p-value = $1.0000$).
    *   Valeur critique à 5% = $-1.941888$.
*   **Décision :** $4.168 > -1.94$. **On ne rejette pas $H_0$**. Il y a présence d'une racine unitaire. La série originale $X_1$ est non stationnaire de type **DS pur** (sans dérive).

#### E. Analyse de la Différence Première $D(X_1)$
Puisque $X_1$ a une racine unitaire, on teste sa différence première $D(X_1) = X_t - X_{t-1}$ :
*   **Graphique de $DX_1$** ([WhatsApp Image 2026-06-24 at 19.55.12.jpeg](file:///c:/Users/HP/Desktop/sousou/WhatsApp%20Image%202026-06-24%20at%2019.55.12.jpeg)) : Le graphique montre des oscillations autour de la moyenne 0, typique d'une série stationnaire.
*   **Test ADF sur $D(X_1)$** ([WhatsApp Image 2026-06-24 at 19.55.11.jpeg](file:///c:/Users/HP/Desktop/sousou/WhatsApp%20Image%202026-06-24%20at%2019.55.11.jpeg)) :
    *   Modèle 1 (Exogenous: None).
    *   $t_{stat} (ADF) = -17.50026$ (p-value = $0.0000$).
    *   Valeur critique à 5% = $-1.941892$.
    *   Puisque $-17.50 < -1.94$, **on rejette $H_0$** à 5%. La différence première $D(X_1)$ est stationnaire.
*   **Conclusion pour $X_1$ :** La série $X_1$ est intégrée d'ordre 1, notée **$X_1 \sim I(1)$**.

---

### 2. Analyse de la Variable $X_2$

#### A. Inspection Visuelle
Le graphique de $X_2$ ([WhatsApp Image 2026-06-24 at 19.55.15 (2).jpeg](file:///c:/Users/HP/Desktop/sousou/WhatsApp%20Image%202026-06-24%20at%2019.55.15%20(2).jpeg)) présente également une tendance linéaire haussière.

#### B. Étape 1 : Modèle 3 (Constante + Tendance)
*   **Résultats EViews** ([WhatsApp Image 2026-06-24 at 19.55.13.jpeg](file:///c:/Users/HP/Desktop/sousou/WhatsApp%20Image%202026-06-24%20at%2019.55.13.jpeg)) :
    *   $t_{stat} (ADF) = -2.311877$ (p-value = $0.4257$).
    *   Valeur critique à 5% = $-3.424926$.
    *   $SCR_3 = 67.21507$.
*   **Décision :** $-2.31 > -3.42$. **On ne rejette pas $H_0$** (présence de racine unitaire).
*   **Test de la tendance ($F_3$) :**
    *   Sous contrainte, $SCR_{3c} = 68.63$ (d'après vos notes manuscrites).
    *   $F_3 = \frac{(68.63 - 67.21) / 2}{67.21 / 297} = 3.137$.
    *   Puisque $3.137 < 6.30$, la tendance n'est pas significative. **On passe au Modèle 2.**

#### C. Étape 2 : Modèle 2 (Constante)
*   **Résultats EViews** ([WhatsApp Image 2026-06-24 at 19.55.14.jpeg](file:///c:/Users/HP/Desktop/sousou/WhatsApp%20Image%202026-06-24%20at%2019.55.14.jpeg)) :
    *   $t_{stat} (ADF) = -2.003127$ (p-value = $0.2855$).
    *   Valeur critique à 5% = $-2.870996$.
    *   $SCR_2 = 68.03888$.
*   **Décision :** $-2.00 > -2.87$. **On ne rejette pas $H_0$** (présence de racine unitaire).
*   **Test de la constante ($F_2$) :**
    *   Sous contrainte, $SCR_{2c} = 73.48$.
    *   $F_2 = \frac{(73.48 - 68.03) / 2}{68.03 / 298} = 11.936$.
    *   Puisque $11.936 > 4.61$, **on rejette la contrainte** (la constante est statistiquement significative).
*   **Conclusion de l'étape :** La série originale $X_2$ est un processus non stationnaire de type **DS avec dérive** (drift).

#### D. Analyse de la Différence Première $D(X_2)$
*   **Test ADF sur $D(X_2)$** ([WhatsApp Image 2026-06-24 at 19.55.15 (1).jpeg](file:///c:/Users/HP/Desktop/sousou/WhatsApp%20Image%202026-06-24%20at%2019.55.15%20(1).jpeg)) :
    *   Modèle 2 (Exogenous: Constant).
    *   $t_{stat} (ADF) = -16.18728$ (p-value = $0.0000$).
    *   Valeur critique à 5% = $-2.871029$.
    *   Puisque $-16.187 < -2.871$, **on rejette $H_0$**. La différence première $D(X_2)$ est stationnaire.
*   **Conclusion pour $X_2$ :** La série $X_2$ est intégrée d'ordre 1, notée **$X_2 \sim I(1)$**.

---

### 3. Analyse de la Variable $X_3$

#### A. Étape 1 : Modèle 3 (Constante + Tendance)
*   **Résultats EViews** ([WhatsApp Image 2026-06-24 at 19.55.16.jpeg](file:///c:/Users/HP/Desktop/sousou/WhatsApp%20Image%202026-06-24%20at%2019.55.16.jpeg)) :
    *   $t_{stat} (ADF) = -0.099589$ (p-value = $0.9947$).
    *   Valeur critique à 5% = $-3.424926$.
    *   $SCR_3 = 4694.999$.
*   **Décision :** $-0.09 > -3.42$. **On ne rejette pas $H_0$** (présence de racine unitaire).
*   **Test de la tendance ($F_3$) :**
    *   Sous contrainte, $SCR_{3c} = 4728.566$.
    *   $F_3 = \frac{(4728.566 - 4694.999) / 2}{4694.999 / 297} = 1.06$.
    *   Puisque $1.06 < 6.30$, la tendance n'est pas significative. **On passe au Modèle 2.**

#### B. Étape 2 : Modèle 2 (Constante)
*   **Résultats EViews** ([WhatsApp Image 2026-06-24 at 19.55.18.jpeg](file:///c:/Users/HP/Desktop/sousou/WhatsApp%20Image%202026-06-24%20at%2019.55.18.jpeg)) :
    *   $t_{stat} (ADF) = 1.726397$ (p-value = $0.9997$).
    *   Valeur critique à 5% = $-2.870996$.
    *   $SCR_2 = 4697.807$.
*   **Décision :** $1.72 > -2.87$. **On ne rejette pas $H_0$** (présence de racine unitaire).
*   **Test de la constante ($F_2$) :**
    *   Sous contrainte, $SCR_{2c} = 5348.012$.
    *   $F_2 = \frac{(5348.012 - 4697.807) / 2}{4697.807 / 298} = 20.62$.
    *   Puisque $20.62 > 4.61$, **on rejette la contrainte** (la constante est statistiquement significative).
*   **Conclusion de l'étape :** La série originale $X_3$ est un processus non stationnaire de type **DS avec dérive**.

#### C. Analyse de la Différence Première $D(X_3)$
*   D'après vos notes manuscrites ([WhatsApp Image 2026-06-24 at 19.53.57.jpeg](file:///c:/Users/HP/Desktop/sousou/WhatsApp%20Image%202026-06-24%20at%2019.53.57.jpeg)) :
    *   $t_{stat} (ADF) = -17.38$.
    *   Valeur critique à 5% = $-2.87$.
    *   Puisque $-17.38 < -2.87$, **on rejette $H_0$** (absence de racine unitaire). La différence première $D(X_3)$ est stationnaire.
*   **Conclusion pour $X_3$ :** La série $X_3$ est intégrée d'ordre 1, notée **$X_3 \sim I(1)$**.

---

## III. Synthèse Globale des Résultats

Le tableau ci-dessous résume les caractéristiques finales obtenues pour chaque variable étudiée :

| Variable | Modèle Optimal Initial | Type de Processus (Non Stationnaire) | Stationnaire en Différence Première ? | Ordre d'Intégration |
| :---: | :---: | :---: | :---: | :---: |
| **$X_1$** | Modèle 1 | **DS pur** (Difference Stationary sans dérive) | Oui ($t = -17.50$) | **$I(1)$** |
| **$X_2$** | Modèle 2 | **DS avec dérive** (drift) | Oui ($t = -16.19$) | **$I(1)$** |
| **$X_3$** | Modèle 2 | **DS avec dérive** (drift) | Oui ($t = -17.38$) | **$I(1)$** |
