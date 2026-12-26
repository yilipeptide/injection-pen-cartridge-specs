# Single-Chamber & Dual-Chamber Injection Pen Cartridge Specs

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25578520.svg)](https://doi.org/10.5281/zenodo.25578520)

Open-source mechanical dimensions, volumetric 60U dial-conversion tables, ISO 11608-2 pen needle compatibility references, and private-label pen kit packaging layouts maintained by **[Yili Peptide](https://yilipeptide.com/?utm_source=github&utm_medium=owned_editorial&utm_campaign=yili_pen_specs_202612&utm_content=readme_brand)**.

Companion repository for vial/nasal-spray box dielines and flat label sizes: **[`yilipeptide/yili-peptide-packaging-specs`](https://github.com/yilipeptide/yili-peptide-packaging-specs)**.

> **Engineering Notice:** Pen body diameters, clip heights, and cartridge hub tolerances vary across molding factories by 0.5–2 mm. Always measure physical pen samples and cartridges before finalizing die-cut EVA foam inserts, blister trays, or outer cartons.

---

## 1. Single-Chamber (3 mL) vs. Dual-Chamber (4 mL) Hardware Comparison

Machine-readable JSON dataset: [`specs/pen-cartridge-comparison.json`](./specs/pen-cartridge-comparison.json)

| Format | Type | Cartridge | Max Actuation / Dial | Ref Dimensions (L × OD) | Separate Holder Sleeve | Typical Kit Cavities |
| --- | --- | --- | --- | --- | --- | --- |
| **Single-Chamber** | Disposable | 3 mL standard glass cartridge | 60U (0.60 mL), 1U steps | `171 × 17 mm` (8 colors) | No | 1 pen + 1 cartridge + 4 needles |
| **Single-Chamber** | Reusable | 3 mL standard glass cartridge | 60U (0.60 mL), 1U steps | `160 × 16 mm` (7 colors) | No | 1 pen + 1 cartridge + 4 needles |
| **Dual-Chamber** | Disposable | 4 mL dual-chamber bypass cartridge | Multi-step (`2 / 4 / 6`) | `175 × 18 mm` | Yes | 1 pen + 1 cartridge + 1 sleeve + 4 needles |
| **Dual-Chamber** | Reusable | 4 mL dual-chamber bypass cartridge | 60U | `175 × 18 mm` | Yes | 1 pen + 1 cartridge + 1 sleeve + 4 needles |

### Compatible Pen Needles (`ISO 11608-2`)

| Needle Gauge | Outer Diameter | Common Lengths | Interface |
| --- | --- | --- | --- |
| **32G** | `0.23 mm` | `4 mm`, `5 mm`, `6 mm` | Universal screw-thread (`ISO 11608-2`) |
| **31G** | `0.25 mm` | `4 mm`, `5 mm`, `6 mm`, `8 mm` | Universal screw-thread (`ISO 11608-2`) |

---

## 2. Standard 3 mL (300U) Cartridge Volumetric Reference

Machine-readable JSON dataset: [`specs/dose-unit-conversion-table.json`](./specs/dose-unit-conversion-table.json)

Standard 60U single-chamber pen housings are calibrated on the **100U = 1.00 mL** volumetric scale (`1U = 0.01 mL`, `3.00 mL = 300U`, `60U max = 0.60 mL`):

| Total Label Mass in 3 mL | Concentration (mg/mL) | 1U (0.01 mL) | 5U (0.05 mL) | 10U (0.10 mL) | 20U (0.20 mL) | 30U (0.30 mL) | 60U (0.60 mL) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **5 mg** | 1.67 mg/mL | 0.017 mg | 0.083 mg | 0.167 mg | 0.333 mg | 0.500 mg | 1.000 mg |
| **10 mg** | 3.33 mg/mL | 0.033 mg | 0.167 mg | 0.333 mg | 0.667 mg | 1.000 mg | 2.000 mg |
| **15 mg** | 5.00 mg/mL | 0.050 mg | 0.250 mg | 0.500 mg | 1.000 mg | 1.500 mg | 3.000 mg |
| **20 mg** | 6.67 mg/mL | 0.067 mg | 0.333 mg | 0.667 mg | 1.333 mg | 2.000 mg | 4.000 mg |
| **30 mg** | 10.00 mg/mL | 0.100 mg | 0.500 mg | 1.000 mg | 2.000 mg | 3.000 mg | 6.000 mg |
| **50 mg** | 16.67 mg/mL | 0.167 mg | 0.833 mg | 1.667 mg | 3.333 mg | 5.000 mg | 10.000 mg |
| **60 mg** | 20.00 mg/mL | 0.200 mg | 1.000 mg | 2.000 mg | 4.000 mg | 6.000 mg | 12.000 mg |

*Purely mathematical volumetric reference for engineering, fill-check, and labeling workflows.*

---

## 3. Private-Label Pen Kit Packaging Architectures (`01`–`06`)

Machine-readable JSON dataset: [`specs/pen-packaging-insert-styles.json`](./specs/pen-packaging-insert-styles.json)

| Style | Box Structure | Insert Type | Window / Finish Option | Typical Use Case |
| --- | --- | --- | --- | --- |
| **01** | Folding carton | Thermoformed clear PET blister tray | Optional clear PET display window | Lightweight high-volume kits |
| **02** | Drawer-style sliding box | Die-cut black/white EVA foam | Optional sleeve window + ribbon pull | Premium reusable pen kits |
| **03** | Rigid flip-top magnetic box | Die-cut EVA foam | Optional lid display window | Flagship presentation kits |
| **04** | Matte metal case + printed outer sleeve | Matching base & lid molded tray | CMYK outer cardstock sleeve | High-impact travel protection |
| **05** | Two-piece rigid lid-and-base box | Die-cut EVA foam | Full-bleed solid telescope lid | Clean retail-style unboxing |
| **06** | Corrugated tuck-top mailer box | Die-cut EVA foam | Inside-lid CMYK print supported | Direct parcel fulfillment |

---

## Related Guides & Tools on `yilipeptide.com`

- **Dual-Chamber & Single-Chamber Peptide Pens:** [Pen & Cartridge Wholesale Guide](https://yilipeptide.com/dual-chamber-peptide-pens/?utm_source=github&utm_medium=owned_editorial&utm_campaign=yili_pen_specs_202612&utm_content=readme_pens)
- **Interactive Label Size Chart & SVG Generator:** [Peptide Vial, Pen & Nasal Spray Label Tool](https://yilipeptide.com/resources/peptide-vial-label-size-chart/?utm_source=github&utm_medium=owned_editorial&utm_campaign=yili_pen_specs_202612&utm_content=readme_label_tool)
- **Custom Boxes, Trays & Labels:** [Custom Peptide Packaging Guide](https://yilipeptide.com/custom-peptide-packaging/?utm_source=github&utm_medium=owned_editorial&utm_campaign=yili_pen_specs_202612&utm_content=readme_packaging)
- **3D-Printed Cold-Storage Pen & Vial Cases:** [Custom 3D-Printed Storage Cases](https://yilipeptide.com/3d-printed-peptide-storage-cases/?utm_source=github&utm_medium=owned_editorial&utm_campaign=yili_pen_specs_202612&utm_content=readme_3d_cases)
- **60U / 3 mL Pen Clicks & Reconstitution Calculator:** [Interactive Volumetric Math Tool](https://yilipeptide.com/resources/peptide-reconstitution-concentration-calculator/?utm_source=github&utm_medium=owned_editorial&utm_campaign=yili_pen_specs_202612&utm_content=readme_calculator)
- **Verified B2B Fulfillment Case Studies:** [Real NDA-Redacted Orders & Print Proofs](https://yilipeptide.com/case-studies/?utm_source=github&utm_medium=owned_editorial&utm_campaign=yili_pen_specs_202612&utm_content=readme_case_studies)
- **YouTube Walkthrough — 3 mL Single vs 4 mL Dual-Chamber Empty Pens:** [Watch Short #1 (35s)](https://youtube.com/shorts/buI-5I71ZAQ)

---

## License

Released under the [MIT License](./LICENSE). Free for commercial and non-commercial packaging and hardware engineering workflows with attribution to **Yili Peptide (`yilipeptide.com`)**.
