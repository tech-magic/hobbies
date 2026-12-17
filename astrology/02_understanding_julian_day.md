# Understanding Julian Day

**Julian Day (JD)** is a continuous count of days used in astronomy (such as by the Swiss Ephemeris) and Vedic astrology to locate the exact position of planets, such as the Moon, at any given moment.

* **Starting Point:** $\text{JD } 0 = \text{1 Jan 4713 BCE}$ (at 12:00 noon UTC).
* **Purpose:** It avoids calendar complications like varying month lengths and leap years by providing a single, continuous day number.

---

## Standard Gregorian (i.e., modern day-to-day Calendar) to Julian Day Formula

For a Gregorian date (after 15 October 1582, the first day of the present Gregorian Calendar), the Julian Day is calculated using the following formula:

$$\text{JD} = \lfloor 365.25 \times (Y + 4716) \rfloor + \lfloor 30.6001 \times (M + 1) \rfloor + D + B - 1524.5 + \left(\frac{UT}{24}\right)$$

Where:
* **$Y$** = Year (if the month is January or February, use $Y - 1$)
* **$M$** = Month (if the month is January or February, use $M + 12$, i.e., month 13 or 14)
* **$D$** = Day of the month
* **$A$** = $\lfloor Y / 100 \rfloor$
* **$B$** = $2 - A + \lfloor A / 4 \rfloor$ (Gregorian calendar correction)
* **$UT$** = Time in decimal hours (UTC)

---

## Example 1

![How to Calculate the Julian Day](images/julian_day_example_1.png)

---

## Example 2

![Calculating the Julian Day with Fractional Decimals](images/julian_day_example_2.png)

---

## Key Takeaways
1. **Unique Day Number:** Julian Day gives a continuous, unambiguous number for any moment in time.
2. **Always Use UTC:** Convert local birth/event time to UTC using the correct historical time zone for the location.
3. **Standard Formula or Library:** Use the Gregorian formula above, or a library like Swiss Ephemeris (which uses UTC as a close approximation to UT1).
4. **Astrological Applications:** This JD is used in Vedic astrology to calculate the Moon's position, apply the Lahiri ayanamsa, and derive the Vimshottari Dasa.