---
marp: true
theme: product-theme
paginate: true
paginate-position: bottom-right
header: "Product Documentation — Marp Demo"
footer: "Contact: 23f2000311@ds.study.iitm.ac.in"
---

<!--
Custom theme definition
-->
<style>
section {
  font-family: "Segoe UI", sans-serif;
}

/* Custom pagination */
footer {
  font-size: 14px;
  opacity: 0.8;
}

/* Title styling */
h1 {
  color: #004aad;
  font-weight: 700;
  text-shadow: 1px 1px 2px #0003;
}

/* Custom theme background for regular slides */
section {
  background-color: #f8fafc;
}

/* Page number style */
section::after {
  content: attr(data-marpit-pagination) " / " attr(data-marpit-pagination-total);
  position: absolute;
  bottom: 12px;
  right: 20px;
  font-size: 14px;
  color: #444;
}
</style>

<!-- Custom Theme Registration -->
<style scoped>
:root {
  --color-background: #ffffff;
  --color-foreground: #1a1a1a;
  --color-primary: #004aad;
  --color-accent: #e2e8f0;
}
</style>

# Product Documentation  
### Using Marp for Technical Slides  
**Contact:** 23f2000311@ds.study.iitm.ac.in

---

# Overview

- Version-controlled documentation  
- Auto-convert to **HTML / PDF / PPTX**  
- Custom themes  
- Math, code, images  
- GitHub Pages hosting

---

<!-- Slide with background image -->
![bg](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=1350&q=80)

# Product Architecture Overview

System modules include:

- Authentication  
- API Gateway  
- Orchestration Layer  
- Storage Engine  

---

# Mathematical Complexity

Example algorithmic time complexity:

Inline version: \\( T(n) = 3n + \log n \\)

Block version:

$$
T(n) = 
\begin{cases}
O(n \log n), & \text{if using divide-and-conquer} \\\\
O(n), & \text{with linear-time preprocessing}
\end{cases}
$$

---

# Code Example

```python
def process_data(data):
    return [x**2 for x in data if x > 0]
