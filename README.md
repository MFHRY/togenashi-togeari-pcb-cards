# TOGENASHI TOGEARI · Girls Band Cry PCB Character Cards

**TOGENASHI TOGEARI（《Girls Band Cry / 少女乐队呐喊》）** 全员 5 人双面装饰性 PCB 角色卡（`100 × 60 mm`，`R=4 mm`，`1.6 mm` FR4，**沉金 ENIG + 彩色丝印**）。

Decorative double-sided **100 × 60 mm** (`R=4 mm`, `1.6 mm` FR4) PCB character card series for **TOGENASHI TOGEARI** (*Girls Band Cry*), ready for **ENIG (Immersion Gold) + Color Silkscreen** manufacturing in **EasyEDA Pro (嘉立创EDA专业版)**.

---

## 8K Dual-Sided Showcase / 双面 8K 渲染展示
![TOGENASHI TOGEARI All-5 Family 8K Poster](renders_8k/TOGETOGE_ALL5_FAMILY_8K_POSTER.png)

### 安和 昴 · Awa Subaru (486) — DRUMS
![Awa Subaru 486 8K Showcase](renders_8k/GBC486_FINAL_SPLIT6_DUAL_8K_SHOWCASE.png)

### 井芹 仁菜 · Iseri Nina — VOCAL
![Iseri Nina 8K Showcase](renders_8k/GBC_NINA_DUAL_8K_SHOWCASE.png)

### 河原木 桃香 · Kawaragi Momoka — GUITAR
![Kawaragi Momoka 8K Showcase](renders_8k/GBC_MOMOKA_DUAL_8K_SHOWCASE.png)

### 海老塚 智 · Ebizuka Tomo — KEYBOARD
![Ebizuka Tomo 8K Showcase](renders_8k/GBC_TOMO_DUAL_8K_SHOWCASE.png)

### ルパ · Rupa — BASS
![Rupa 8K Showcase](renders_8k/GBC_RUPA_DUAL_8K_SHOWCASE.png)

---

## Repository Structure / 目录结构

- **`gerber/`** — 5 verified EasyEDA Pro Gerber archives ready to order（可直接下单打板）:
  - `Gerber_GBC_安和昴_486_100x60横版_2026-12-27.zip`
  - `Gerber_GBC_井芹仁菜_100x60横版_2026-12-27.zip`
  - `Gerber_GBC_河原木桃香_100x60横版_2026-12-27.zip`
  - `Gerber_GBC_海老塚智_100x60横版_2026-12-27.zip`
  - `Gerber_GBC_ルパ_100x60横版_2026-12-27.zip`
- **`pcb_layers/`** — 20 production `3000 × 1800 px` PNG layers (5 members × 4 layers: front/back color silkscreen & ENIG gold mask layers)
- **`renders_8k/`** — 5 dual-sided 8K (`7680 × 4320 px`) showcase renders

## Manufacturing Spec / 推荐打板参数

- **Board size / 尺寸**: `100.000 × 60.000 mm` (`3937 × 2362.2 mil`), rounded corners `R=4 mm` (`157.5 mil`)
- **Thickness / 板厚**: `1.6 mm` FR4
- **Surface finish / 工艺**: **ENIG (沉金)** + **Color Silkscreen (彩色丝印)**
- **ENIG copper safety / 安全线宽**:
  - Outer borders / 外框线: `6 px` (`0.20 mm / 7.9 mil`)
  - Inner rules / 内分割线: `≥ 4 px` (`0.133 mm / 5.25 mil`)
  - Dot grid / 背景圆点 (`r=5`, `11 px` dia): `0.37 mm / 14.4 mil`
  - All gold text, rules, and dots are on **both copper and solder mask opening layers**（空白米白区保持无铺铜绝缘）.

## EasyEDA Pro Import Parameters (`pcb_layers/`)

Unlock aspect-ratio lock on every image and set width = **`3937 mil`**, height = **`2362.2 mil`**, mirror = **`否`**, rotation = **`0`**:

| EasyEDA Layer | File | Import Options | Origin |
| :--- | :--- | :--- | :--- |
| `3 顶层丝印层` | `*_front_silk_3000x1800.png` | Check **放置原图** | `(0 mil, 0 mil)` |
| `1 顶层` | `*_front_gold_3000x1800.png` | Uncheck **放置原图**, tol/simplify/smooth/despeckle = `0`, check **白色作为背景色** | `(0 mil, 0 mil)` |
| `5 顶层阻焊层` | `*_front_gold_3000x1800.png` | Same as above | `(0 mil, 0 mil)` |
| `4 底层丝印层` | `*_back_silk_3000x1800.png` | Check **放置原图** | `(3937 mil, 0 mil)` |
| `2 底层` | `*_back_gold_3000x1800.png` | Uncheck **放置原图**, tol/simplify/smooth/despeckle = `0`, check **白色作为背景色** | `(3937 mil, 0 mil)` |
| `6 底层阻焊层` | `*_back_gold_3000x1800.png` | Same as above | `(3937 mil, 0 mil)` |

## Tracklist Split / 12 首曲目分工

- **Front (6 songs)**: `雑踏、僕らの街` / `空白とカタルシス` / `名もなき何もかも` / `誰にもなれない私だから` / `視界の隅 朽ちる音` / `運命の華`
- **Back (6 songs)**: `01 空の箱` / `02 声なき魚` / `03 爆ぜて咲く` / `04 ダレモ` / `05 傷つき傷つけ痛くて辛い` / `06 極私的極彩色アンサー`

## Disclaimer / 免责声明

Fan-made, non-commercial PCB artwork project. All character artwork, band names, and song titles belong to their respective rights holders (*Girls Band Cry* / Toei Animation / TOGENASHI TOGEARI).
