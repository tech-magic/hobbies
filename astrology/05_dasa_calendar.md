# Dasa Calendar

The **Vimshottari Dasa** system is a traditional Vedic astrology timing framework based on a fixed 120-year planetary cycle. It uses the Moon's exact sidereal position at birth (calculated with the **Lahiri ayanamsa**) to determine your starting **Maha Dasa** (major period), the remaining balance at birth, and subsequent **Anthar Dasas** (sub-periods).

---

## 1. The 27 Nakshatras & Dasa Lords

A **Nakshatra** (lunar constellation) is one of 27 equal divisions of the $360^\circ$ sidereal zodiac:
$$\text{Span of 1 Nakshatra} = \frac{360^\circ}{27} = 13^\circ 20' \approx 13.3333^\circ \text{ (or } 800\text{ arcminutes)}$$

The 27 Nakshatras are ruled by 9 planets, with the same 9-planet sequence repeating three times ($27 \div 9 = 3$).

![27 Nakshatras, Their Sidereal Longitude Ranges and Dasa Lords](images/nakshatra_and_dasa_connection.png)

---

## 2. From Birth Time to Birth Maha Dasa Balance

> **Example Walkthrough:**
* **Date & Time (local):** 1 Jan 2000, 6:00 PM
* **Place:** Colombo, Sri Lanka ($6.9271^\circ\text{ N}, 79.8612^\circ\text{ E}$)
* **Time Zone:** UTC +06:00 (based on TimeZone used in Sri Lanka during Jan 2000) $\rightarrow$ **1 Jan 2000, 12:00 PM UTC**
* **Julian Day (JD):** `2451545.0` (standard J2000.0 reference epoch)

> **Computing Sidereal Moon Position (Swiss Ephemeris)**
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
*(The tropical mean longitude is $223.323775^\circ$ and the effective Lahiri correction is $23.853222^\circ$, giving $223.323775^\circ - 23.853222^\circ = 199.470553^\circ$.)*

![From Birth Time to Vimshottari Dasa](images/birth_dasa_calculation.png)

---

## 3. Calculating Maha Dasa and Anthar Dasa

> To find the exact **Maha Dasa** (PD1) and **Anthar Dasa** (PD2 / Bhukti) at any given age, follow these steps using the below hypothetical example where the Moon is halfway ($400$ out of $800$ arcminutes) through **Rohini** (ruled by the Moon, 10 years):

![How Vedic Astrology Calculates Maha Dasa and Anthar Dasa](images/dasa_calendar_calculation.png)

---

## Key Notes
* **Deeper Sub-periods:** The exact same proportional formula repeats to calculate deeper sub-periods (PD3, PD4, ..., up to PD8).
* **Calendar Conventions:** Exact calendar start/end dates depend on the year-length convention used (e.g., Raman = $360$ days/year, KP = $365.2564$ days/year).
* **Context:** Vedic astrology and the Vimshottari Dasa system are traditional knowledge systems, not scientifically validated methods of prediction.