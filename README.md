# U.S. Radiology Pricing & Federal Facility Data Methodology

Open methodology and October 2026 CMS benchmark datasets powering **[Radiology Practices](https://radiologypractices.com/)**, an independent U.S. imaging center directory and non-commercial patient price estimator built by Dr. Mark Bekhit, MBChB, FRANZCR.

## Live Tools
- **[U.S. Imaging Cost Estimator](https://radiologypractices.com/cost-estimator/)** — Compare freestanding imaging centers vs. hospital outpatient departments across 27 common CPT exams under Original Medicare, Medicare Advantage, private insurance (deductible/coinsurance/copay/OOP max), and self-pay.
- **[Hospital vs. Freestanding Imaging Prices](https://radiologypractices.com/hospital-vs-freestanding-imaging-prices/)** — Full 27-exam October 2026 CMS Medicare benchmark table and 50-state GPCI index.

## Open Data Files in This Repository
- `data/cpt-benchmarks-oct-2026.csv` — 27 common diagnostic imaging CPT codes (MRI, CT, PET/CT, ultrasound, X-ray, mammography, DEXA) with October 2026 CMS Physician Fee Schedule (RVU26D) global freestanding rates, OPPS Addendum B hospital outpatient facility fees, professional fees, and typical U.S. commercial/self-pay ranges.
- `data/state-gpci-2026.csv` — 50-state + DC Geographic Practice Cost Index (GPCI) factors from CMS 2026 PFS files.

## Primary Public Sources
1. **CMS Physician Fee Schedule (October 2026 RVU26D):** Global freestanding rates and professional component benchmarks, scaled by state GPCI on PFS components only.
2. **CMS Hospital Outpatient Prospective Payment System (OPPS, October 2026 Addendum B):** Hospital outpatient facility fee benchmarks and separate radiotracer billing notes (e.g., PET/CT).
3. **CMS NPPES National Provider Registry & CMS Hospital Compare:** Baseline U.S. radiology practice and hospital imaging department locations.
4. **FDA MQSA Certified Mammography Facilities:** Federal mammography certification records.
5. **No Surprises Act Good Faith Estimate (GFE) Rules:** Plain-English quote script guidance for self-pay/uninsured patients (including separate facility vs. radiologist bills).

## Editorial & Clinical Standards
- Free, non-commercial public reference — no paid clinic placements, ads, or sponsored rankings.
- Modalities are marked as confirmed/accredited only from explicit federal registry or official branch-level evidence; inferred/likely services are kept strictly separate.
- General cost and directory information only; not medical or billing advice.
