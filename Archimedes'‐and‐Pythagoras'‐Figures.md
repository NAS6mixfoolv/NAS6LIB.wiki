# Archimedes' and Pythagoras' Figures

![Fig 1](https://raw.githubusercontent.com/NAS6mixfoolv/NAS6LIB/main/img/ark000.png)

The arc $\pi/2$ is a geometric representation showing $\sqrt{2} < \pi/2 < 2$, and it serves as the foundation for all mathematics and physics.

![Fig 2](https://raw.githubusercontent.com/NAS6mixfoolv/NAS6LIB/main/img/ark001.png)

This arc $\pi/2$ geometrically illustrates:
Hypotenuse $\sqrt{2} <$ Red line $1.5307 <$ Blue line $\pi/2 \approx 1.5708 <$ Two sides $2$.

### ■ Convergence List to $\pi/2$ (Target: 1.5708)

$a_n = \sqrt{2 + a_{n-1}}$

| n | Side Length | Number of Sides Used | Total Approximate Length | Error Rate (%) |
|---|---|---|---|---|
| 4 | 1.4142135624 | 1 | 1.4142135624 | -9.9684 |
| 8 | 0.7653668647 | 2 | 1.5307337295 | -2.5505 |
| 16 | 0.3901806440 | 4 | 1.5607225761 | -0.6413 |
| 32 | 0.1960342807 | 8 | 1.5682742453 | -0.1606 |
| 64 | 0.0981353487 | 16 | 1.5701655785 | -0.0402 |
| 128 | 0.0490824570 | 32 | 1.5706386255 | -0.0100 |

---

### [Column] Archimedes' Polygonal Approximation
The beauty of expressing $\pi$ using only the first quadrant  

To calculate $\pi$, Archimedes devised a method of approximating the circumference by inscribing regular polygons within a circle. This method remains famous today as "Archimedes' polygonal approximation."

What is particularly beautiful is that one can grasp the essence of $\pi$ almost perfectly by considering only the first quadrant ($90^\circ$ arc) of a unit circle. The remaining parts can simply be replicated through symmetry.

#### 1. Fundamental Inequality (Archimedes' and Pythagoras' Figures)
![Fig 1](https://raw.githubusercontent.com/NAS6mixfoolv/NAS6LIB/main/img/ark000.png)
Comparing the hypotenuse of a unit square (length $\sqrt{2}$) with a unit circle arc (length $\pi/2$):

$$\sqrt{2} < \pi/2 < 2$$

This simple geometric figure serves as the starting point for all polygonal approximation.

#### 2. Side Length of a Regular Polygon (Nested $\sqrt{ }$ Expression)

The side length of a regular $2^n$-gon can be expressed in a beautiful recursive form:

* $a_2 = \sqrt{2}$
* $a_n = \sqrt{2 + a_{n-1}}$
* Side length $s_n = \sqrt{2 - a_{n-1}}$
* $s_n = 2\sin\left(\frac{\pi}{n}\right)$

**For a regular hexadecagon (16-gon)**:

$$s_{16} = \sqrt{2 - \sqrt{2 + \sqrt{2 + \sqrt{2 + \sqrt{2}}}}}$$

This form is aesthetically pleasing, and as the nesting deepens, it approaches the circle.

#### 3. Comparison of Approximation Accuracy (Approximating $\pi/2$ in the First Quadrant)

| Polygon | Side Length | Number of Sides Used | Total Length | Error Rate |
| :--- | :--- | :--- | :--- | :--- |
| 4-gon | 1.4142135624 | 1 | 1.41421 | -9.97% |
| 8-gon | 0.7653668647 | 2 | 1.53073 | -2.55% |
| 16-gon | 0.3901806440 | 4 | 1.56072 | -0.64% |
| 32-gon | 0.1960342807 | 8 | 1.56827 | -0.16% |
| 64-gon | 0.0981353487 | 16 | 1.57017 | -0.040% |
| 128-gon | 0.0490824570 | 32 | 1.57064 | -0.010% |

(True value of $\pi/2 \approx 1.57079632679$)

By the 128-gon, the accuracy already reaches an impressive 0.01%.

---

### A Philosophical Note

The fact that $\pi$ can be approximated with such precision using only the first quadrant symbolizes the efficiency and beauty of the universe's design.

> "If you create one perfect archetype, the world is completed through symmetry."
> Perhaps the idea that the Creator needed only '7 days of a quarter-moon' to design the world is not as absurd as it sounds.

---

```javascript
// Entry function called upon page load or by button click
function enter(){
  // Calculate automatically until underflow limit
  var result = calcpi();
  
  var elm = document.getElementById('SVAL');
  elm.value = result;
}

function calcpi() {
    let n = 4;
    let edges = 1;
    let an = 0.0;
    let pi = Math.sqrt(2 - an) * edges;
    let bpi;

    for (let step = 1; step < 100; step++) {
        bpi = pi;
        
        n *= 2;
        edges *= 2;
        
        an = Math.sqrt(2 + an);           // Calculate next an
        const sn = Math.sqrt(2 - an);     // New side length
        pi = sn * edges;

        // Detection of change (absolute or relative difference)
        if (Math.abs(pi - bpi) < 1e-15 || pi === bpi) {
            return `Limit reached! Step:${step} (Regular ${n.toLocaleString()}-gon) 
                / π/2 ≒ ${bpi.toFixed(16)} 
                (Error = ${(Math.abs(bpi - Math.PI/2) * 1000000).toFixed(2)} × 10^-6)`;
        }
    }
    return pi.toString();
}
```
  
Calculation Results:  
Limit reached! Step:19 (Regular 2,097,152-gon) / π/2 ≒ 1.5707982768524098 (Error = 1.95 × 10^-6)  
  
![図3](https://raw.githubusercontent.com/NAS6mixfoolv/NAS6LIB/main/img/ark007.png)
  

### Archimedes' and Pythagoras' Figures

1. Draw a unit square with side length 1 in the first quadrant.
2. Draw a hypotenuse $\sqrt{2}$ from $(1,0)$ to $(0,1)$.
3. Draw an arc of radius 1 centered at the origin along the hypotenuse.

**Conclusions from this geometry:**
* Comparing arc $\pi/2$ and hypotenuse $\sqrt{2}$: $\sqrt{2} < \pi/2$
* Comparing arc $\pi/2$ and the two legs $(1,0), (1,1), (0,1)$: $\pi/2 < 2$

**Polygonal approximation algorithm:**
* Initial settings: `let n = 4;`, `let edges = 1;`, `let an = 0.0;`
* Loop: `n *= 2;`, `edges *= 2;`, `an = Math.sqrt(2 + an);`, `sn = Math.sqrt(2 - an);`, `pi = sn * edges;`

(True value $\pi/2 \approx 1.57079632679$)

To summarize, this feels like the "endgame content" of polygonal approximations for pi.

![Fig 1](https://raw.githubusercontent.com/NAS6mixfoolv/NAS6LIB/main/img/ark000.png)
![Fig 2](https://raw.githubusercontent.com/NAS6mixfoolv/NAS6LIB/main/img/ark001.png)

According to Gemini, this study follows this lineage:
* Teacher 1: Archimedes
* Teacher 2: Pythagoras
* Senior 1: Ludolph van Ceulen (16th-17th century mathematician)
* Senior 2: François Viète (16th century mathematician)

I merely copied Archimedes and Pythagoras and couldn't add anything of my own.

---

[Back to Table of Contents](Home#Table-of-Contents)  
[Back to NAS6LIB Repository [External Link]](https://github.com/NAS6mixfoolv/NAS6LIB/)