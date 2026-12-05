# units.vt — Vortex Unit Conversion Library

> A single-file unit conversion library for the Vortex scripting language: lengths, masses, temperatures, and angles.

![License](https://img.shields.io/badge/License-LGPL--3.0-blue)
![Platform](https://img.shields.io/badge/Backend-interpreter%20%2B%20vtcc-green)

---

## Features

- ✅ **Length** — metres, kilometres, centimetres, millimetres, inches, feet, yards, miles
- ✅ **Mass** — kilograms, grams, pounds, ounces
- ✅ **Temperature** — Celsius, Fahrenheit, Kelvin
- ✅ **Angle** — degrees and radians
- ✅ **Typed exceptions** — temperatures below absolute zero raise `ValueError`
- ✅ **Single file** — no build step required; just `import units;`

---

## Quick Start

`units.vt` is a **single-file module**; copy `src/main.vt` into your project as `units.vt`:

```
my_project/
    main.vt
    units.vt
```

```vt
import units;

print(units.m_to_km(1000.0));                 # 1
print(units.m_to_inch(1.0));                  # 39.3700787401575
print(units.lb_to_kg(1.0));                   # 0.45359237
print(units.celsius_to_fahrenheit(100.0));    # 212
print(units.kelvin_to_celsius(0.0));          # -273.15
print(units.deg_to_rad(180.0));               # 3.14159265358979
```

---

## API Reference

All functions take and return `double`.

### Length (metres as the base unit)

| Function | Description |
| --- | --- |
| `m_to_km(x)` / `km_to_m(x)` | metres ↔ kilometres |
| `m_to_cm(x)` / `cm_to_m(x)` | metres ↔ centimetres |
| `m_to_mm(x)` / `mm_to_m(x)` | metres ↔ millimetres |
| `m_to_inch(x)` / `inch_to_m(x)` | metres ↔ inches (`1 in = 0.0254 m`) |
| `m_to_foot(x)` / `foot_to_m(x)` | metres ↔ feet (`1 ft = 0.3048 m`) |
| `m_to_yard(x)` / `yard_to_m(x)` | metres ↔ yards (`1 yd = 0.9144 m`) |
| `m_to_mile(x)` / `mile_to_m(x)` | metres ↔ miles (`1 mi = 1609.344 m`) |

```vt
print(units.m_to_km(1500.0));    # 1.5
print(units.mile_to_m(1.0));     # 1609.344
print(units.m_to_mile(1609.344)); # 1
```

### Mass (kilograms as the base unit)

| Function | Description |
| --- | --- |
| `kg_to_g(x)` / `g_to_kg(x)` | kilograms ↔ grams |
| `kg_to_lb(x)` / `lb_to_kg(x)` | kilograms ↔ pounds (`1 lb = 0.45359237 kg`) |
| `kg_to_oz(x)` / `oz_to_kg(x)` | kilograms ↔ ounces (`1 oz = 0.028349523125 kg`) |

```vt
print(units.kg_to_lb(1.0));   # 2.20462262184878
print(units.lb_to_kg(1.0));   # 0.45359237
```

### Temperature

| Function | Description |
| --- | --- |
| `celsius_to_fahrenheit(c)` | `c * 9/5 + 32` |
| `fahrenheit_to_celsius(f)` | `(f - 32) * 5/9` |
| `celsius_to_kelvin(c)` | `c + 273.15`; result below `0` throws |
| `kelvin_to_celsius(k)` | `k - 273.15`; `k < 0` throws |

```vt
print(units.celsius_to_fahrenheit(0.0));    # 32
print(units.fahrenheit_to_celsius(212.0));  # 100
print(units.celsius_to_kelvin(0.0));        # 273.15
print(units.kelvin_to_celsius(0.0));        # -273.15
```

### Angle

| Function | Description |
| --- | --- |
| `deg_to_rad(d)` | degrees → radians |
| `rad_to_deg(r)` | radians → degrees |

```vt
print(units.deg_to_rad(180.0));   # 3.14159265358979
print(units.rad_to_deg(3.14159265358979));   # 180
```

### Constants

| Name | Value | Meaning |
| --- | --- | --- |
| `units.INCH` | `0.0254` | metres per inch |
| `units.FOOT` | `0.3048` | metres per foot |
| `units.YARD` | `0.9144` | metres per yard |
| `units.MILE` | `1609.344` | metres per mile |
| `units.POUND` | `0.45359237` | kilograms per pound |
| `units.OUNCE` | `0.028349523125` | kilograms per ounce |

### Exceptions

| Scenario | Thrown |
| --- | --- |
| `kelvin_to_celsius(k)` with `k < 0` | `ValueError("Units: kelvin must be non-negative")` |
| `celsius_to_kelvin(c)` when `c + 273.15 < 0` | `ValueError("Units: temperature below absolute zero")` |

---

## Examples

### Converting a Recipe

```vt
import units;

auto flourOz = 8.0;
print(units.oz_to_kg(flourOz));      # 0.226796185
print(units.oz_to_kg(flourOz) * 1000.0);   # 226.796185 grams
```

### Running Pace

```vt
import units;

# A 5 km run in 20 minutes -> average speed in mph
auto km = 5.0;
auto hours = 20.0 / 60.0;
auto mph = units.m_to_mile(units.km_to_m(km)) / hours;
print(mph);   # 9.32056788356001
```

### Error Handling

```vt
import units;

try {
    units.kelvin_to_celsius(-1.0);
} catch (ValueError e) {
    print("caught:", e);        # caught: Units: kelvin must be non-negative
}

try {
    units.celsius_to_kelvin(-300.0);
} catch (ValueError e) {
    print("caught:", e);        # caught: Units: temperature below absolute zero
}
```

---

## Design Notes

### Base Units

Every conversion goes through a base unit: metres for length, kilograms for mass, degrees Celsius / Kelvin for temperature, and radians for angles. Conversion factors are the exact SI definitions.

### Accuracy

All factors are represented as `double`, so results inherit ordinary floating-point rounding. For example, `m_to_inch(1.0)` prints `39.3700787401575` rather than an infinitely repeating decimal.

### Temperature Validation

`celsius_to_kelvin` rejects results below absolute zero, and `kelvin_to_celsius` rejects negative Kelvin input. The pure ratio conversions (`celsius_to_fahrenheit`, `fahrenheit_to_celsius`) do not validate input, matching common conversion-table behaviour.

### Dependencies

Depends only on the built-in `math` module (`pi`). No external DLLs and no build step.

---

## License

GNU Lesser General Public License v3.0 — see [LICENSE](LICENSE).

---

## Contributing

Issues and PRs are welcome. When submitting, please:

1. Keep `src/main.vt` as a **single file**
2. Verify behaviour with the `vortex` interpreter before opening a PR
3. Keep existing function signatures stable — they are part of the public API

---

## See Also

- [Vortex main repository](https://www.github.com/i8doney/vortex)
- [Vortex language reference](https://www.github.com/i8doney/vortex/blob/main/README.md#language-reference)
- [Vortex usage guide](https://www.github.com/i8doney/vortex/blob/main/USAGE.md)
- [vortex-libs library repository](https://www.github.com/i8donkey/vortex-libs)
