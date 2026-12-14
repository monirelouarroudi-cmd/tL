# Séance 8 — Veille du contrôle : exercices d'entraînement complémentaires

**Niveau :** Terminale spécialité maths — **Durée :** 2 h
**Thèmes annoncés pour le contrôle :** limites, récurrence, suites et limites ensemble, suites arithmétiques / géométriques avec Python, point d'intersection, plan médiateur, projeté orthogonal, géométrie dans l'espace.

**Lien avec la séance 7 (TG‑E‑04)** : les limites, les suites $u_{n+1}=au_n+b$, Python, sphère, projeté orthogonal et distance sont déjà travaillés. Cette séance complète avec ce qui n'avait **pas** été vu : le **raisonnement par récurrence**, le **plan médiateur**, les **droites en représentation paramétrique** et les **points d'intersection**.

---

## 0. Déroulé conseillé (2 h)

| Durée | Contenu |
|---|---|
| 15 min | Rappel express + nouveautés (partie 1) |
| 20 min | Exercices faciles |
| 30 min | Exercices moyens |
| 30 min | Exercices difficiles |
| 20 min | Très difficile (géométrie de synthèse + récurrence) |
| 5 min | Checklist de la veille (partie 4) |

---

# 1. Rappels et compléments

## 1.1 Récurrence (modèle de rédaction)

Pour montrer que $\mathcal P(n)$ est vraie pour tout $n\ge n_0$ :

1. **Initialisation :** on vérifie $\mathcal P(n_0)$.
2. **Hérédité :** on suppose $\mathcal P(n)$ vraie pour un $n\ge n_0$ **fixé** (hypothèse de récurrence) et on démontre $\mathcal P(n+1)$.
3. **Conclusion :** « par récurrence, $\mathcal P(n)$ est vraie pour tout $n\ge n_0$ ».

**Réflexe :** écrire clairement ce qu'on doit démontrer au rang $n+1$, puis partir de $u_{n+1}=f(u_n)$ et utiliser l'hypothèse sur $u_n$.

## 1.2 Suites et limites ensemble

Pour $u_{n+1}=f(u_n)$ avec $f$ continue :

1. Encadrer ($a\le u_n\le b$) **par récurrence**.
2. Monotonie : étudier le signe de $u_{n+1}-u_n$ (ou récurrence).
3. Une suite monotone et bornée **converge**.
4. La limite $\ell$ vérifie $\ell=f(\ell)$ (point fixe) : on résout et on garde la solution compatible avec l'encadrement.

## 1.3 Suites arithmétiques et géométriques

| | Arithmétique | Géométrique |
|---|---|---|
| Relation | $u_{n+1}=u_n+r$ | $u_{n+1}=q\,u_n$ |
| Terme général | $u_n=u_0+nr$ | $u_n=u_0\,q^n$ |
| Somme $u_0+\dots+u_n$ | $(n+1)\dfrac{u_0+u_n}{2}$ | $u_0\dfrac{1-q^{n+1}}{1-q}$ |

Algorithme de seuil : `while` sur la condition **contraire** de celle qu'on veut atteindre, avec un compteur `n`.

## 1.4 Droites, plan médiateur, intersections (nouveautés)

**Représentation paramétrique** de la droite passant par $A(x_A;y_A;z_A)$ de vecteur directeur $\vec u(a;b;c)$ :

$$\begin{cases}x=x_A+ta\\ y=y_A+tb\\ z=z_A+tc\end{cases}\qquad t\in\mathbb R$$

**Plan médiateur de $[AB]$** : ensemble des points $M$ tels que $MA=MB$. Il passe par le milieu $I$ de $[AB]$ et a pour vecteur normal $\overrightarrow{AB}$ :

$$\overrightarrow{AB}\cdot\overrightarrow{IM}=0$$

**Point d'intersection droite / plan :** on remplace $x,y,z$ (en fonction de $t$) dans l'équation du plan, on résout en $t$ :

- une solution $t_0$ : un point d'intersection ;
- aucune solution ($0=k\ne0$) : droite parallèle au plan, sans point commun ;
- tout $t$ convient : la droite est contenue dans le plan.

**Point d'intersection de deux droites :** on égale les trois coordonnées (système en $t$ et $s$). Si le système a une solution, les droites sont sécantes ; sinon elles sont parallèles ou non coplanaires.

**Projeté orthogonal de $M$ sur un plan :** $H=M+t\vec n$ avec $H\in\mathcal P$.

---

# 2. Exercices

## 🟢 Niveau facile

**F1 (limites).** Déterminer les limites :

- a) $\dfrac{5n+2}{2n-1}$
- b) $n^2-3n$
- c) $\dfrac{3^n}{5^n}$
- d) $2-\dfrac1n$

**F2 (récurrence).** $u_0=1$ et $u_{n+1}=2u_n+1$. Montrer par récurrence que $u_n=2^{n+1}-1$.

**F3 (Python, arithmétique et géométrique).**

```python
def terme(n):
    u = 2
    for k in range(n):
        u = u + 3
    return u

def terme2(n):
    v = 5
    for k in range(n):
        v = 2 * v
    return v
```

1. Nature des deux suites, formule explicite, valeurs de `terme(5)` et `terme2(4)`.
2. Écrire une fonction `seuil()` qui renvoie le plus petit $n$ tel que $2+3n>100$.

**F4 (plan médiateur).** $A(1;2;3)$ et $B(3;0;5)$. Donner une équation du plan médiateur de $[AB]$.

**F5 (droite).** Donner une représentation paramétrique de la droite $d$ passant par $A(1;0;2)$ de vecteur directeur $\vec u(1;2;-1)$. Le point $B(2;2;1)$ est‑il sur $d$ ? Donner le point de $d$ obtenu pour $t=2$.

<details>
<summary><b>Corrections faciles</b></summary>

**F1.**

- a) $\dfrac{5n+2}{2n-1}=\dfrac{5+\frac2n}{2-\frac1n}\to\dfrac52$.
- b) $n^2-3n=n^2\left(1-\frac3n\right)\to+\infty$.
- c) $\left(\dfrac35\right)^n\to0$ car $-1<\frac35<1$.
- d) $2-\frac1n\to2$.

**F2.**

*Initialisation* : $u_0=1=2^1-1$ ✔.

*Hérédité* : on suppose $u_n=2^{n+1}-1$ pour un $n$ fixé. Alors

$$u_{n+1}=2u_n+1=2\left(2^{n+1}-1\right)+1=2^{n+2}-1$$

ce qui est la formule au rang $n+1$.

*Conclusion* : par récurrence, $u_n=2^{n+1}-1$ pour tout $n\in\mathbb N$.

**F3.**

1. `terme` : suite arithmétique de raison $3$, $u_0=2$, donc $u_n=2+3n$ et `terme(5)` $=17$. `terme2` : suite géométrique de raison $2$, $v_0=5$, donc $v_n=5\times2^n$ et `terme2(4)` $=80$.

2.
```python
def seuil():
    n = 0
    u = 2
    while u <= 100:
        u = u + 3
        n = n + 1
    return n
```
$2+3n>100\iff n>\frac{98}3\approx32{,}67$, donc la fonction renvoie **33** (car $u_{32}=98$ et $u_{33}=101$).

**F4.** Milieu $I(2;1;4)$ et $\overrightarrow{AB}(2;-2;2)$. Le plan médiateur a pour normal $(1;-1;1)$ :

$$(x-2)-(y-1)+(z-4)=0\iff x-y+z-5=0$$

Contrôle : $A$ donne $-3$ et $B$ donne $+3$ (opposés, donc symétriques par rapport au plan ✔).

**F5.**

$$\begin{cases}x=1+t\\ y=2t\\ z=2-t\end{cases}$$

Pour $B(2;2;1)$ : $x=2\Rightarrow t=1$, puis $y=2$ ✔ et $z=1$ ✔ : $B\in d$. Pour $t=2$ : $(3;4;0)$.
</details>

---

## 🟡 Niveau moyen

**M1 (limites).** Déterminer :

- a) $\sqrt{n^2+2n}-n$
- b) $\dfrac{5^n-2^n}{5^n+3^n}$
- c) $u_n=\dfrac{n+\sin n}{n+1}$ (gendarmes)

**M2 (récurrence et limite).** Montrer par récurrence que $2^n\ge n+1$ pour tout $n\in\mathbb N$, puis en déduire $\lim2^n$.

**M3 (suite géométrique et Python).** Une machine perd $10\%$ de sa valeur chaque année. Valeur initiale $w_0=800$ €.

1. Nature de $(w_n)$, expression de $w_n$ et limite.
2. Écrire une fonction qui renvoie le premier $n$ tel que $w_n<400$ ; donner sa valeur.
3. Calculer $S_n=w_0+\dots+w_n$ et sa limite.

**M4 (script mystère).**

```python
def mystere():
    u = 100
    n = 0
    while u >= 10:
        u = u * 0.8
        n = n + 1
    return n
```

Que calcule ce script ? Quelle est la valeur renvoyée ?

**M5 (géométrie).** $A(1;0;-1)$, $B(3;2;1)$, $C(0;1;2)$.

1. Équation du plan médiateur $\mathcal P$ de $[AB]$.
2. Montrer que $C\in\mathcal P$. Que peut‑on en déduire sur le triangle $ABC$ ?
3. La droite $\Delta$ passant par $O$ de vecteur directeur $\vec u(1;2;-1)$ coupe‑t‑elle $\mathcal P$ ? Où ?

<details>
<summary><b>Corrections moyennes</b></summary>

**M1.**

a)

$$\sqrt{n^2+2n}-n=\frac{2n}{\sqrt{n^2+2n}+n}=\frac{2}{\sqrt{1+\frac2n}+1}\longrightarrow\frac22=1$$

b) On divise par $5^n$ :

$$\frac{5^n-2^n}{5^n+3^n}=\frac{1-\left(\frac25\right)^n}{1+\left(\frac35\right)^n}\longrightarrow1$$

c) Comme $-1\le\sin n\le1$ :

$$\frac{n-1}{n+1}\le u_n\le\frac{n+1}{n+1}=1$$

Or $\dfrac{n-1}{n+1}=\dfrac{1-\frac1n}{1+\frac1n}\to1$. Par le théorème des gendarmes, $u_n\to1$.

**M2.**

*Initialisation* : $2^0=1\ge0+1$ ✔.

*Hérédité* : on suppose $2^n\ge n+1$. Alors

$$2^{n+1}=2\times2^n\ge2(n+1)=2n+2\ge n+2$$

car $n\ge0$. C'est l'inégalité au rang $n+1$.

*Conclusion* : $2^n\ge n+1$ pour tout $n$. Comme $n+1\to+\infty$, par comparaison $2^n\to+\infty$.

**M3.**

1. Baisse de $10\%$ : on multiplie par $0{,}9$. Suite géométrique de raison $0{,}9$, donc $w_n=800\times0{,}9^n$ et $w_n\to0$.

2.
```python
def seuil():
    n = 0
    w = 800
    while w >= 400:
        w = 0.9 * w
        n = n + 1
    return n
```
$0{,}9^n<0{,}5\iff n>\frac{\ln0{,}5}{\ln0{,}9}\approx6{,}58$. La fonction renvoie **7** (vérification : $w_6\approx425{,}2$ et $w_7\approx382{,}6$).

3.

$$S_n=800\times\frac{1-0{,}9^{n+1}}{0{,}1}=8000\left(1-0{,}9^{n+1}\right)\longrightarrow8000$$

**M4.** Le script multiplie $u$ par $0{,}8$ à chaque tour et compte le nombre de tours jusqu'à ce que $u<10$ : il renvoie le plus petit $n$ tel que $100\times0{,}8^n<10$, soit $0{,}8^n<0{,}1\iff n>\frac{\ln0{,}1}{\ln0{,}8}\approx10{,}32$. Valeur renvoyée : **11** ($0{,}8^{10}\approx0{,}107\ge0{,}1$ et $0{,}8^{11}\approx0{,}086<0{,}1$).

**M5.**

1. Milieu $I(2;1;0)$, $\overrightarrow{AB}(2;2;2)$ : normal $(1;1;1)$.

$$(x-2)+(y-1)+z=0\iff x+y+z-3=0$$

2. $C$ : $0+1+2-3=0$ ✔, donc $C\in\mathcal P$, c'est‑à‑dire $CA=CB$. Vérification : $CA^2=1+1+9=11$ et $CB^2=9+1+1=11$. Le triangle $ABC$ est **isocèle en $C$**.

3. $\Delta$ : $(t;2t;-t)$. On remplace dans $\mathcal P$ : $t+2t-t-3=0\iff2t=3\iff t=\frac32$.

$$\left(\frac32;3;-\frac32\right)$$

C'est l'unique point d'intersection.
</details>

---

## 🟠 Niveau difficile

**D1 (suites et limites ensemble).** $u_0=0$ et $u_{n+1}=\sqrt{u_n+2}$.

1. Calculer $u_1$ et $u_2$ (valeurs exactes ou approchées).
2. Montrer par récurrence que $0\le u_n\le2$ pour tout $n$.
3. Montrer que $(u_n)$ est croissante.
4. En déduire que $(u_n)$ converge, puis déterminer sa limite $\ell$.
5. Écrire une fonction Python qui renvoie le premier rang $n$ tel que $2-u_n<10^{-3}$.

**D2 (récurrence et intersection de droites).** On considère les droites

$$d:\ \begin{cases}x=1+t\\ y=2-t\\ z=3+2t\end{cases}\qquad d':\ \begin{cases}x=2+s\\ y=s\\ z=5+s\end{cases}$$

1. Montrer que $d$ et $d'$ ne sont pas parallèles.
2. Déterminer leur éventuel point d'intersection.
3. Le plan $\mathcal P:\ x+y-z+1=0$ coupe‑t‑il $d$ ? Et $d'$ ? Préciser les points.

<details>
<summary><b>Corrections difficiles</b></summary>

**D1.**

1. $u_1=\sqrt2\approx1{,}414$ ; $u_2=\sqrt{\sqrt2+2}\approx1{,}848$.

2. *Initialisation* : $u_0=0\in[0;2]$ ✔.

*Hérédité* : on suppose $0\le u_n\le2$. Alors $2\le u_n+2\le4$ et, la fonction racine étant croissante, $\sqrt2\le u_{n+1}\le2$, donc $0\le u_{n+1}\le2$.

*Conclusion* : $0\le u_n\le2$ pour tout $n$.

3. $u_{n+1}^2-u_n^2=u_n+2-u_n^2=(2-u_n)(u_n+1)$. D'après 2., $2-u_n\ge0$ et $u_n+1>0$, donc $u_{n+1}^2\ge u_n^2$. Comme $u_n\ge0$ et $u_{n+1}\ge0$, on a $u_{n+1}\ge u_n$ : $(u_n)$ est croissante.

4. $(u_n)$ est croissante et majorée par $2$, donc elle **converge** vers $\ell\in[0;2]$. La fonction $x\mapsto\sqrt{x+2}$ est continue, donc $\ell=\sqrt{\ell+2}$ :

$$\ell^2=\ell+2\iff\ell^2-\ell-2=0\iff(\ell-2)(\ell+1)=0$$

Comme $\ell\ge0$ : **$\ell=2$**.

5.
```python
from math import sqrt

def rang():
    u = 0
    n = 0
    while 2 - u >= 1e-3:
        u = sqrt(u + 2)
        n = n + 1
    return n
```
(Les valeurs : $u_5\approx1{,}99759$ donne un écart $\approx2{,}4\times10^{-3}\ge10^{-3}$, puis $u_6\approx1{,}99940$ donne un écart $\approx6\times10^{-4}<10^{-3}$ : le script renvoie **$n=6$**.)

**D2.**

1. $\vec u(1;-1;2)$ et $\vec u'(1;1;1)$ ne sont pas colinéaires : les droites ne sont pas parallèles.

2. On résout :

$$\begin{cases}1+t=2+s\\ 2-t=s\\ 3+2t=5+s\end{cases}$$

La 1ʳᵉ équation donne $t=1+s$. La 2ᵉ : $2-(1+s)=s\iff1-s=s\iff s=\frac12$, donc $t=\frac32$. La 3ᵉ : $3+3=6$ et $5+\frac12=5{,}5$ : $6\ne5{,}5$. Le système n'a **pas de solution** : les droites sont **non coplanaires** (ni parallèles, ni sécantes), il n'y a pas de point d'intersection.

3. Avec $d$ : $(1+t)+(2-t)-(3+2t)+1=0\iff1-2t=0\iff t=\frac12$, point $\left(\frac32;\frac32;4\right)$.

Avec $d'$ : $(2+s)+s-(5+s)+1=0\iff s-2=0\iff s=2$, point $(4;2;7)$.

Chaque droite coupe $\mathcal P$ en un seul point.
</details>

---

## 🔴 Niveau très difficile

**TD1 (récurrence et limite).** $u_0=1$ et $u_{n+1}=\dfrac{u_n}{1+u_n}$.

1. Calculer $u_1$, $u_2$, $u_3$ et conjecturer $u_n$.
2. Démontrer la conjecture par récurrence.
3. Déterminer $\lim u_n$ et $\lim nu_n$.
4. Écrire un script qui donne le premier rang $n$ tel que $u_n<0{,}01$.

**TD2 (géométrie de synthèse).** $A(1;0;0)$, $B(0;2;0)$, $C(0;0;3)$ et $O(0;0;0)$.

1. Montrer que $(ABC)$ a pour équation $6x+3y+2z-6=0$.
2. Déterminer le projeté orthogonal $H$ de $O$ sur $(ABC)$ et la distance $d(O,(ABC))$.
3. Équations des plans médiateurs de $[OA]$, $[OB]$ et $[OC]$, puis leur point d'intersection $\Omega$.
4. Montrer que $\Omega$ est équidistant de $O,A,B,C$ et donner l'équation de la sphère circonscrite.
5. Le plan médiateur de $[OA]$ coupe‑t‑il la droite $(BC)$ ? Et celui de $[OC]$ ?

<details>
<summary><b>Corrections très difficiles</b></summary>

**TD1.**

1. $u_1=\frac12$ ; $u_2=\frac{1/2}{3/2}=\frac13$ ; $u_3=\frac{1/3}{4/3}=\frac14$. Conjecture :

$$u_n=\frac1{n+1}$$

2. *Initialisation* : $u_0=1=\frac1{0+1}$ ✔.

*Hérédité* : on suppose $u_n=\frac1{n+1}$. Alors

$$u_{n+1}=\frac{\frac1{n+1}}{1+\frac1{n+1}}=\frac{\frac1{n+1}}{\frac{n+2}{n+1}}=\frac1{n+2}$$

*Conclusion* : $u_n=\frac1{n+1}$ pour tout $n$.

3. $u_n\to0$ ; $nu_n=\dfrac n{n+1}=\dfrac1{1+\frac1n}\to1$.

4.
```python
def rang():
    u = 1
    n = 0
    while u >= 0.01:
        u = u / (1 + u)
        n = n + 1
    return n
```
$\frac1{n+1}<0{,}01\iff n+1>100\iff n\ge100$ : le script renvoie **100**.

**TD2.**

1. $\overrightarrow{AB}(-1;2;0)$ et $\overrightarrow{AC}(-1;0;3)$ ne sont pas colinéaires et $\vec n(6;3;2)$ vérifie :

$$\vec n\cdot\overrightarrow{AB}=-6+6=0\qquad\vec n\cdot\overrightarrow{AC}=-6+6=0$$

Plan : $6x+3y+2z+d=0$, avec $A$ : $6+d=0$, donc $d=-6$ :

$$6x+3y+2z-6=0$$

(Contrôle : $B$ : $6-6=0$ ✔ ; $C$ : $6-6=0$ ✔.)

2. $H=(6t;3t;2t)$ : $36t+9t+4t-6=0\iff49t=6\iff t=\frac6{49}$.

$$H\left(\frac{36}{49};\frac{18}{49};\frac{12}{49}\right)\qquad d(O,(ABC))=\frac{|-6|}{\sqrt{36+9+4}}=\frac67$$

3. Milieu de $[OA]$ : $\left(\frac12;0;0\right)$, normal $\overrightarrow{OA}(1;0;0)$ : plan $x=\frac12$. De même, $y=1$ pour $[OB]$ et $z=\frac32$ pour $[OC]$. Le point d'intersection est

$$\Omega\left(\frac12;1;\frac32\right)$$

4. Distances au carré :

$$\Omega O^2=\frac14+1+\frac94=\frac72\qquad\Omega A^2=\frac14+1+\frac94=\frac72$$

et de même $\Omega B^2=\frac14+1+\frac94=\frac72$, $\Omega C^2=\frac14+1+\frac94=\frac72$. Donc $\Omega O=\Omega A=\Omega B=\Omega C=\sqrt{\frac72}=\frac{\sqrt{14}}2$.

Sphère circonscrite :

$$\left(x-\frac12\right)^2+(y-1)^2+\left(z-\frac32\right)^2=\frac72$$

5. $(BC)$ : $B(0;2;0)$, $\overrightarrow{BC}(0;-2;3)$, soit $(0;\ 2-2s;\ 3s)$. Pour $x=\frac12$ : $0=\frac12$ impossible. $(BC)$ est parallèle au plan $x=\frac12$ et **ne le coupe pas**. Pour $z=\frac32$ : $3s=\frac32\iff s=\frac12$ : on obtient $\left(0;1;\frac32\right)$, c'est le **milieu de $[BC]$**.
</details>

---

# 3. Rappel : ce qui est déjà couvert par la séance 7

Pour réviser en 5 minutes, revoir la fiche mémo de `Seance_7_Preparation_Controle_Bilan_TG-E-04.md` : limites (formes indéterminées, conjugué), suites $u_{n+1}=au_n+b$, sphère, plan, distance, projeté orthogonal.

---

# 4. Checklist de la veille

- **Limites :** écrire la forme indéterminée, puis la lever (terme dominant, conjugué, division par la plus grande base).
- **Récurrence :** trois étapes rédigées (initialisation, hérédité avec hypothèse, conclusion).
- **Suites et limites :** encadrer, monotonie, convergence, équation $\ell=f(\ell)$, garder la bonne solution.
- **Python :** `while` sur la condition contraire, incrément du compteur, `return` hors de la boucle.
- **Géométrie :** plan médiateur $=$ milieu $+$ $\overrightarrow{AB}$ normal ; intersection droite / plan $=$ remplacer $t$ ; projeté $=$ $M+t\vec n$ ; tester un point à chaque équation trouvée.
