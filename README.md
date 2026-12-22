# 💧 HydroShift Max

**A compact wall-mounted hybrid acoustophoretic, filtration and UV-C water treatment architecture for microplastic reduction**

> ⚠️ **Status:** theoretical design and feasibility study. No physical prototype has been tested yet, so no removal or disinfection efficiency is claimed.

![HydroShift Max model](images/hydroshiftmax.jpg)

## 🔄 Treatment Sequence

```mermaid
flowchart TD
    A[Water inlet] --> B["Stage 1: Acoustic separation<br/>3 piezoelectric transducers, 48 kHz"]
    B -->|5% concentrate| W[Waste branch]
    B -->|95% main stream| C["Stage 2: KDF-55-supported<br/>granular media"]
    C --> D[Fine prefilter / barrier]
    D --> E["Stage 3: UV-C / UV-LED<br/>disinfection"]
    E --> F[Treated water outlet]
```

## ⚙️ Design Parameters

| Parameter | Nominal value |
|---|---|
| Total flow rate | 0.50 L/min |
| Inlet diameter | 8 mm |
| Stage 1 chamber diameter | 60 mm |
| Stage 1 active length | 137.5 mm |
| Acoustic excitation | 48 kHz, 3 PZT elements |
| Waste stream | 5% of total flow |

## 📊 Theoretical Results

| Quantity | Calculated value |
|---|---|
| Inlet velocity | 0.166 m/s |
| Inlet Reynolds number | 1.33 × 10³ |
| Chamber mean velocity | 2.95 mm/s |
| Acoustic-zone residence time | 46.6 s |
| Acoustic wavelength | 31.25 mm |
| Waste / main stream flow | 0.025 / 0.475 L/min |
| Interstitial velocity (porosity 0.42) | 6.67 mm/s |
| Illustrative UV fluence (2.0 mW/cm², 21.25 s) | 42.5 mJ/cm² |

## 🧪 Future Work

- Build a physical prototype
- Measure particle concentration at inlet, waste and outlet
- Record pressure drop, fouling and retention for the media and fine barrier
- Map UV fluence and run microbial challenge tests
- Measure energy use and repeatability of the full system

## 📄 Publication

Presented at the 6th International Conference on Innovations in IoT, Robotics & Automation (IIRA 6.0), MIT Moradabad, October 2026.

**Authors:** S. Balasubramani, G. Veerappan, D. Pritima, Naveen Kumar P, Naveen Thiyagarajan, Senthalir S, Varshini S

Department of Mechatronics Engineering, Sri Krishna College of Engineering and Technology, Coimbatore

## 👩‍💻 My Role

CAD and system design
