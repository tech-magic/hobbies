# Understanding Julian Day

**Julian Day (JD)** is a continuous count of days used in astronomy (such as by the Swiss Ephemeris) and Vedic astrology to locate the exact position of planets, such as the Moon, at any given moment.

* **Starting Point:** $\text{JD } 0 = \text{1 Jan 4713 BCE}$ (at 12:00 noon UTC).
* **Purpose:** It avoids calendar complications like varying month lengths and leap years by providing a single, continuous day number.

---

## Standard Gregorian Julian Day Formula

For a Gregorian date (after 15 October 1582), the Julian Day is calculated using the following formula:

$$\text{JD} = \lfloor 365.25 \times (Y + 4716) \rfloor + \lfloor 30.6001 \times (M + 1) \rfloor + D + B - 1524.5 + \left(\frac{UT}{24}\right)$$

Where:
* **$Y$** = Year (if the month is January or February, use $Y - 1$)
* **$M$** = Month (if the month is January or February, use $M + 12$, i.e., month 13 or 14)
* **$D$** = Day of the month
* **$A$** = $\lfloor Y / 100 \rfloor$
* **$B$** = $2 - A + \lfloor A / 4 \rfloor$ (Gregorian calendar correction)
* **$UT$** = Time in decimal hours (UTC)

---

## Example 1: Standard Calculation (J2000.0 Reference)

![How to Calculate the Julian Day](images/julian_day_example_1.png)

### 1. Inputs
* **Date:** 1 January 2000
* **Local Time:** 6:00 PM
* **Location:** Colombo, Sri Lanka ($6.9271^\circ\text{ N}, 79.8612^\circ\text{ E}$)
* **Time Zone (historical):** UTC +06:00

### 2. Convert Local Time to UTC
$$\text{UTC time} = \text{6:00 PM} - 6\text{ hours} = \text{12:00 PM (noon)}$$

### 3. Plug in the Numbers
* $Y = 2000, M = 1, D = 1$
* $A = \lfloor 2000 / 100 \rfloor = 20$
* $B = 2 - 20 + \lfloor 20 / 4 \rfloor = 2 - 20 + 5 = -13$
* $UT = 12.0 \implies \frac{UT}{24} = 0.5$

$$\text{JD} = \lfloor 365.25 \times (2000 + 4716) \rfloor + \lfloor 30.6001 \times (1 + 1) \rfloor + 1 - 13 - 1524.5 + 0.5$$
$$\text{JD} = 2,452,209 + 61 + 1 - 13 - 1524.5 + 0.5 = \mathbf{2451545.0}$$

> **Note:** $\text{JD } 2451545.0$ at 12:00 PM UTC on 1 January 2000 is the well-known **J2000.0** reference epoch used in astronomy and supported by the Swiss Ephemeris.

---

## Example 2: Calculating with Fractional Decimals

![Calculating the Julian Day with Fractional Decimals](images/julian_day_example_2.png)

### 1. Inputs
* **Date:** 18 April 1985
* **Local Time:** 22:51 (10:51 PM)
* **Location:** Colombo, Sri Lanka
* **Time Zone (historical):** UTC +05:30

### 2. Convert Local Time to UTC & Decimal Hours
* **UTC Time:** $22:51 - 5\text{ hours } 30\text{ minutes} = 17:21$ (18 April 1985)
* **Decimal Hours ($UT$):** $17 + \frac{21}{60} = 17 + 0.35 = 17.35\text{ hours}$
* **Fractional Day (from midnight):** $\frac{UT}{24} = \frac{17.35}{24} = 0.722916667$

### 3. Plug in the Numbers
* $Y = 1985, M = 4, D = 18$ *(April, so no Jan/Feb adjustment needed)*
* $A = \lfloor 1985 / 100 \rfloor = 19$
* $B = 2 - 19 + \lfloor 19 / 4 \rfloor = 2 - 19 + 4 = -13$
* $\lfloor 365.25 \times (1985 + 4716) \rfloor = \lfloor 2447540.25 \rfloor = 2447540$
* $\lfloor 30.6001 \times (4 + 1) \rfloor = \lfloor 153.0005 \rfloor = 153$

$$\text{JD} = 2447540 + 153 + 18 - 13 - 1524.5 + 0.722916667$$
$$\text{JD} = 2446173.5 + 0.722916667 = \mathbf{2446174.222916667}$$

### 4. Understanding the Fractional Part
* The **integer part** (`2446174`) counts whole days.
* The **fractional part** (`0.222916667`) represents the portion of the day **after noon**:
  * $\text{Time since noon} = 5\text{ hours } 21\text{ minutes} = 5 + \frac{21}{60} = 5.35\text{ hours}$
  * $\text{Fraction of day} = \frac{5.35}{24} = 0.222916667$

| Time (UTC) | Description | Julian Day (JD) |
| :--- | :--- | :--- |
| 00:00 (18 Apr) | Midnight | `2446173.5` |
| 12:00 (18 Apr) | Noon | `2446174.0` |
| **17:21 (18 Apr)** | **Example Time** | **`2446174.222916667`** |
| 00:00 (19 Apr) | Next Midnight | `2446174.5` |

---

## Verifying with Swiss Ephemeris (Python)

You can verify the calculation programmatically using the `pyswisseph` library:

```python
import swisseph as swe

# 18 Apr 1985, 17:21 UTC = 17.35 hours
jd = swe.julday(1985, 4, 18, 17.35, swe.GREG_CAL)
print(f"JD = {jd:.9f}")
```

**Output:**
```text
JD = 2446174.222916667
```

---

## Key Takeaways
1. **Unique Day Number:** Julian Day gives a continuous, unambiguous number for any moment in time.
2. **Always Use UTC:** Convert local birth/event time to UTC using the correct historical time zone for the location.
3. **Standard Formula or Library:** Use the Gregorian formula above, or a library like Swiss Ephemeris (which uses UTC as a close approximation to UT1).
4. **Astrological Applications:** This JD is used in Vedic astrology to calculate the Moon's position, apply the Lahiri ayanamsa, and derive the Vimshottari Dasa.