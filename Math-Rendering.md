# Math Rendering

The AI Tutor Platform automatically detects and renders mathematical expressions using KaTeX, providing beautiful, publication-quality mathematical notation.

## Overview

Mathematical expressions are automatically:
- **Detected** in AI responses
- **Converted** to LaTeX format
- **Rendered** using KaTeX
- **Displayed** with proper formatting

## Supported Notation

### Inline Math

Use single dollar signs for inline expressions:

```
The equation $E = mc^2$ shows the relationship...
```

Renders as: The equation E = mc² shows the relationship...

### Display Math

Use double dollar signs for centered equations:

```
$$
\int_{a}^{b} f(x) dx = F(b) - F(a)
$$
```

Renders as a centered, formatted equation.

## Common Mathematical Expressions

### Basic Operations

```latex
$x + y$           # Addition
$x - y$           # Subtraction
$x \times y$      # Multiplication
$x \div y$        # Division
$\frac{x}{y}$     # Fraction
```

### Exponents and Roots

```latex
$x^2$             # Squared
$x^{10}$          # Power
$\sqrt{x}$        # Square root
$\sqrt[3]{x}$     # Cube root
```

### Greek Letters

```latex
$\alpha, \beta, \gamma$    # Lowercase
$\Alpha, \Beta, \Gamma$    # Uppercase
$\pi, \theta, \omega$      # Common symbols
```

### Calculus

```latex
$\frac{dy}{dx}$                    # Derivative
$\int f(x) dx$                     # Integral
$\lim_{x \to \infty} f(x)$        # Limit
$\sum_{i=1}^{n} x_i$              # Summation
$\prod_{i=1}^{n} x_i$             # Product
```

### Algebra

```latex
$x^2 + 2x + 1 = 0$                # Quadratic
$(x + 1)(x - 1) = x^2 - 1$        # Factoring
$\sqrt{x^2 + y^2}$                # Pythagorean
```

### Matrices

```latex
$$
\begin{bmatrix}
a & b \\
c & d
\end{bmatrix}
$$
```

### Systems of Equations

```latex
$$
\begin{cases}
x + y = 5 \\
2x - y = 1
\end{cases}
$$
```

## Enhanced Math Reasoning

The platform includes enhanced math reasoning that:
- **Detects** mathematical queries automatically
- **Increases** token limit for detailed explanations
- **Provides** step-by-step solutions
- **Formats** answers with proper LaTeX

### Automatic Detection

Math queries are detected by keywords:
- solve, calculate, compute
- equation, formula, expression
- derivative, integral, limit
- algebra, calculus, geometry
- trigonometry, statistics

### Enhanced Response

When math is detected:
```javascript
// Automatically increases token limit
maxTokens: 4000  // vs standard 1500

// Uses specialized prompt
systemPrompt: "Provide step-by-step mathematical solutions..."
```

## Usage Examples

### Algebra

**User**: "Solve: $2x + 5 = 15$"

**AI Response**:
```
Let me solve this step by step:

$$2x + 5 = 15$$

Step 1: Subtract 5 from both sides
$$2x = 10$$

Step 2: Divide both sides by 2
$$x = 5$$

Therefore, $x = 5$
```

### Calculus

**User**: "Find the derivative of $f(x) = x^3 + 2x^2 - 5x + 1$"

**AI Response**:
```
Using the power rule:

$$f'(x) = 3x^2 + 4x - 5$$

Explanation:
- Derivative of $x^3$ is $3x^2$
- Derivative of $2x^2$ is $4x$
- Derivative of $-5x$ is $-5$
- Derivative of constant $1$ is $0$
```

### Geometry

**User**: "What's the area of a circle with radius 5?"

**AI Response**:
```
The area formula is:

$$A = \pi r^2$$

Substituting $r = 5$:

$$A = \pi \times 5^2 = 25\pi \approx 78.54$$

Therefore, the area is approximately $78.54$ square units.
```

## Configuration

### KaTeX Settings

```javascript
// src/lib/components/MathRenderer.svelte
const katexOptions = {
  throwOnError: false,
  displayMode: false,
  output: 'html',
  strict: false,
  trust: false,
  macros: {
    "\\RR": "\\mathbb{R}",
    "\\NN": "\\mathbb{N}"
  }
};
```

### Math Detection

```javascript
// Detect math in text
function containsMath(text) {
  return /\$.*?\$|\$\$.*?\$\$/s.test(text);
}

// Extract math expressions
function extractMath(text) {
  return text.match(/\$\$?[^$]+\$\$?/g);
}
```

## Implementation

### Component Structure

```svelte
<!-- MathRenderer.svelte -->
<script>
  import katex from 'katex';
  export let content;
  
  function renderMath(text) {
    return text.replace(/\$\$([^$]+)\$\$/g, (match, math) => {
      return katex.renderToString(math, { displayMode: true });
    }).replace(/\$([^$]+)\$/g, (match, math) => {
      return katex.renderToString(math, { displayMode: false });
    });
  }
</script>

<div class="math-content">
  {@html renderMath(content)}
</div>
```

### CSS Styling

```css
/* KaTeX styles */
@import 'katex/dist/katex.min.css';

.math-content {
  font-size: 1.1em;
  line-height: 1.6;
}

.katex-display {
  margin: 1em 0;
  text-align: center;
}
```

## Advanced Features

### Custom Macros

Define shortcuts for common expressions:

```javascript
macros: {
  "\\RR": "\\mathbb{R}",      // Real numbers
  "\\NN": "\\mathbb{N}",      // Natural numbers
  "\\ZZ": "\\mathbb{Z}",      // Integers
  "\\QQ": "\\mathbb{Q}",      // Rationals
  "\\CC": "\\mathbb{C}"       // Complex numbers
}
```

### Chemical Formulas

```latex
$\ce{H2O}$                    # Water
$\ce{CO2}$                    # Carbon dioxide
$\ce{C6H12O6}$                # Glucose
```

### Physics Notation

```latex
$\vec{F} = m\vec{a}$          # Force vector
$E = h\nu$                    # Photon energy
$\Delta x \Delta p \geq \frac{\hbar}{2}$  # Uncertainty
```

## Best Practices

### For Users

1. **Use LaTeX syntax** for complex expressions
2. **Single $** for inline math
3. **Double $$** for display equations
4. **Test rendering** before submitting

### For Developers

1. **Sanitize input** to prevent XSS
2. **Handle errors** gracefully
3. **Cache rendered** expressions
4. **Optimize performance** for long documents

## Troubleshooting

### Math Not Rendering

**Check**:
- Proper $ delimiters
- Valid LaTeX syntax
- KaTeX loaded correctly
- No JavaScript errors

### Incorrect Display

**Solutions**:
- Verify LaTeX syntax
- Check for special characters
- Use proper escaping
- Test in LaTeX editor first

### Performance Issues

**Optimize**:
- Limit expression complexity
- Cache rendered results
- Use display mode sparingly
- Minimize re-renders

## Examples Gallery

### Quadratic Formula

```latex
$$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$
```

### Pythagorean Theorem

```latex
$$a^2 + b^2 = c^2$$
```

### Euler's Identity

```latex
$$e^{i\pi} + 1 = 0$$
```

### Taylor Series

```latex
$$f(x) = \sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x-a)^n$$
```

### Matrix Multiplication

```latex
$$
\begin{bmatrix}
a & b \\
c & d
\end{bmatrix}
\begin{bmatrix}
e & f \\
g & h
\end{bmatrix}
=
\begin{bmatrix}
ae+bg & af+bh \\
ce+dg & cf+dh
\end{bmatrix}
$$
```

## Resources

- [KaTeX Documentation](https://katex.org/docs/supported.html)
- [LaTeX Math Symbols](https://www.overleaf.com/learn/latex/List_of_Greek_letters_and_math_symbols)
- [Math Rendering Guide](https://en.wikibooks.org/wiki/LaTeX/Mathematics)

---

**Related Documentation**:
- [Voice Chat System](Voice-Chat-System)
- [Document Processing](Document-Processing)
- [API Reference](API-Reference)
