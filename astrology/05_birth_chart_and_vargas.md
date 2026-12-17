# Birth Chart (D1) and Vargas(D2, D9, D10, ..., D64)

This guide explains how a Vedic **Birth Chart (D1 / Rāśi)** is created from birth data using the **Swiss Ephemeris** and the **Lahiri (sidereal) ayanamsa**, and how divisional charts (**Vargas**)—starting with the **D2 (Hora)** chart—are derived from those same planetary positions.

#### **Core Concepts**

* **What is the D1 Chart?** A map of where the planets were in the zodiac at the exact moment and place of birth, using the **sidereal (Vedic) zodiac**. It serves as the foundation for all other Vargas (`D2`, `D9`, `D10`, `D64`, etc.).
* **Tropical vs. Sidereal (Ayanamsa):** The tropical zodiac uses the vernal equinox as its zero point. The sidereal zodiac shifts the tropical position back by the **Lahiri ayanamsa** ($\approx 23.65^\circ$ for the example date).
* **Why Location and Time Matter:**
  * Your **birth location** (latitude & longitude) sets your local horizon.
  * Your **birth time** determines which zodiac sign is rising on the eastern horizon (the **Ascendant** or **Lagna**).

> **Key Formulas**

The $360^\circ$ zodiac is divided into 12 equal signs of $30^\circ$ each (`0 = Aries`, `1 = Taurus`, ..., `11 = Pisces`):

* **Sign Index:**
  $$\text{Sign Index} = \left\lfloor \frac{\text{longitude}}{30^\circ} \right\rfloor$$
* **Degree within Sign:**
  $$\text{Degree} = \text{longitude} \bmod 30^\circ$$
* **Whole-Sign Houses:** The entire rising sign (Ascendant) is House 1, the next sign is House 2, and so on:
  $$\text{House} = \big((\text{sign\_index} - \text{asc\_sign\_index}) \bmod 12\big) + 1$$

![How a Vedic Birth Chart (D1) is Created](images/birth_chart_calculation.png)

#### Step-by-Step Workflow (with Swiss Ephemeris)

Using the example birth details: **18 April 1985, 22:51 (local time), Colombo, Sri Lanka** ($6.9271^\circ\text{ N}, 79.8612^\circ\text{ E}$, UTC +05:30).

1. **Convert to UTC:**
   $$22:51 \text{ (UTC+05:30)} \rightarrow 17:21 \text{ UTC}$$
   $$\text{Fractional hour} = 17 + \frac{21}{60} = 17.35$$
2. **Compute Julian Day (JD):**
   ```python
   import swisseph as swe

   jd = swe.julday(1985, 4, 18, 17.35)
   # Result: 2446174.222916667
   ```
3. **Set Vedic (Sidereal) Mode:**
   ```python
   swe.set_ephe_path('.')
   swe.set_sid_mode(swe.SIDM_LAHIRI)
   ```
4. **Calculate Ascendant (Lagna):**
   ```python
   cusps, ascmc = swe.houses_ex(jd, lat, lon, b'W', swe.FLG_SIDEREAL)
   # ascmc[0] = 249.8971° -> Sagittarius 9.8971° (sign index = 8)
   ```
5. **Calculate Planet Positions (e.g., Venus):**
   ```python
   r = swe.calc_ut(
       jd,
       swe.VENUS,
       swe.FLG_SWIEPH | swe.FLG_SIDEREAL | swe.FLG_SPEED,
   )
   # Longitude = 343.1451° -> Pisces 13.1451° (sign index = 11)
   # Speed = -0.2531°/day -> Retrograde
   ```
6. **Assign Houses (Whole Sign):**
   For Venus: $((11 - 8) \bmod 12) + 1 = \mathbf{4^{\text{th}} \text{ house}}$.

---

## Divisional Charts — D2 (Hora)

The **D2 (Hora)** chart is a divisional chart (Varga) that splits each $30^\circ$ zodiac sign into two equal parts of $15^\circ$ each. It is used to analyze:

* Wealth and financial resources
* Earning capacity and cash flow
* Quality and stability of assets
* Relationship with wealth and values

It uses the exact same planetary longitudes calculated in D1 (with Lahiri ayanamsa) and re-maps each planet into either **Leo (Sun's Hora)** or **Cancer (Moon's Hora)**.

![How to Create a D2 (Hora) Chart in Vedic Astrology](images/d2_chart_calculation.png)

### 3. Calculating the D2 Ascendant (Hora Lagna)

Apply the same Hora rule to the D1 Ascendant:

* **D1 Ascendant:** Sagittarius $9.897^\circ$
* Sagittarius is an **odd sign**, and $9.897^\circ$ falls in $0^\circ$–$15^\circ$.
* Therefore, **D2 Ascendant = Leo**.

### 4. Key Takeaways

1. **Foundation:** All Vargas (`D2`, `D9`, `D10`, ..., `D64`) are derived from the same sidereal planetary longitudes computed for the D1 chart.
2. **D2 Split:** Each $30^\circ$ sign is split into two $15^\circ$ halves and mapped to either Leo or Cancer.
3. **Ascendant Rule:** The D2 Ascendant is found by applying the exact same Hora mapping rule to the D1 Ascendant.
4. **Holistic Interpretation:** Interpret D2 alongside D1 and other Vargas (such as D9 and D10) for a complete picture.
5. **Context:** Vedic astrology is a traditional framework for self-understanding, not a scientifically validated method of prediction.