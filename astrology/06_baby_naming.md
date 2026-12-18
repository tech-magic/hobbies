# 👶 Step-by-Step Baby Naming Logic 

## Step 1: Calculate the baby’s Janma Nakshatra & Pada

This requires:
   - **Birth date**
   - **Birth time**
   - **Birth location**

To calculate a person's (in this case baby's) **Nakshatra** and **Pada** using the **Swiss Ephemeris** (`pyswisseph`) with the **Lahiri (Chitrapaksha) Ayanamsa**, follow these steps:

1. **Convert Local Time to UTC & Compute Julian Day:** Convert the local birth date and time into Universal Time (UTC) using the birthplace's historical time zone offset, and pass it to `swe.julday(year, month, day, ut_hours)` to obtain the Julian Day (`jd`).
2. **Configure Sidereal Mode (Lahiri):** Set the ephemeris to use the sidereal zodiac with Lahiri Ayanamsa via:
   ```python
   swe.set_sid_mode(swe.SIDM_LAHIRI)
   ```
3. **Compute the Moon's Sidereal Longitude:** Obtain the Moon's geocentric sidereal longitude (`lon_moon`) by calling:
   ```python
   lon_moon = swe.calc_ut(jd, swe.MOON, swe.FLG_SWIEPH | swe.FLG_SIDEREAL)[0][0]
   ```
4. **Determine the Nakshatra:** The $360^\circ$ sidereal zodiac is divided into 27 equal Nakshatras of $13^\circ 20'$ ($13.3333^\circ$, or $800'$) each. Calculate the zero-based Nakshatra index with:
   ```python
   nakshatra_index = int(lon_moon / (360 / 27))  # 0 = Ashwini ... 26 = Revati
   ```
5. **Determine the Pada:** Each Nakshatra is further split into 4 Padas of $3^\circ 20'$ ($3.3333^\circ$, or $200'$) each. Find the Moon's offset inside that Nakshatra and calculate the Pada (1 to 4):
   ```python
   offset = lon_moon % (360 / 27)
   pada = int(offset / (360 / 108)) + 1
   ```

> **End to End - Python Example >**

```python
import swisseph as swe

NAKSHATRAS = [
    "Ashwini", "Bharani", "Krittika", "Rohini", "Mrigashira", "Ardra",
    "Punarvasu", "Pushya", "Ashlesha", "Magha", "Purva Phalguni", "Uttara Phalguni",
    "Hasta", "Chitra", "Swati", "Vishakha", "Anuradha", "Jyeshtha",
    "Mula", "Purva Ashadha", "Uttara Ashadha", "Shravana", "Dhanishta", "Shatabhisha",
    "Purva Bhadrapada", "Uttara Bhadrapada", "Revati"
]

def get_nakshatra_and_pada(year, month, day, local_hour, local_minute, tz_offset_hours):
    # 1. Convert local birth time to UTC decimal hours
    local_decimal_hours = local_hour + (local_minute / 60.0)
    ut_hours = local_decimal_hours - tz_offset_hours

    # 2. Compute Julian Day (UTC)
    jd = swe.julday(year, month, day, ut_hours, swe.GREG_CAL)

    # 3. Set sidereal mode to Lahiri (Chitrapaksha) Ayanamsa
    swe.set_sid_mode(swe.SIDM_LAHIRI)

    # 4. Calculate the Moon's geocentric sidereal longitude
    lon_moon = swe.calc_ut(jd, swe.MOON, swe.FLG_SWIEPH | swe.FLG_SIDEREAL)[0][0]

    # 5. Calculate Nakshatra (0 to 26) and Pada (1 to 4)
    nakshatra_span = 360.0 / 27.0   # 13°20' (13.3333...°)
    pada_span = 360.0 / 108.0       # 3°20'  (3.3333...°)

    nakshatra_index = int(lon_moon / nakshatra_span)
    offset_in_nakshatra = lon_moon % nakshatra_span
    pada = int(offset_in_nakshatra / pada_span) + 1

    return {
        "julian_day": jd,
        "moon_sidereal_lon": lon_moon,
        "nakshatra": NAKSHATRAS[nakshatra_index],
        "nakshatra_index": nakshatra_index,
        "pada": pada
    }

# Example: 1 January 2000, 18:00 Local Time, Colombo (UTC +06:00)
result = get_nakshatra_and_pada(
    year=2000,
    month=1,
    day=1,
    local_hour=18,
    local_minute=0,
    tz_offset_hours=6.0
)

print(f"Julian Day (UT):   {result['julian_day']:.6f}")
print(f"Moon Sidereal Lon: {result['moon_sidereal_lon']:.6f}°")
print(f"Nakshatra:         {result['nakshatra']} (index {result['nakshatra_index']})")
print(f"Pada:              {result['pada']}")
```

**Expected Output:**
```text
Julian Day (UT):   2451545.000000
Moon Sidereal Lon: 199.470553°
Nakshatra:         Swati (index 14)
Pada:              4
```

---

## Step 2: Derive a suitable baby name using baby's birth Nakshatra and Pada

1. **Look up the corresponding syllable**

From all the tables titled under **Nakshatra Seed Syllables** (in the next section of this document):
   - Each **nakshatra** has **4 padas**
   - Each pada has a **seed syllable** (also known as **Beeja akshara**)

Example:
If the baby is born in **Rohini**, **Pada 2**, the syllable is **Va**.

2. **Choose a modern name beginning with this syllable**

The syllable need not be rigid; it can be adjusted slightly.

Example syllables → names:
   - **Va** → Varun, Vanya, Varen, Vaani
   - **Chi** → Chiran, Chitra, Chinmay
   - **Ru** → Ruhan, Rudra, Rushi

Parents choose a name that:
- Starts with the syllable sound
- Matches cultural or religious preferences
- Has a positive meaning

---

## 🪷 Nakshatra Seed Syllables

### 🔥 Fire (Agni)  
**Ashwini, Krittika, Magha, Mula**

- 🔴 **Fire Nakshatras** = Red Dot

| **Nakshatra** | **Pada** | **Seed Syllable(s)** | **Element** |
|--------------|---------:|----------------------|-------------|
| Ashwini | 1 | Chu | 🔴 Fire |
|          | 2 | Che | 🔴 Fire |
|          | 3 | Cho | 🔴 Fire |
|          | 4 | La  | 🔴 Fire |
| Krittika | 1 | A   | 🔴 Fire |
|          | 2 | I   | 🔴 Fire |
|          | 3 | U   | 🔴 Fire |
|          | 4 | E / Ai | 🔴 Fire |
| Magha    | 1 | Ma  | 🔴 Fire |
|          | 2 | Mi  | 🔴 Fire |
|          | 3 | Mu  | 🔴 Fire |
|          | 4 | Me  | 🔴 Fire |
| Mula     | 1 | Ye  | 🔴 Fire |
|          | 2 | Yo  | 🔴 Fire |
|          | 3 | Ba  | 🔴 Fire |
|          | 4 | Bi / Bee | 🔴 Fire |

### 🌍 Earth (Prithvi)
**Bharani, Rohini, Purva Phalguni, Uttara Phalguni, Purva Ashadha, Uttara Ashadha**

- 🟢 **Earth Nakshatras** = Green Dot

| **Nakshatra** | **Pada** | **Seed Syllable(s)** | **Element** |
|--------------|---------:|----------------------|-------------|
| Bharani | 1 | Li | 🟢 Earth |
|         | 2 | Lu | 🟢 Earth |
|         | 3 | Le | 🟢 Earth |
|         | 4 | Lo | 🟢 Earth |
| Rohini | 1 | O  | 🟢 Earth |
|        | 2 | Va | 🟢 Earth |
|        | 3 | Vi | 🟢 Earth |
|        | 4 | Vu | 🟢 Earth |
| Purva Phalguni | 1 | Mo | 🟢 Earth |
|                | 2 | Ta | 🟢 Earth |
|                | 3 | Ti | 🟢 Earth |
|                | 4 | Tu | 🟢 Earth |
| Uttara Phalguni | 1 | Te | 🟢 Earth |
|                  | 2 | To | 🟢 Earth |
|                  | 3 | Pa | 🟢 Earth |
|                  | 4 | Pi / Pee | 🟢 Earth |
| Purva Ashadha | 1 | Bu | 🟢 Earth |
|               | 2 | Dha | 🟢 Earth |
|               | 3 | Fo  | 🟢 Earth |
|               | 4 | Da  | 🟢 Earth |
| Uttara Ashadha | 1 | Be | 🟢 Earth |
|                | 2 | Bo | 🟢 Earth |
|                | | Ja | 🟢 Earth |
|                | 4 | Ji / Jee | 🟢 Earth |

### 💨 Air (Vayu)
**Mrigashira, Ardra, Hasta, Swati, Shatabhisha**

- 🔵 **Air Nakshatras** = Blue Dot

| **Nakshatra** | **Pada** | **Seed Syllable(s)** | **Element** |
|--------------|---------:|----------------------|-------------|
| Mrigashira | 1 | Ve | 🔵 Air |
|            | 2 | Vo | 🔵 Air |
|            | 3 | Ka | 🔵 Air |
|            | 4 | Ki / Kee | 🔵 Air |
| Ardra | 1 | Ku | 🔵 Air |
|       | 2 | Gha | 🔵 Air |
|       | 3 | Na | 🔵 Air |
|       | 4 | Cha | 🔵 Air |
| Hasta | 1 | Pu | 🔵 Air |
|       | 2 | Sha | 🔵 Air |
|       | 3 | Na | 🔵 Air |
|       | 4 | Tha | 🔵 Air |
| Swati | 1 | Ru | 🔵 Air |
|       | 2 | Re | 🔵 Air |
|       | 3 | Ro | 🔵 Air |
|       | 4 | Ta | 🔵 Air |
| Shatabhisha | 1 | Go | 🔵 Air |
|             | 2 | Sa | 🔵 Air |
|             | 3 | Si | 🔵 Air |
|             | 4 | Su | 🔵 Air |

### 💧 Water (Jal)
**Punarvasu, Pushya, Ashlesha, Chitra, Vishakha, Anuradha, Jyeshtha, Shravana, Dhanishta, Purva Bhadra, Uttara Bhadra, Revati**

- 🟣 **Water Nakshatras** = Purple Dot

| **Nakshatra** | **Pada** | **Seed Syllable(s)** | **Element** |
|--------------|---------:|----------------------|-------------|
| Punarvasu | 1 | Ke | 🟣 Water |
|           | 2 | Ko | 🟣 Water |
|           | 3 | Ha | 🟣 Water |
|           | 4 | Hi / He | 🟣 Water |
| Pushya | 1 | Hu | 🟣 Water |
|        | 2 | He / Hay | 🟣 Water |
|        | 3 | Ho | 🟣 Water |
|        | 4 | Da | 🟣 Water |
| Ashlesha | 1 | Di | 🟣 Water |
|          | 2 | Du | 🟣 Water |
|          | 3 | De | 🟣 Water |
|          | 4 | Do | 🟣 Water |
| Chitra | 1 | Pe | 🟣 Water |
|        | 2 | Po | 🟣 Water |
|        | 3 | Ra | 🟣 Water |
|        | 4 | Ri / Ree | 🟣 Water |
| Vishakha | 1 | Ti | 🟣 Water |
|          | 2 | Tu | 🟣 Water |
|          | 3 | Te | 🟣 Water |
|          | 4 | To | 🟣 Water |
| Anuradha | 1 | Na | 🟣 Water |
|          | 2 | Ni | 🟣 Water |
|          | 3 | Nu | 🟣 Water |
|          | 4 | Ne | 🟣 Water |
| Jyeshtha | 1 | No | 🟣 Water |
|          | 2 | Ya | 🟣 Water |
|          | 3 | Yi | 🟣 Water |
|          | 4 | Yu | 🟣 Water |
| Shravana | 1 | Ju | 🟣 Water |
|          | 2 | Je | 🟣 Water |
|          | 3 | Jo | 🟣 Water |
|          | 4 | Ga | 🟣 Water |
| Dhanishta | 1 | Ga | 🟣 Water |
|           | 2 | Gi / Gee | 🟣 Water |
|           | 3 | Gu | 🟣 Water |
|           | 4 | Ge | 🟣 Water |
| Purva Bhadra | 1 | Se | 🟣 Water |
|              | 2 | So | 🟣 Water |
|              | 3 | Da | 🟣 Water |
|              | 4 | Di / Dee | 🟣 Water |
| Uttara Bhadra | 1 | Du | 🟣 Water |
|               | 2 | Tha | 🟣 Water |
|               | 3 | Jha | 🟣 Water |
|               | 4 | Tra | 🟣 Water |
| Revati | 1 | De | 🟣 Water |
|        | 2 | Do | 🟣 Water |
|        | 3 | Cha | 🟣 Water |
|        | 4 | Chi / Chee | 🟣 Water |

---

# ⭐ Why is this considered auspicious?

Because the nakshatra pada syllable is believed to:
- Tune the baby’s name to their **Moon vibration**
- Strengthen emotional stability and personality traits
- Harmonize the child’s destiny with their birth chart

In practice:
- North Indians follow this strictly
- South Indians often follow it loosely but still respect the syllable rule
- Sri Lankans/Tamils especially apply this for **palanamal / pirith name selection**

