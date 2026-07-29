# Integration by Parts


```{admonition} Connection to MTP
 Used in all chapters, with the strongest connection to Chapters 3 and 4.   
 * Chapter 3: Solving problems with Maxwell’s velocity distribution  
 * Chapter 4: The derivation of Langevin theory
```

## Theory

### Formula for integration by parts:
$
\int_{a}^b u(x) v'(x) dx= [uv]_{a}^b - \int_{a}^b u'(x) v(x) dx
$

### Video on integration by parts:
<iframe width="560" height="315" 
src="https://www.youtube.com/embed/TLVVUC0DSFM" 
frameborder="0" allowfullscreen></iframe>



## Exercises

```{exercise}
:label: Exercise1
$\int_{x=-\infty}^{\infty} x e^{-x^2} dx$
```
```{solution} Exercise1
:label: Solution1
:class: dropdown
$0$
```

```{exercise}
:label: Exercise2
$\int_{x=-\infty}^{\infty} x^2 e^{-x^2} dx$
```
```{solution} Exercise2
:label: Solution2
:class: dropdown
$\frac{\sqrt{\pi}}{2}$
```

```{exercise}
:label: Exercise3
$\int_{x=-\infty}^{\infty} x^3 e^{-x^2} dx$
```
```{solution} Exercise3
:label: Solution3
:class: dropdown
$0$
```

```{exercise}
:label: Exercise4
$\int_{x=0}^{\infty} x e^{-x^2} dx$
```
```{hint}
:class: dropdown
Try u-substitution here.
```

```{solution} Exercise4
:label: Solution4
:class: dropdown
$\frac{1}{2}$  


Substitute $u = x^2$, so $du = 2x dx$:

$$
    \int_0^{\infty} xe^{-x^2}dx = \frac{1}{2}\int_0^{\infty} e^{-u}du = \frac{1}{2}\left[-e^{-u}\right]_0^{\infty} = \boxed{\frac{1}{2}}
$$

```

```{exercise}
:label: Exercise5
$\int_{x=0}^{\infty} x^3 e^{-x^2} dx$
```
```{solution} Exercise5
:label: Solution5
:class: dropdown
$\frac{1}{2}$  

Use integration by parts with $u = x^2$ and $dv = xe^{-x^2}dx$, so $du = 2x dx$ and $v = -\tfrac{1}{2}e^{-x^2}$:

$$
    \int_0^{\infty} x^3e^{-x^2}dx = \left[-\frac{x^2}{2}e^{-x^2}\right]_0^{\infty} + \int_0^{\infty} xe^{-x^2}dx
$$

The boundary term vanishes, and the remaining integral is exactly the result from {numref}`Exercise4`:

$$
    \int_0^{\infty} x^3e^{-x^2}dx = 0 + \frac{1}{2} = \boxed{\frac{1}{2}}
$$
```

```{exercise}
:label: Exercise6
$\int_{x=-\infty}^{\infty} x^2 e^{-x^2} dx$
```
```{solution} Exercise6
:label: Solution6
:class: dropdown
$\frac{3\sqrt{\pi}}{8}$
```
