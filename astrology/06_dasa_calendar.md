# Dasa Calendar

The **Vimshottari Dasa** system is a traditional Vedic astrology timing framework based on a fixed 120-year planetary cycle. It uses the Moon's exact sidereal position at birth (calculated with the **Lahiri ayanamsa**) to determine your starting **Maha Dasa** (major period), the remaining balance at birth, and subsequent **Anthar Dasas** (sub-periods).

---

## 1. The 27 Nakshatras & Dasa Lords

![27 Nakshatras, Their Sidereal Longitude Ranges and Dasa Lords](images/nakshatra_and_dasa_connection.png)

A **Nakshatra** (lunar constellation) is one of 27 equal divisions of the $360^\circ$ sidereal zodiac:
$$\text{Span of 1 Nakshatra} = \frac{360^\circ}{27} = 13^\circ 20' \approx 13.3333^\circ \text{ (or } 800\text{ arcminutes)}$$

The 27 Nakshatras are ruled by 9 planets, with the same 9-planet sequence repeating three times ($27 \div 9 = 3$).

### Complete Reference Table

| No. | Nakshatra | Symbol / Meaning | Sidereal Longitude Range (Lahiri) | Dasa Lord |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Ashwini** | Horse, speed, new beginnings | $0^\circ 00' - 13^\circ 20'$ | Ketu |
| 2 | **Bharani** | Womb, transformation, responsibility | $13^\circ 20' - 26^\circ 40'$ | Venus |
| 3 | **Krittika** | Fire, purification, cutting away | $26^\circ 40' - 40^\circ 00'$ | Sun |
| 4 | **Rohini** | Growth, nourishment, creativity | $40^\circ 00' - 53^\circ 20'$ | Moon |
| 5 | **Mrigashira** | Deer's head, search, curiosity | $53^\circ 20' - 66^\circ 40'$ | Mars |
| 6 | **Ardra** | Tears, storm, change, renewal | $66^\circ 40' - 80^\circ 00'$ | Rahu |
| 7 | **Punarvasu** | Return, restoration, new opportunities | $80^\circ 00' - 93^\circ 20'$ | Jupiter |
| 8 | **Pushya** | Nourishment, support, spiritual growth | $93^\circ 20' - 106^\circ 40'$ | Saturn |
| 9 | **Ashlesha** | Serpent, deep intuition, hidden power | $106^\circ 40' - 120^\circ 00'$ | Mercury |
| 10 | **Magha** | Ancestry, authority, leadership | $120^\circ 00' - 133^\circ 20'$ | Ketu |
| 11 | **Purva Phalguni** | Comfort, pleasure, relationships | $133^\circ 20' - 146^\circ 40'$ | Venus |
| 12 | **Uttara Phalguni** | Commitment, partnership, stability | $146^\circ 40' - 160^\circ 00'$ | Sun |
| 13 | **Hasta** | Hand, skill, craftsmanship | $160^\circ 00' - 173^\circ 20'$ | Moon |
| 14 | **Chitra** | Jewel, creativity, design, distinction | $173^\circ 20' - 186^\circ 40'$ | Mars |
| 15 | **Swati** | Independent, flexible, like the wind | $186^\circ 40' - 200^\circ 00'$ | Rahu |
| 16 | **Vishakha** | Goal, determination, dual paths | $200^\circ 00' - 213^\circ 20'$ | Jupiter |
| 17 | **Anuradha** | Devotion, friendship, cooperation | $213^\circ 20' - 226^\circ 40'$ | Saturn |
| 18 | **Jyeshtha** | Protection, seniority, inner strength | $226^\circ 40' - 240^\circ 00'$ | Mercury |
| 19 | **Mula** | Roots, deep inquiry, transformation | $240^\circ 00' - 253^\circ 20'$ | Ketu |
| 20 | **Purva Ashadha** | Early victory, confidence, expansion | $253^\circ 20' - 266^\circ 40'$ | Venus |
| 21 | **Uttara Ashadha** | Final victory, lasting success | $266^\circ 40' - 280^\circ 00'$ | Sun |
| 22 | **Shravana** | Listening, learning, wisdom | $280^\circ 00' - 293^\circ 20'$ | Moon |
| 23 | **Dhanishta** | Drum, rhythm, wealth, community | $293^\circ 20' - 306^\circ 40'$ | Mars |
| 24 | **Shatabhisha** | Hundred healers, healing, secrecy | $306^\circ 40' - 320^\circ 00'$ | Rahu |
| 25 | **Purva Bhadrapada** | Fierce resolve, higher purpose | $320^\circ 00' - 333^\circ 20'$ | Jupiter |
| 26 | **Uttara Bhadrapada** | Depth, balance, inner stability | $333^\circ 20' - 346^\circ 40'$ | Saturn |
| 27 | **Revati** | Prosperity, completion, safe journey | $346^\circ 40' - 360^\circ 00'$ | Mercury |

### Vimshottari Dasa Lords and Durations (120-Year Cycle)

| Dasa Lord | Ketu | Venus | Sun | Moon | Mars | Rahu | Jupiter | Saturn | Mercury | Total |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Duration (Years)** | 7 | 20 | 6 | 10 | 7 | 18 | 16 | 19 | 17 | **120** |

---

## 2. From Birth Time to Birth Maha Dasa Balance

![From Birth Time to Vimshottari Dasa](images/birth_dasa_calculation.png)

### Example Walkthrough
* **Date & Time (local):** 1 Jan 2000, 6:00 PM
* **Place:** Colombo, Sri Lanka ($6.9271^\circ\text{ N}, 79.8612^\circ\text{ E}$)
* **Time Zone:** UTC +06:00 $\rightarrow$ **1 Jan 2000, 12:00 PM UTC**
* **Julian Day (JD):** `2451545.0` (standard J2000.0 reference epoch)

#### Step 1: Compute Sidereal Moon Position (Swiss Ephemeris)
```python
import swisseph as s

s.set_sid_mode(s.SIDM_LAHIRI)  # Lahiri ayanamsa
jd = 2451545.0

# Recommended: Directly retrieve the sidereal Moon longitude
lon_sidereal = s.calc_ut(
    jd, s.MOON, s.FLG_MOSEPH | s.FLG_SIDEREAL
)[0][0]
# Output: 199.470553°
```
*(Equivalently, the tropical mean longitude is $223.323775^\circ$ and the effective Lahiri correction is $23.853222^\circ$, giving $223.323775^\circ - 23.853222^\circ = 199.470553^\circ$.)*

#### Step 2: Identify Nakshatra and Pada
* **Moon (sidereal):** $199.470553^\circ$ (Libra $19.470553^\circ$)
* **Nakshatra:** **Swati** ($186.666667^\circ$ to $200.000000^\circ$)
* **Distance within Swati:** $199.470553^\circ - 186.666667^\circ = 12.803886^\circ$
* **Pada (quarter):** **Pada 4** ($10^\circ 00' - 13^\circ 20'$ within Swati)
* **Nakshatra Lord:** **Rahu** (18-year Maha Dasa)

#### Step 3: Calculate Remaining Balance at Birth
$$\text{Remaining Fraction} = \frac{200.000000^\circ - 199.470553^\circ}{13.333333^\circ} = \frac{0.529447^\circ}{13.333333^\circ} \approx 0.0397085$$

$$\text{Remaining Rahu Dasa} = 0.0397085 \times 18 \text{ years} \approx \mathbf{0.715\text{ years}} \text{ (}\approx 8.58\text{ months)}$$

* **Rahu Dasa Period:** 1 Jan 2000 – ~21 Aug 2000

---

## 3. Calculating Maha Dasa and Anthar Dasa

![How Vedic Astrology Calculates Maha Dasa and Anthar Dasa](images/dasa_calendar_calculation.png)

To find the exact **Maha Dasa** (PD1) and **Anthar Dasa** (PD2 / Bhukti) at any given age, follow these steps using the hypothetical example where the Moon is halfway ($400$ out of $800$ arcminutes) through **Rohini** (ruled by the Moon, 10 years):

### Step 1: Balance of Birth Dasa
$$\text{Elapsed in Moon Dasa} = \frac{400}{800} \times 10 = \mathbf{5\text{ years}}$$
$$\text{Remaining (Balance)} = 10 - 5 = \mathbf{5\text{ years}}$$

So the sequence from birth is: **Moon** (Age 0–5) $\rightarrow$ **Mars** (Age 5–12) $\rightarrow$ **Rahu** (Age 12–30) $\rightarrow \dots$

### Step 2: Find the Maha Dasa at a Given Age (e.g., Age 6)
Add the elapsed years at birth to the person's age:
$$5\text{ years (elapsed in Moon)} + 6\text{ years (age)} = 11\text{ years}$$
Since Moon Dasa lasts 10 years:
$$11 - 10 = \mathbf{1\text{ year into Mars Maha Dasa}}$$

### Step 3: Zoom into the Maha Dasa to Find the Anthar Dasa
Within any Maha Dasa, the 9 Anthar Dasas follow the same planetary order starting from the Maha Dasa lord. Each Anthar Dasa duration is calculated proportionally:
$$\text{Anthar Dasa Duration} = \frac{\text{Parent Dasa Years} \times \text{Sub-lord's Full Years}}{120}$$

#### Mars Maha Dasa (7 Years) — Anthar Dasa Sequence

| Order | Anthar Dasa | Calculation | Duration (Years) |
| :---: | :--- | :--- | :---: |
| 1 | **Mars / Mars** | $(7 \times 7) / 120$ | $0.4083$ ($\approx 4.90$ months) |
| 2 | **Mars / Rahu** | $(7 \times 18) / 120$ | $1.0500$ ($\approx 1$ year 18 days) |
| 3 | **Mars / Jupiter** | $(7 \times 16) / 120$ | $0.9333$ |
| 4 | **Mars / Saturn** | $(7 \times 19) / 120$ | $1.1083$ |
| 5 | **Mars / Mercury** | $(7 \times 17) / 120$ | $0.9917$ |
| 6 | **Mars / Ketu** | $(7 \times 7) / 120$ | $0.4083$ |
| 7 | **Mars / Venus** | $(7 \times 20) / 120$ | $1.1667$ |
| 8 | **Mars / Sun** | $(7 \times 6) / 120$ | $0.3500$ |
| 9 | **Mars / Moon** | $(7 \times 10) / 120$ | $0.5833$ |

At **1 year into Mars Maha Dasa**, the first sub-period (**Mars / Mars**, $0.4083$ years) has already finished, leaving:
$$1.0 - 0.4083 = \mathbf{0.5917\text{ years remaining inside Mars / Rahu}}$$

* **Result at Age 6:** **Mars Maha Dasa (PD1)** / **Rahu Anthar Dasa (PD2)**

---

## Key Notes
* **Deeper Sub-periods:** The exact same proportional formula repeats to calculate deeper sub-periods (PD3, PD4, ..., up to PD8).
* **Calendar Conventions:** Exact calendar start/end dates depend on the year-length convention used (e.g., Raman = $360$ days/year, KP = $365.2564$ days/year).
* **Context:** Vedic astrology and the Vimshottari Dasa system are traditional knowledge systems, not scientifically validated methods of prediction.