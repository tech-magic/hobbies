# Birth Chart (D1) and Vargas(D2, D9, D10, ..., D64)

This guide explains how a Vedic **Birth Chart (D1 / Rāśi)** is created from birth data using the **Swiss Ephemeris** and the **Lahiri (sidereal) ayanamsa**, and how divisional charts (**Vargas**)—starting with the **D2 (Hora)** chart—are derived from those same planetary positions.

![How a Vedic Birth Chart (D1) is Created](images/birth_chart_calculation.png)

---

## Part 1: The Vedic Birth Chart (D1 / Rāśi)

### 1. Core Concepts

* **What is the D1 Chart?** A map of where the planets were in the zodiac at the exact moment and place of birth, using the **sidereal (Vedic) zodiac**. It serves as the foundation for all other Vargas (`D2`, `D9`, `D10`, `D64`, etc.).
* **Tropical vs. Sidereal (Ayanamsa):** The tropical zodiac uses the vernal equinox as its zero point. The sidereal zodiac shifts the tropical position back by the **Lahiri ayanamsa** ($\approx 23.65^\circ$ for the example date).
* **Why Location and Time Matter:**
  * Your **birth location** (latitude & longitude) sets your local horizon.
  * Your **birth time** determines which zodiac sign is rising on the eastern horizon (the **Ascendant** or **Lagna**).

### 2. Key Formulas

The $360^\circ$ zodiac is divided into 12 equal signs of $30^\circ$ each (`0 = Aries`, `1 = Taurus`, ..., `11 = Pisces`):

* **Sign Index:**
  $$\text{Sign Index} = \left\lfloor \frac{\text{longitude}}{30^\circ} \right\rfloor$$
* **Degree within Sign:**
  $$\text{Degree} = \text{longitude} \bmod 30^\circ$$
* **Whole-Sign Houses:** The entire rising sign (Ascendant) is House 1, the next sign is House 2, and so on:
  $$\text{House} = \big((\text{sign\_index} - \text{asc\_sign}) \bmod 12\big) + 1$$

### 3. Step-by-Step Workflow (with Swiss Ephemeris)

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

### 4. Example D1 Chart Summary (Whole Sign Houses)

| House | Sign ($30^\circ$ Span) | Planets in House |
| :--- | :--- | :--- |
| **1** | Sagittarius ($240^\circ$–$270^\circ$) | Ascendant (Lagna) |
| **2** | Capricorn ($270^\circ$–$300^\circ$) | Jupiter |
| **3** | Aquarius ($300^\circ$–$330^\circ$) | – |
| **4** | Pisces ($330^\circ$–$360^\circ$) | Moon, Mercury, Venus (R) |
| **5** | Aries ($0^\circ$–$30^\circ$) | Sun, Rahu |
| **6** | Taurus ($30^\circ$–$60^\circ$) | Mars |
| **7** | Gemini ($60^\circ$–$90^\circ$) | – |
| **8** | Cancer ($90^\circ$–$120^\circ$) | – |
| **9** | Leo ($120^\circ$–$150^\circ$) | – |
| **10** | Virgo ($150^\circ$–$180^\circ$) | – |
| **11** | Libra ($180^\circ$–$210^\circ$) | Saturn (R), Ketu |
| **12** | Scorpio ($210^\circ$–$240^\circ$) | – |

---

## Part 2: Divisional Charts — D2 (Hora)

![How to Create a D2 (Hora) Chart in Vedic Astrology](images/d2_chart_calculation.png)

### 1. What is the D2 (Hora) Chart?

The **D2 (Hora)** chart is a divisional chart (Varga) that splits each $30^\circ$ zodiac sign into two equal parts of $15^\circ$ each. It is used to analyze:

* Wealth and financial resources
* Earning capacity and cash flow
* Quality and stability of assets
* Relationship with wealth and values

It uses the exact same planetary longitudes calculated in D1 (with Lahiri ayanamsa) and re-maps each planet into either **Leo (Sun's Hora)** or **Cancer (Moon's Hora)**.

### 2. The Hora Mapping Rule

| Sign Type | Degree Within Sign | D2 Sign (Hora) |
| :--- | :--- | :--- |
| **Odd Signs** (1, 3, 5, 7, 9, 11)<br>Aries, Gemini, Leo, Libra, Sagittarius, Aquarius | $0^\circ$–$15^\circ$ | **Leo** (Sun's Hora) |
| | $15^\circ$–$30^\circ$ | **Cancer** (Moon's Hora) |
| **Even Signs** (2, 4, 6, 8, 10, 12)<br>Taurus, Cancer, Virgo, Scorpio, Capricorn, Pisces | $0^\circ$–$15^\circ$ | **Cancer** (Moon's Hora) |
| | $15^\circ$–$30^\circ$ | **Leo** (Sun's Hora) |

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