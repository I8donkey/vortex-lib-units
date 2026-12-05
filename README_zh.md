# units.vt — Vortex 单位换算库

> 面向 Vortex 脚本语言的单文件单位换算库：长度、质量、温度与角度。

![License](https://img.shields.io/badge/License-LGPL--3.0-blue)
![Platform](https://img.shields.io/badge/Backend-interpreter%20%2B%20vtcc-green)

---

## 特性

- ✅ **长度** — 米、千米、厘米、毫米、英寸、英尺、码、英里
- ✅ **质量** — 千克、克、磅、盎司
- ✅ **温度** — 摄氏度、华氏度、开尔文
- ✅ **角度** — 度与弧度
- ✅ **类型化异常** — 低于绝对零度时抛出 `ValueError`
- ✅ **单文件** — 无需构建，`import units;` 即可使用

---

## 快速开始

`units.vt` 是一个**单文件模块**：把 `src/main.vt` 复制到你的工程中并命名为 `units.vt`：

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

## API 参考

所有函数接收并返回 `double`。

### 长度（以米为基准）

| 函数 | 说明 |
| --- | --- |
| `m_to_km(x)` / `km_to_m(x)` | 米 ↔ 千米 |
| `m_to_cm(x)` / `cm_to_m(x)` | 米 ↔ 厘米 |
| `m_to_mm(x)` / `mm_to_m(x)` | 米 ↔ 毫米 |
| `m_to_inch(x)` / `inch_to_m(x)` | 米 ↔ 英寸（`1 in = 0.0254 m`） |
| `m_to_foot(x)` / `foot_to_m(x)` | 米 ↔ 英尺（`1 ft = 0.3048 m`） |
| `m_to_yard(x)` / `yard_to_m(x)` | 米 ↔ 码（`1 yd = 0.9144 m`） |
| `m_to_mile(x)` / `mile_to_m(x)` | 米 ↔ 英里（`1 mi = 1609.344 m`） |

```vt
print(units.m_to_km(1500.0));     # 1.5
print(units.mile_to_m(1.0));      # 1609.344
print(units.m_to_mile(1609.344)); # 1
```

### 质量（以千克为基准）

| 函数 | 说明 |
| --- | --- |
| `kg_to_g(x)` / `g_to_kg(x)` | 千克 ↔ 克 |
| `kg_to_lb(x)` / `lb_to_kg(x)` | 千克 ↔ 磅（`1 lb = 0.45359237 kg`） |
| `kg_to_oz(x)` / `oz_to_kg(x)` | 千克 ↔ 盎司（`1 oz = 0.028349523125 kg`） |

```vt
print(units.kg_to_lb(1.0));   # 2.20462262184878
print(units.lb_to_kg(1.0));   # 0.45359237
```

### 温度

| 函数 | 说明 |
| --- | --- |
| `celsius_to_fahrenheit(c)` | `c * 9/5 + 32` |
| `fahrenheit_to_celsius(f)` | `(f - 32) * 5/9` |
| `celsius_to_kelvin(c)` | `c + 273.15`；结果小于 `0` 时抛出异常 |
| `kelvin_to_celsius(k)` | `k - 273.15`；`k < 0` 时抛出异常 |

```vt
print(units.celsius_to_fahrenheit(0.0));    # 32
print(units.fahrenheit_to_celsius(212.0));  # 100
print(units.celsius_to_kelvin(0.0));        # 273.15
print(units.kelvin_to_celsius(0.0));        # -273.15
```

### 角度

| 函数 | 说明 |
| --- | --- |
| `deg_to_rad(d)` | 度 → 弧度 |
| `rad_to_deg(r)` | 弧度 → 度 |

```vt
print(units.deg_to_rad(180.0));   # 3.14159265358979
print(units.rad_to_deg(3.14159265358979));   # 180
```

### 常量

| 名称 | 值 | 含义 |
| --- | --- | --- |
| `units.INCH` | `0.0254` | 每英寸米数 |
| `units.FOOT` | `0.3048` | 每英尺米数 |
| `units.YARD` | `0.9144` | 每码米数 |
| `units.MILE` | `1609.344` | 每英里米数 |
| `units.POUND` | `0.45359237` | 每磅千克数 |
| `units.OUNCE` | `0.028349523125` | 每盎司千克数 |

### 异常

| 场景 | 抛出 |
| --- | --- |
| `kelvin_to_celsius(k)` 且 `k < 0` | `ValueError("Units: kelvin must be non-negative")` |
| `celsius_to_kelvin(c)` 且 `c + 273.15 < 0` | `ValueError("Units: temperature below absolute zero")` |

---

## 示例

### 食谱换算

```vt
import units;

auto flourOz = 8.0;
print(units.oz_to_kg(flourOz));      # 0.226796185
print(units.oz_to_kg(flourOz) * 1000.0);   # 226.796185 克
```

### 跑步配速

```vt
import units;

# 20 分钟跑完 5 km → 平均时速（英里/小时）
auto km = 5.0;
auto hours = 20.0 / 60.0;
auto mph = units.m_to_mile(units.km_to_m(km)) / hours;
print(mph);   # 9.32056788356001
```

### 异常处理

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

## 设计说明

### 基准单位

所有换算都经过基准单位：长度用米、质量用千克、温度用摄氏度/开尔文、角度用弧度。换算系数采用精确的 SI 定义。

### 精度

所有系数均以 `double` 表示，因此结果带有普通浮点舍入误差。例如 `m_to_inch(1.0)` 输出 `39.3700787401575`，而不是无限循环小数。

### 温度校验

`celsius_to_kelvin` 会拒绝低于绝对零度的结果，`kelvin_to_celsius` 会拒绝负的开尔文输入。纯比例换算（`celsius_to_fahrenheit`、`fahrenheit_to_celsius`）不做输入校验，与常见换算表行为一致。

### 依赖

仅依赖内置 `math` 模块（`pi`）。没有外部 DLL，也没有构建步骤。

---

## 许可证

GNU Lesser General Public License v3.0 — 见 [LICENSE](LICENSE)。

---

## 贡献

欢迎提交 Issue 与 PR。提交时请：

1. 保持 `src/main.vt` 为**单文件**
2. 提交前用 `vortex` 解释器验证行为
3. 保持现有函数签名稳定（属于公共 API）

---

## 另见

- [Vortex 主仓库](https://www.github.com/i8doney/vortex)
- [Vortex 语言参考](https://www.github.com/i8doney/vortex/blob/main/README.md#language-reference)
- [Vortex 使用指南](https://www.github.com/i8doney/vortex/blob/main/USAGE.md)
- [vortex-libs 库仓库](https://www.github.com/i8donkey/vortex-libs)
