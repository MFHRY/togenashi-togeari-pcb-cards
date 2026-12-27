# TOGENASHI TOGEARI · Girls Band Cry PCB Character Cards

Decorative double-sided **100 × 60 mm** (`R=4 mm`, `1.6 mm` FR4) PCB character card series for **TOGENASHI TOGEARI** (*Girls Band Cry*): **Awa Subaru (486)**, **Iseri Nina**, **Kawaragi Momoka**, **Ebizuka Tomo**, and **Rupa**.

Built for **ENIG (沉金)** + **Color Silkscreen (彩色丝印)** manufacturing in **EasyEDA Pro (嘉立创EDA专业版)**.

## Showcase (8K · 7680 × 4320) & EasyEDA Pro Projects

| Member | Role | 8K Render | EasyEDA Pro Project |
| :--- | :--- | :--- | :--- |
| 安和 昴 (Awa Subaru) | DRUMS | [GBC486_FINAL_SPLIT6_DUAL_8K_SHOWCASE.png](renders_8k/GBC486_FINAL_SPLIT6_DUAL_8K_SHOWCASE.png) | [GBC486_100x60_横版](https://pro.lceda.cn/editor#id=d221b1b97f6a42188d9152a55bfd32fc) |
| 井芹 仁菜 (Iseri Nina) | VOCAL | [GBC_NINA_DUAL_8K_SHOWCASE.png](renders_8k/GBC_NINA_DUAL_8K_SHOWCASE.png) | [GBC_井芹仁菜_100x60](https://pro.lceda.cn/editor#id=edf6bcbef71c4232892cdaae9d3b7000) |
| 河原木 桃香 (Kawaragi Momoka) | GUITAR | [GBC_MOMOKA_DUAL_8K_SHOWCASE.png](renders_8k/GBC_MOMOKA_DUAL_8K_SHOWCASE.png) | [GBC_河原木桃香_100x60](https://pro.lceda.cn/editor#id=b293da4d50ef45b7b7da1d9ad91d6f54) |
| 海老塚 智 (Ebizuka Tomo) | KEYBOARD | [GBC_TOMO_DUAL_8K_SHOWCASE.png](renders_8k/GBC_TOMO_DUAL_8K_SHOWCASE.png) | [GBC_海老塚智_100x60](https://pro.lceda.cn/editor#id=ec7ae313eb77445da2f445e016963070) |
| ルパ (Rupa) | BASS | [GBC_RUPA_DUAL_8K_SHOWCASE.png](renders_8k/GBC_RUPA_DUAL_8K_SHOWCASE.png) | [GBC_ルパ_100x60](https://pro.lceda.cn/editor#id=e1d7278ef141430da2d033d4fb93da3b) |

## EasyEDA Pro Manufacturing Spec

- **Board size**: `100.000 × 60.000 mm` (`3937 × 2362.2 mil`), rounded corners `R=4 mm` (`157.5 mil`)
- **Thickness**: `1.6 mm`
- **Surface finish**: **ENIG (沉金)** + **Color Silkscreen (彩色丝印)**
- **ENIG Copper Safety**:
  - Outer border rules: `6 px` (`0.20 mm / 7.9 mil`)
  - Inner divider rules: `≥ 4 px` (`0.133 mm / 5.25 mil`)
  - Dot grid (`r=5`, `11 px` dia): `0.37 mm / 14.4 mil`
  - All gold text, rules, and dots reside on **both copper and solder mask opening layers** (blank cream areas remain insulated).

### Exact Import Parameters (`3000 × 1800 px` PNGs in `pcb_layers/`)

Unlock aspect-ratio lock on every image and set width = **`3937 mil`**, height = **`2362.2 mil`**, mirror = **`否`**, rotation = **`0`**:

| EasyEDA Layer | File | Import Options | Origin |
| :--- | :--- | :--- | :--- |
| `3 顶层丝印层` | `front_silk_3000x1800.png` | Check **放置原图** | `(0 mil, 0 mil)` |
| `1 顶层` | `front_gold_3000x1800.png` | Uncheck **放置原图**, tol/simplify/smooth/despeckle = `0`, check **白色作为背景色** | `(0 mil, 0 mil)` |
| `5 顶层阻焊层` | `front_gold_3000x1800.png` | Same as above | `(0 mil, 0 mil)` |
| `4 底层丝印层` | `back_silk_3000x1800.png` | Check **放置原图** | `(3937 mil, 0 mil)` |
| `2 底层` | `back_gold_3000x1800.png` | Uncheck **放置原图**, tol/simplify/smooth/despeckle = `0`, check **白色作为背景色** | `(3937 mil, 0 mil)` |
| `6 底层阻焊层` | `back_gold_3000x1800.png` | Same as above | `(3937 mil, 0 mil)` |

## Tracklist Split (12 Unique Songs)

- **Front (6 songs)**: `雑踏、僕らの街` / `空白とカタルシス` / `名もなき何もかも` / `誰にもなれない私だから` / `視界の隅 朽ちる音` / `運命の華`
- **Back (6 songs)**: `01 空の箱` / `02 声なき魚` / `03 爆ぜて咲く` / `04 ダレモ` / `05 傷つき傷つけ痛くて辛い` / `06 極私的極彩色アンサー`

## Repository Structure

```text
.
├── README.md
├── renders_8k/          # 5 dual-sided 8K (7680×4320) showcase renders
└── pcb_layers/          # 20 production 3000×1800 PNG layers (5 members × 4 layers)
    ├── 01_awa_subaru_486/
    ├── 02_iseri_nina/
    ├── 03_kawaragi_momoka/
    ├── 04_ebizuka_tomo/
    └── 05_rupa/
```

## Notes

- Fan-made, non-commercial PCB artwork project. All character artwork, band names, and song titles belong to their respective rights holders (*Girls Band Cry* / Toei Animation / TOGENASHI TOGEARI).
