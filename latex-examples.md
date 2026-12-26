# LaTeX math examples for Markdown

Each example shows the result, then the source to copy.

## Fractions, powers and roots

### Quadratic formula

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

```text
$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$
```

### Pythagorean theorem

$$
a^2 + b^2 = c^2
$$

```text
$$
a^2 + b^2 = c^2
$$
```

### Compound interest

$$
A = P \left(1 + \frac{r}{n}\right)^{nt}
$$

```text
$$
A = P \left(1 + \frac{r}{n}\right)^{nt}
$$
```

## Sums, products and limits

### Sum of the first n integers

$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$

```text
$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$
```

### Factorial as a product

$$
n! = \prod_{k=1}^{n} k
$$

```text
$$
n! = \prod_{k=1}^{n} k
$$
```

### Limit definition of e

$$
e = \lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^{n}
$$

```text
$$
e = \lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^{n}
$$
```

## Calculus

### Definition of the derivative

$$
f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}
$$

```text
$$
f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}
$$
```

### Fundamental theorem of calculus

$$
\int_{a}^{b} f(x)\,dx = F(b) - F(a)
$$

```text
$$
\int_{a}^{b} f(x)\,dx = F(b) - F(a)
$$
```

### Gaussian integral

$$
\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}
$$

```text
$$
\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}
$$
```

## Matrices and systems

### Matrix times vector

$$
\begin{bmatrix}
a & b \\
c & d
\end{bmatrix}
\begin{bmatrix}
x \\
y
\end{bmatrix}
=
\begin{bmatrix}
ax + by \\
cx + dy
\end{bmatrix}
$$

```text
$$
\begin{bmatrix}
a & b \\
c & d
\end{bmatrix}
\begin{bmatrix}
x \\
y
\end{bmatrix}
=
\begin{bmatrix}
ax + by \\
cx + dy
\end{bmatrix}
$$
```

### Piecewise function

$$
|x| =
\begin{cases}
x & \text{if } x \ge 0 \\
-x & \text{if } x < 0
\end{cases}
$$

```text
$$
|x| =
\begin{cases}
x & \text{if } x \ge 0 \\
-x & \text{if } x < 0
\end{cases}
$$
```

### Aligned steps

$$
\begin{aligned}
2x + 3 &= 11 \\
2x &= 8 \\
x &= 4
\end{aligned}
$$

```text
$$
\begin{aligned}
2x + 3 &= 11 \\
2x &= 8 \\
x &= 4
\end{aligned}
$$
```

## Statistics

### Mean

$$
\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i
$$

```text
$$
\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i
$$
```

### Sample standard deviation

$$
s = \sqrt{\frac{1}{n-1} \sum_{i=1}^{n} (x_i - \bar{x})^2}
$$

```text
$$
s = \sqrt{\frac{1}{n-1} \sum_{i=1}^{n} (x_i - \bar{x})^2}
$$
```

### Bayes' theorem

$$
P(A \mid B) = \frac{P(B \mid A)\,P(A)}{P(B)}
$$

```text
$$
P(A \mid B) = \frac{P(B \mid A)\,P(A)}{P(B)}
$$
```

### Normal distribution

$$
f(x) = \frac{1}{\sigma \sqrt{2\pi}} \, e^{-\frac{(x - \mu)^2}{2\sigma^2}}
$$

```text
$$
f(x) = \frac{1}{\sigma \sqrt{2\pi}} \, e^{-\frac{(x - \mu)^2}{2\sigma^2}}
$$
```

## Physics

### Mass-energy relation

$$
E = mc^2
$$

```text
$$
E = mc^2
$$
```

### Newton's second law

$$
\vec{F} = m\vec{a}
$$

```text
$$
\vec{F} = m\vec{a}
$$
```

## Inline math

The area of a circle is $A = \pi r^2$, where $r$ is the radius.

```text
The area of a circle is $A = \pi r^2$, where $r$ is the radius.
```

In many Markdown apps, a price needs a backslash before the dollar sign, such as `\$20`, so that it is not read as math.
