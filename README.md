# Global Happiness Intelligence System
## A Multi-Layered, Research-Oriented Tableau Analytics Framework (2015–2019)

### Abstract
This project presents an end-to-end analytical system built in Tableau, designed to investigate global happiness dynamics from 2015–2019 using structured drill-down exploration, factor decomposition, and correlation modeling.

Rather than functioning as a static dashboard, this work is structured as an interactive visual analytics framework that:
*   Performs distributional analysis
*   Enables hierarchical geographic drill-down
*   Decomposes composite indicators into interpretable components
*   Quantifies inter-factor relationships
*   Integrates behavioral search data (Google Trends)
*   Implements a parameter-driven decision-support engine

The system moves beyond visualization into statistical reasoning and analytical storytelling.

---

### 1. Research Motivation
Global happiness is often treated as a single scalar metric (Happiness Score). However, it is a composite construct influenced by multiple socio-economic and behavioral factors.

This project investigates:
*   Structural disparities in global well-being
*   Stability and volatility in rankings
*   Factor-level contribution heterogeneity
*   Correlation structure among drivers
*   Behavioral signals from search intent data
*   Prescriptive insights via recommendation logic

---

###  2. End-to-End Tableau Tech Stack
This project demonstrates advanced usage of Tableau across the full analytical lifecycle:

####  Data Engineering Layer
*   Multi-source data blending (World Happiness + Google Trends)
*   Data cleaning and restructuring
*   Calculated field construction
*   Derived variable engineering
*   Custom aggregation logic

#### 🔹 Analytical Modeling Layer
*   **Factor decomposition modeling:** `Score = Happiness Score – Dystopia Residual`
*   Contribution recalibration using scaling labels
*   Correlation matrix computation & Scatter plot matrix construction
*   Year-over-Year change analysis & Percentage growth calculations
*   Rank volatility analysis

#### 🔹 Visualization Engineering
*   Tableau Story Feature architecture
*   Multi-dashboard integration
*   Parameter-driven interactivity & Context-aware filtering
*   Cross-sheet actions & Dynamic Top-N logic
*   Reference lines & threshold modeling
*   Heatmap encoding & Geographic mapping (Choropleth)

#### 🔹 Decision Support System
*   Multi-criteria filtering logic
*   Threshold-based ranking
*   Dynamic recommendation engine
*   Real-time visualization updates

---

### 3. Data Abstraction (Formal Structure)
#### Dimensions
*   **Country:** ~150 entities
*   **Region:** 6 macro clusters
*   **Sub-region:** ~15 micro clusters
*   **Year:** 2015–2019
*   **Factor:** 6 primary drivers

#### Measures
*   Happiness Score / Rank
*   Dystopia Residual
*   Factor Contribution
*   Google Search Intensity (Behavioral Proxy)

#### Engineered Variables
To enable interpretability:
*   `Adjusted Score = Happiness Score − Dystopia Residual`
*   `Measurement = Label × Adjusted Score`

This enables decomposition of composite happiness into structured, comparable contributions.

---

###  4. Analytical Architecture (Coarse-to-Fine Framework)
The system follows a hierarchical exploration pipeline:
**Global → Region → Sub-Region → Country → Factor → Correlation**

This ensures:
*   Progressive detail exposure
*   Context preservation
*   Reduction of cognitive overload
*   Analytical traceability

---

###  5. Statistical & Analytical Depth
*   **A. Distribution Analysis:** Box plots used to study median shifts, dispersion, and outliers. Evaluates structural stability of global happiness across years.
*   **B. Geographic Pattern Recognition:** Choropleth mapping for spatial clustering detection and regional heterogeneity analysis.
*   **C. Rank Stability Modeling:** Year-over-Year delta computation and volatility analysis across ranking tiers.
*   **D. Factor Decomposition:** Part-to-whole stacked analysis. Comparative contribution modeling (Developed vs developing structural differentiation).
*   **E. Correlation Modeling:** Pearson correlation matrix. Heatmap encoding of strength & direction. Scatter matrix for pairwise linear validation. Identification of multicollinearity among Economy, Health, and Family.
*   **F. Behavioral Signal Integration:** Google Trends data used as an external proxy for emotional search behavior. Comparative trend overlay against happiness scores.

---

###  6. Visualization Theory & Encoding Strategy
| Analytical Goal | Encoding Strategy | Rationale |
| :--- | :--- | :--- |
| Distribution comparison | Box Plot | High scalability, summary statistics |
| Category comparison | Bar Length | Accurate magnitude comparison |
| Geographic insight | Choropleth | Spatial pattern recognition |
| Part-to-whole | Stacked Bar | Proportional contribution clarity |
| Correlation strength | Heatmap | Intensity encoding |
| Relational structure | Scatter Matrix | Linear validation |

**Design Principles:**
*   Position as primary encoding
*   Length over area for quantitative precision
*   Color for categorical separation
*   Minimal chartjunk
*   Hierarchical filtering logic

---

### 7. Prescriptive Analytics Layer (Recommendation Engine)
A dynamic travel recommendation module was built using:
*   **Input Parameters:** Current country, Minimum GDP, Minimum Trust, Minimum Happiness, Top-N selection.
*   **Logic:** Multi-criteria filtering, Ranked output generation, Real-time map highlighting, Distribution context overlay.

This transforms the dashboard into a decision-support system, bridging descriptive analytics with prescriptive insights.

---

### 8. Quick Lookup Dashboard
In addition to the story-based analytical framework, a fast-access dashboard was developed to enable rapid country selection, provide immediate factor breakdown, and compare countries without narrative navigation.

---

### 9. Key Findings
1.  Developed regions show structural stability in happiness scores.
2.  Economy, Health, and Social Support are strongly interlinked.
3.  Generosity exhibits weak structural correlation.
4.  Middle-tier countries experience greater rank volatility.
5.  Behavioral search trends partially align with happiness distribution.



---

### 10. Tools & Technologies
*   **Tableau Desktop:** Advanced Story & Dashboard Engineering
*   **Techniques:** Calculated Fields, Parameter Controls, Data Blending, Geographic Mapping, Correlation Modeling
*   **Data Sources:** Google Trends API, World Happiness Dataset (Kaggle)

### Author
**Aruni Saxena**
Data Visualization | Analytics | Statistical Modeling

### Feedback & Collaboration
> *This research is part of an academic exploration into data visualization and branding strategy. Feedback and collaboration are welcome.*