# Configuring the Swiss Ephemeris Library

## API Documentation

The API Documentation for the Swiss Ephemeris library is available at;
https://www.astro.com/swisseph/swephprg.htm  
   *(Programming Interface to the Swiss Ephemeris)*

e.g.
Suppose you want to explore more about the usage of `swe_houses()` function:

1. Open the Swiss Ephemeris API Documentation:  
   https://www.astro.com/swisseph/swephprg.htm  
   *(Programming Interface to the Swiss Ephemeris)*

2. Navigate to: **House cusp calculation → 15.2 swe_houses()**

## Ephemeris Data Files - Local Setup

1. Download swiss ephemeris data files from the `master` branch of the public `aloistr/swisseph` GitHub repository at:
   - https://github.com/aloistr/swisseph/tree/master/ephe

2. Follow the instructions at https://www.astro.com/swisseph/swedownload_e.htm for;
   - Arranging all downloaded **ephemeris data files** to a local folder in your PC.
   - Using the `set_ephe_path()` function to **point** your **local folder (with ephemeris data files)** to be used during executing the python-based swiss ephemeris program.

## Sidereal Mode Configuration

If you prefer a sidereal mode (i.e., ayanāṃśa) other than the **default Fagan/Bradley ayanāṃśa**, set it explicitly using `set_sid_mode()`.

Reference guide:  
https://github.com/astrorigin/pyswisseph/blob/master/docs/programmers_manual/sidereal_mode.rst


## Example

```python

"""
This example shows how to use the Swiss Ephemeris library (swisseph)
to calculate astrological values such as:
- The Ascendant (Lagna)
- A planet’s longitude, speed, retrograde status
- Whole-sign house placement

The goal is to show the logic in a simple, beginner-friendly way.
"""

# ---------------------------------------------------------------
#              IMPORTING REQUIRED PYTHON MODULES
# ---------------------------------------------------------------

from datetime import datetime      # Helps us work with dates and times
from zoneinfo import ZoneInfo      # Helps convert local time → UTC
import math                        # Needed for floor() and other math tools
import swisseph as swe             # Swiss Ephemeris library (main astrology engine)


# ---------------------------------------------------------------
#              BASIC CONFIGURATION FOR EPHEMERIS
# ---------------------------------------------------------------

# Tell Swiss Ephemeris where to look for the ephemeris data files.
# (Here we assume the data files are in the SAME directory as the script.)
swe.set_ephe_path('.')

# Set the "Ayanamsa" used for Vedic astrology.
# LAHIRI ayanamsa is the most commonly used one.
swe.set_sid_mode(swe.SIDM_LAHIRI)


# ---------------------------------------------------------------
#         UTILITY FUNCTIONS FOR WHOLE SIGN HOUSE SYSTEM
# ---------------------------------------------------------------

def norm360(x):
    """
    Ensure any angle stays within 0 to 360 degrees.

    Example:
    - 370 → 10 degrees
    - -10 → 350 degrees
    """
    return float(x) % 360.0


def sign_index(deg):
    """
    Convert a planet’s longitude (0–360 degrees) into a zodiac sign number.

    Each zodiac sign spans 30 degrees.
    So:
       0–29.999 → Aries (index 0)
      30–59.999 → Taurus (index 1)
      ...
     330–359.999 → Pisces (index 11)

    Returns an integer from 0 to 11.
    """
    return int(math.floor(norm360(deg) / 30.0))


def whole_sign_house(pl_lon, asc_sign):
    """
    Determine the whole-sign house number of a planet.

    In whole-sign astrology:
    - The ENTIRE sign rising on the Ascendant becomes House 1.
    - The next sign becomes House 2, and so on.

    This function returns a value from 1 to 12.
    """
    return ((sign_index(pl_lon) - asc_sign) % 12) + 1


# ---------------------------------------------------------------
#       STEP 1: PROVIDE BIRTH DATE, TIME, AND LOCATION
# ---------------------------------------------------------------

# Example date: 18 April 1985
year = 1985
month = 4
day = 18

# Example time: 10:51pm *LOCAL TIME*
tz_name = 'Asia/Colombo'  # The local timezone of the birth location
hour = 22                 # 10pm = 22 hours in 24h format
minute = 51

# Location coordinates for Colombo, Sri Lanka
lat = 6.9271     # Latitude  (North–South)
lon = 79.8612    # Longitude (East–West)


# ---------------------------------------------------------------
#     STEP 2: CONVERT LOCAL TIME → UTC (Universal Time)
# ---------------------------------------------------------------

# Create a datetime object with the local timezone included
tz = ZoneInfo(tz_name)
local_dt = datetime(year, month, day, hour, minute, tzinfo=tz)

# Convert the local time to UTC
utc_dt = local_dt.astimezone(ZoneInfo('UTC'))

# Swiss Ephemeris needs the fractional hour in UTC
ut_hour = (
    utc_dt.hour +
    utc_dt.minute / 60.0 +
    utc_dt.second / 3600.0
)


# ---------------------------------------------------------------
#     STEP 3: CONVERT UTC DATE + TIME → JULIAN DAY NUMBER
# ---------------------------------------------------------------

# Julian Day is a continuous count of days from 4713 BCE.
# Swiss Ephemeris uses it as the base input for all calculations.
jd = swe.julday(utc_dt.year, utc_dt.month, utc_dt.day, ut_hour)


# ---------------------------------------------------------------
#     STEP 4: COMPUTE ASCENDANT (LAGNA) USING SWE.HOUSES()
# ---------------------------------------------------------------

try:
    # swe.houses() returns:
    # - cusps[]: all house cusps (Placidus by default, unused here)
    # - ascmc[]: Ascendant, MC, and other key angles
    cusps, ascmc = swe.houses(jd, lat, lon)

except Exception:
    raise ValueError("Could not retrieve ascendant degrees")

# Ascendant degree value (0–360 degrees)
asc_deg = ascmc[0]

# Convert Ascendant degree → zodiac sign index (0–11)
asc_sign_idx = sign_index(asc_deg)


# ---------------------------------------------------------------
#     STEP 5: FIND PLANETARY POSITION — EXAMPLE: VENUS
# ---------------------------------------------------------------

planets = {}

try:
    # swe.calc_ut(jd, planet) returns a list where:
    #   r[0][0] = longitude
    #   r[0][3] = speed
    r = swe.calc_ut(jd, swe.VENUS)

    # Make sure longitude is normalized to 0–360
    lon_p = norm360(r[0][0])

    # Planet's speed (negative = retrograde)
    speed = r[0][3]

except Exception:
    raise ValueError("Could not retrieve planet longitude and speed")


# ---------------------------------------------------------------
#     STEP 6: POPULATE A CLEAN RESULT DICTIONARY
# ---------------------------------------------------------------

# You'll need to define SIGN_NAMES if not already done. Example:
SIGN_NAMES = [
    "Aries", "Taurus", "Gemini", "Cancer", "Leo", "Virgo",
    "Libra", "Scorpio", "Sagittarius", "Capricorn", "Aquarius", "Pisces"
]

planets['Venus'] = {
    'longitude': lon_p,
    'sign_index': sign_index(lon_p),
    'sign_name': SIGN_NAMES[sign_index(lon_p)],
    'house_whole': whole_sign_house(lon_p, asc_sign_idx),
    'retrograde': speed < 0,
    'speed': speed
}

# ---------------------------------------------------------------
# END OF SCRIPT
# ---------------------------------------------------------------

```
