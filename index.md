---
layout: default
title: Math Every Day
description: A brief guide to Fun Higher Math
---

Hi! This is the website for Math Every (Other) Day. This page will cover one theorem or mathematical idea every day. We will be addressing subjects from real analysis all the way through number theory and Galois theory. Each entry offers a brief overview of the idea and goes over problems and applications.

This guide isn't a comprehensive reference and is meant only as a quick and fun introduction. **Scroll down to see the topics for each day and click a day to begin!**


## Days

<div class="days">
{% for n in (1..50) %}<a href="./math_writeups/day{{ n }}.html">{{ n }}</a> {% assign last = n | modulo: 7 %}{% if last == 0 %}<br>{% endif %}{% endfor %}
</div>

1 - 7: Real Analysis

8 - 21: Complex Analysis

22 - 28: Ring Theory

29 - 42: Number Theory

43 - 48: Linear Algebra

49 - 50: Galois Theory


### [Day 1: Cauchy Sequences](./math_writeups/day1.html)

$$\forall \varepsilon > 0, \ \exists N \in \mathbb{N} \ \text{such that} \ \forall m,n > N, \ |x_m - x_n| < \varepsilon$$

### [Day 2: Heine Borel Theorem](./math_writeups/day2.html)

$$
\text{A set } X \subseteq \mathbb{R} \text{ is compact if and only if it is closed and bounded}
$$

### [Day 3: Limits in functions and sequences](./math_writeups/day3.html)

$$\lim_{n \to \infty} f_n(x) = f(x)$$

### [Day 4: Derivative](./math_writeups/day4.html)

$$f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$$

### [Day 5: Uniform and Pointwise Convergence](./math_writeups/day5.html)

$$\forall \varepsilon > 0, \ \exists N \ \text{such that} \ \forall n > N, \ \forall x \in U, \ \lvert f_n(x) - f(x) \rvert < \varepsilon$$

### [Day 6: Mean Value Theorem](./math_writeups/day6.html)

$$\exists c \in (a,b) \ \text{such that} \ f'(c) = \frac{f(b)-f(a)}{b-a}$$

### [Day 7: Arzelà–Ascoli theorem](./math_writeups/day7.html)

$$(F \subset R(X),\ \text{bounded and equicontinuous}) \implies \exists \{f_{n_k}\} \to f \text{ uniformly}$$

### [Day 8: Cauchy-Riemann Equations](./math_writeups/day8.html)

$$
\frac{\partial u}{\partial x} = \frac{\partial v}{\partial y}, \\
\frac{\partial u}{\partial y} = -\frac{\partial v}{\partial x}
$$

### [Day 9: Liouville's Theorem](./math_writeups/day9.html)

$$
\text{A bounded entire function } f : \mathbb{C} \to \mathbb{C} \text{ is constant}
$$

### [Day 10: Taylor Series](./math_writeups/day10.html)

$$
f(z) = \sum_{n=0}^{\infty}
a_n(z - z_0)^n, \,\, \,\ a_n=\frac{f^{(n)}(z_0)}{n!}
$$

### [Day 11: Singularities](./math_writeups/day11.html)

$$
\varepsilon > 0,\ B_\varepsilon(z_0) \setminus \{z_0\} \subseteq U \implies z_0 \text{ is an isolated singularity}
$$

### [Day 12: Contour Integration](./math_writeups/day12.html)

$$\int_\Gamma f(z)\,dz = \int_a^b f\bigl(\gamma(t)\bigr)\,\gamma'(t)\,dt$$

### [Day 13: The Cauchy Integral Theorem](./math_writeups/day13.html)

$$\int_\Gamma f(z)\,dz =0$$

### [Day 14: Cauchy Integral Formula](./math_writeups/day14.html)

$$f(z_0) = \frac{1}{2\pi i} \int_{\Gamma} \frac{f(z)}{z - z_0}\, dz$$

### [Day 15: Maximum Modulus Principle](./math_writeups/day15.html)

$$ \text{Holomorphic } f \text{ on connected open } U,\ \lvert f(z_0) \rvert \geq \lvert f(z) \rvert\ \forall z \in U \Rightarrow f \text{ constant}$$ 

### [Day 16: The Residue Theorem](./math_writeups/day16.html)

$$ \int_{\Gamma} f(z)\,dz = 2\pi i \sum_{k=1}^{n} \operatorname{Res}(f; z_k)$$ 

### [Day 17: Analytic Continuation](./math_writeups/day17.html)

$$
f : U \to \mathbb{C}, \quad g : V \to \mathbb{C}, \quad U \subset V \subset \mathbb{C}, \quad f = g|_U \Rightarrow g \text{ is analytic continuation of } f
$$

### [Day 18: Branch Point](./math_writeups/day18.html)

$$
z_0 \in \mathbb{C} \text{ is a branch point } \Leftrightarrow f(z_0 + \varepsilon e^{2\pi i t}) \text{ not single-valued on } t \in [0,1]
$$

### [Day 19: Branch Cuts](./math_writeups/day19.html)

$$\text{curves removed to make a multivalued function single valued on the remaining domain}$$

### [Day 20: Infinite Products](./math_writeups/day20.html)

$$\prod_{n=1}^{\infty} a_n=a_1a_2a_3\ldots$$

### [Day 21: Hadamard Factorization Theorem](./math_writeups/day21.html)

$$f(z) = e^{g(z)} z^m \prod_{n=1}^\infty \left(1 - \frac{z}{a_n}\right) e_{p_\kappa}\left(\frac{z}{a_n}\right)$$

### [Day 22: Commutative Property](./math_writeups/day22.html)

$$x \,\ast \, y = y \,\ast\, x \,, \quad \forall x,y \in S$$ 

### [Day 23: Associative Property](./math_writeups/day23.html)

$$(x \ast y) \ast z = x \ast (y \ast z), \quad \forall x, y, z \in S$$

### [Day 24: Identity Element](./math_writeups/day24.html)

$$s \ast 1=s, \quad \forall s \in S$$ 

### [Day 25: Inverse Element](./math_writeups/day25.html)

$$s \ast s^{-1} = 1, \quad \forall s \in S$$

### [Day 26: Distributive Property](./math_writeups/day26.html)

$$x\ast (y+z)=x\ast y + x\ast z,  \quad \forall x,y,z \in S$$

### [Day 27: Euclidean Domain](./math_writeups/day27.html)

$$
\forall\,a,b\in R\;,\exists\,q,r\in R\;\text{ s.t. }\;a=bq+r \text{ where }f(r)<f(b)
$$

### [Day 28: Ideal](./math_writeups/day28.html)

$$
I\subseteq R\ \text{is an ideal} \iff \forall\,a,b\in I,\ r\in R:\ a+b\in I,\ ra\in I
$$

### [Day 29: Modular Arithmetic](./math_writeups/day29.html)

$$m\mid a-b \iff a \equiv b\pmod{m}$$

### [Day 30: Well Ordering Principle](./math_writeups/day30.html)

$$
S \subseteq \mathbb{N},\ S \neq \varnothing \ \Rightarrow\ \exists\,m \in S, \text{such that $m$ is the least element in $S$}
$$

### [Day 31: The Division Algorithm](./math_writeups/day31.html)

$$
a,b\in\mathbb{Z},\ b\ne0\ \Rightarrow\ \exists!\,q,r\in\mathbb{Z}\text{ such that } a=bq+r,\ 0\le r<|b|
$$

### [Day 32: Bezout's Identity](./math_writeups/day32.html)

$$
a,b\in\mathbb{Z},\ \gcd(a,b)=d\ \Rightarrow\ \exists\,x,y\in\mathbb{Z} \text{ such that } ax+by=d
$$

### [Day 33: Unique Prime Factorization](./math_writeups/day33.html)

$$
n>1\in\mathbb{Z}\ \Rightarrow\ n=p_1\cdots p_k,\text{ for primes } p_i
$$

### [Day 34: Unit Group](./math_writeups/day34.html)

$$
U_n = \{\,a \in \mathbb{Z}_n \mid \gcd(a,n) = 1\,\}.
$$

### [Day 35: Fermat's Little Theorem](./math_writeups/day35.html)

$$
p\ \text{prime},\ a\in\mathbb{Z},\ \implies\ a^{p-1}\equiv 1 \pmod{p}
$$

### [Day 36: Chinese Remainder Theorem](./math_writeups/day36.html)

$$
x \equiv a_1\pmod{m_1}, x \equiv a_2\pmod{m_2},\ (m_1,m_2)=1 \ \implies \exists\, x
$$

### [Day 37: Wilson's Theorem](./math_writeups/day37.html)

$$
p\ \text{prime} \ \iff\ (p-1)! \equiv -1 \pmod{p}
$$

### [Day 38: Lagrange's Theorem](./math_writeups/day38.html)

$$
f(x)\in\mathbb{Z}_p[x],\ \deg f = n\implies\ f \text{ has at most }n \text{ roots in } \mathbb{Z}_p
$$

### [Day 39: Euler's Criterion](./math_writeups/day39.html)

$$
a^{\tfrac{p-1}{2}}\equiv\left(\tfrac{a}{p}\right)\pmod{p},\quad p\ \text{ odd prime },\ a\in\mathbb{Z}
$$

### [Day 40: Fermat's Sandwich Theorem](./math_writeups/day40.html)

$$
y^2 = x^3 - 2 \ \implies\ (x,y) = (3,\pm 5)
$$

### [Day 41: Pythagorean Triples](./math_writeups/day41.html)

$$
x^2+y^2=z^2
$$

### [Day 42: Freshman's Dream](./math_writeups/day42.html)

$$(x+y)^p \equiv x^p + y^p  \text{ in } \mathbb{Z}_p, \; p \text{ prime}$$

### [Day 43: Vector Spaces](./math_writeups/day43.html)

$$\text{Abelian group }V \text{ over field }F:\ u,v\in V,\ a\in F \implies u+v\in V,\ av\in V$$

### [Day 44: Linear Subspaces and Linear Independence ](./math_writeups/day44.html)

$$\text{A subspace of a vector space closed under addition and scalar multiplication}$$

### [Day 45: Dimension (of a Vector Space) ](./math_writeups/day45.html)

$$\dim V = |B|,\; B \text{ is a basis of } V$$

### [Day 46: Matrix ](./math_writeups/day46.html)

$$(AB)_{i,j} = \sum_{k=1}^n a_{i,k} b_{k,j}$$

### [Day 47: Dual Space](./math_writeups/day47.html)

$$V^* = \operatorname{Hom}(V,F)$$

### [Day 48: Dot Product](./math_writeups/day48.html)

$$u\cdot v = \sum_{i=1}^n u_i v_i\;$$

### [Day 49: Field Extension](./math_writeups/day49.html)

$$[L:K] = \dim_K L$$


### [Day 50: Primitive Element Theorem](./math_writeups/day50.html)

$$L/K \text{ finite and separable } \Rightarrow \exists\, a \in L : L = K(a)$$
