# Pediatric liver / spleen / kidney length reference data

Source: Konuş ÖL, Özdemir A, Akkaya A, Erbaş G, Çelik H, Işık S. Normal liver, spleen,
and kidney dimensions in neonates, infants, and children: evaluation with sonography.
AJR Am J Roentgenol 1998;171:1693-1698. Transcribed from Tables 4-7.

Files (one row per age/height group, 11 groups each):
- konus_liver_right_lobe.csv  (Table 4, longitudinal right lobe of liver)
- konus_spleen.csv            (Table 5)
- konus_kidney_right.csv      (Table 6)
- konus_kidney_left.csv       (Table 7)

Columns (all lengths in mm, height in cm, age in months):
height_min_cm, height_max_cm  body-height range of the group
n                             number of subjects
age_min_mo, age_max_mo        age range of the group
mean_mm, sd_mm                mean and SD of organ length
min_mm, max_mm                observed min and max
p5_mm, p95_mm                 5th and 95th percentiles
lower_limit_mm, upper_limit_mm  authors' "suggested limits of normal"

Notes for building the calculator:
- The age groups have gaps as published: 10-11 months and 31-35 months belong to no group.
  The calculator has to decide how to handle these (e.g. nearest group, or interpolate).
- Height ranges overlap between groups, so looking up by height can match two groups.
  The paper found height correlated best with organ length.
- Spleen and kidney tables start at 48 cm height; the liver table starts at 47 cm.
  The liver/kidney 8th group is 124-149 cm; the spleen 8th group is 125-149 cm. These are as printed.
- Oldest group ends at 200 months (~16.7 years).
