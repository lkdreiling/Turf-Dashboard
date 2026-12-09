# Turf Dashboard — Sources & Methodology

Every job window and calculation in the app cites one of these by number in brackets. The numbers below match the app's Sources list.

## Methods

* **Growth potential (GP):** GP = exp(−0.5 × ((T − To) / var)²) on the daily mean air temperature in °C; cool-season To 20 °C, var 5.5; warm-season To 31 °C, var 7 [4]. Shown as a 7-day average. Nitrogen per month is the annual target split by monthly normal GP [5].
* **GDD:** (Tmax + Tmin)/2 − base, no cap, negatives as 0. Base 32 °F and base 50 °F from February 15 for the Michigan State GDDTracker models [11]; base 50 °F from January 1 for insects [21]. Trinexapac-ethyl reapplication every 200 GDD base 0 °C = 360 GDD base 32 °F [19, 20].
* **Soils (v0.2.2):** field capacity and wilting point from Saxton & Rawls (2006) Table 3 at 2.5% organic matter [27], the same table as Irrigation Dashboard and Crop Dashboard. v0.2.1 and earlier used FAO-56 Table 19 midpoints (silt loam 1.68 in of usable water per foot, now 2.40). Sandy clay loam and sandy clay were added. Own soil numbers: choosing "My own numbers" takes sand %, clay % and organic matter % (default 2.5, limited to 0 to 8) and computes field capacity and wilting point with the Saxton & Rawls (2006) equations (Table 1, eq. 1 and 2: the same study as the texture table, which matches these equations to within about 0.01). The USDA texture triangle names the class, which supplies the hydrologic soil group.
* **Water balance:** FAO-56 root-zone depletion [1, 2], ET0 from Open-Meteo × monthly turf Kc [3]; p = 0.40 cool-season, 0.50 warm-season, adjusted by 0.04 × (5 − ETc mm) [2]; TR-55 curve numbers for open space in good condition (A 39, B 61, C 74, D 80) [26]. Starts full on January 1.
* **Disease models** (recorded and forecast days only; hourly humidity from Open-Meteo):
  * Dollar spot: logit = −11.4041 + 0.0894 × RH + 0.1932 × T (5-day means, °C), high at 20% or more, only when the 5-day mean is 10–35 °C [6].
  * Brown patch: E = −21.5 + 0.15 × RH + 1.4 × Tmin − 0.033 × Tmin² (°C), warning at 6 or more [7].
  * Pythium blight: Tmax > 30 °C, Tmin > 20 °C and ≥ 14 h at RH ≥ 90% on the same day [8, 10].
  * Gray leaf spot (simplified, estimate): daily mean ≥ 25 °C and ≥ 12 h at RH ≥ 90% [9, 10].
* **Soil temperature:** not measured; where a guide gives a soil temperature the app uses the 7-day mean air temperature, held for 5 days in a row (estimate).

## Regional pests (v0.3.0)

The app finds the state from the location (the State menu in the field form wins, then the ZIP or address lookup, then the place name, then the nearest state center for a typed latitude, longitude) and groups states into extension regions whose land-grant guides share most of the same pests:

| Region | States | Guides drawn on |
|---|---|---|
| Corn Belt | IA IL IN OH MO MN WI MI | Iowa State, Illinois, Purdue, Ohio State, Missouri, Minnesota, Wisconsin, Michigan State |
| Northern Plains | ND SD MT WY | NDSU, South Dakota State, Montana State, Wyoming |
| Central Plains | NE KS CO | Nebraska, K-State, Colorado State |
| Southern Plains | OK TX NM | Oklahoma State, Texas A&M, New Mexico State |
| Mid-South | AR LA MS TN KY | Arkansas, LSU, Mississippi State, Tennessee, Kentucky |
| Southeast | AL GA FL SC NC VA | Auburn, Georgia, Florida, Clemson, NC State, Virginia Tech |
| Northeast | PA NY NJ MD DE WV DC and New England | Penn State, Cornell, Rutgers, Maryland, UMass |
| Pacific Northwest | WA OR ID | Washington State, Oregon State, Idaho |
| Far West | CA NV UT AZ | UC IPM, Utah State, Nevada, Arizona |

Alaska, Hawaii and places outside the US show every pest. Hidden pests are counted under the red row with a link to show them.

Regional items: fall armyworm, Southern and Central Plains, Mid-South, Southeast [22]; annual bluegrass weevil (golf bentgrass and Poa annua), Northeast, Ohio, Virginia, North Carolina [30]; mole crickets (bermudagrass and zoysiagrass), Southeast, Louisiana, Mississippi, Texas [31]. The weather-driven disease models run everywhere.

## Estimates to check (Claude's reading of extension advice, not a published model)

* Annual bluegrass weevil: adult spray window 50 to 150 GDD base 50 °F from January 1 and larval window 350 to 550 (stand-ins for the forsythia half gold, half green and larvae-entering-soil cues in [30]).
* Mole crickets: June 1 to July 15 for young nymphs (from "June, early July" in [31]).
* Season bars for the disease models (dollar spot 7-day mean 50–95 °F; brown patch 7-day mean low ≥ 61 °F; Pythium low ≥ 66 °F and high ≥ 84 °F; gray leaf spot 7-day mean ≥ 75 °F).
* White grub curative window 2,000–2,600 GDD base 50 °F; preventive 400–1,000.
* Chinch bug window (7-day mean ≥ 75 °F); fall armyworm from mid-July to first frost.
* Warm-season seeding until 75 days before first frost; aeration until 45 days before.
* Bermudagrass ryegrass overseeding: opens when the 7-day mean falls to 77 °F (where cool- and warm-season GP cross) and runs 3 weeks.
* Snow mold window: 7-day mean falling from 45 °F to 35 °F, shown only where the January normal mean is below 28 °F.
* Large patch spring window: 7-day mean 55–65 °F.
* USGA sand root zone: field capacity 0.18, wilting point 0.05 (1.6 in usable water per foot).
* Rooting depths, mowing heights and annual nitrogen targets: middle of typical university ranges.

## References

1. Kirkham, M.B. (2023). Principles of Soil and Plant Water Relations, 3rd ed. Elsevier. Ch. 10 (field capacity, wilting point, available water) and ch. 28 (potential evapotranspiration).
2. Allen, R.G., Pereira, L.S., Raes, D., Smith, M. (1998). Crop evapotranspiration. FAO Irrigation and Drainage Paper 56. Table 19 (soil water) and Table 22 (turf: depletion fraction 0.40 cool-season, 0.50 warm-season; roots 0.5 to 1.0 m).
3. Meyer, J.L., Gibeault, V.A., Youngner, V.B. (1985). Irrigation of turfgrass below replacement of evapotranspiration as a means of water conservation: determining crop coefficient of turfgrasses. Proc. 5th International Turfgrass Research Conference, Avignon, pp. 357-364. Monthly values as tabled by the UC ANR Center for Landscape and Urban Horticulture (annual average 0.80 cool-season, 0.60 warm-season).
4. Gelernter, W., Stowell, L. (2005). Growth potential model for cool- and warm-season turf, introduced in Golf Course Management (PACE Turf), 2005. GP = exp(-0.5((T - To)/var)^2), To 20 C and var 5.5 (cool), To 31 C and var 7 (warm).
5. Woods, M.S. (2013). Using temperature to predict turfgrass growth potential (GP) and to estimate turfgrass nitrogen use. Asian Turfgrass Center (nitrogen in proportion to growth potential).
6. Smith, D.L., Kerns, J.P., Walker, N.R., Payne, A.F., Horvath, B., Inguagiato, J.C., Kaminski, J.E., Tomaso-Peterson, M., Koch, P.L. (2018). Development and validation of a weather-based warning system to advise fungicide applications to control dollar spot on turfgrass. PLoS ONE 13(3):e0194216. Logit = -11.4041 + 0.0894 RH + 0.1932 T (5-day means, C); 20% spray threshold; used only when the 5-day mean is 10 to 35 C (University of Wisconsin Turfgrass Diagnostic Lab).
7. Fidanza, M.A., Dernoeden, P.H., Grybauskas, A.P. (1996). Development and field validation of a brown patch warning model for perennial ryegrass turf. Phytopathology 86:385-390. E = -21.5 + 0.15 RH + 1.4 Tmin - 0.033 Tmin^2 (C); warning at E of 6 or more.
8. Nutter, F.W., Cole, H. Jr., Schein, R.D. (1983). Research disease forecasting system for warm weather Pythium blight of turfgrass. Plant Disease 67:1126-1128 (high above 30 C, then 14 h or more above 90% humidity with a low above 20 C).
9. Uddin, W., Serlemitsos, K., Viji, G. (2003). A temperature and leaf wetness duration-based model for prediction of gray leaf spot of perennial ryegrass turf. Phytopathology 93:336-343.
10. Sentelhas, P.C., Dalla Marta, A., Orlandini, S., Santos, E.A., Gillespie, T.J., Gleason, M.L. (2008). Suitability of relative humidity as an estimator of leaf wetness duration. Agricultural and Forest Meteorology 148:392-400 (hours at 90% humidity or more).
11. Michigan State University GDDTracker (gddtracker.msu.edu): GDD counted from February 15. Crabgrass preemergence 250 to 500 GDD base 32 F; Poa annua seedhead suppression with Proxy plus Primo 200 to 500 GDD base 32 F, second application 21 days later; early-season DMI for dollar spot 140 to 175 GDD base 50 F.
12. Purdue University Turfgrass Science. Use growing degree days to better time your applications (broadleaf timer, GDD base 50 F: ester 110 to 200, amine 200 to 600).
13. Purdue University Turfgrass Science. Fertilizing established cool-season lawns (AY-22) and broadleaf weed control in lawns: most nitrogen and the best broadleaf control in late summer and fall; light late-spring nitrogen; late-fall nitrogen while leaves are still green.
14. Purdue University Turfgrass Science. Establishing cool-season lawns from seed: late summer is the best time; spring is second choice. Core cultivation in spring and fall when the grass recovers quickly.
15. NC State Extension. Carolina Lawns (AG-69): fertilize warm-season grass after full green-up, stop about 6 weeks before the first fall frost; seed, sprig or sod warm-season grass in late spring and summer; aerate during active summer growth.
16. NC State Turf Pathology (2020). Time to treat for spring dead spot and large patch: start fungicide when fall soil temperature falls to 70 F (large patch: 5 days in a row), repeat 21 to 28 days later.
17. Kansas State University Turfgrass. Spring diseases in zoysiagrass and bermudagrass (large patch active in spring as soils warm through the 50s and 60s F).
18. NC State TurfFiles. Annual bluegrass control in warm-season turf (fall preemergence when soil temperature falls to about 70 F; not on areas to be overseeded).
19. Kreuser, W.C., Soldat, D.J. (2011). A growing degree day model to schedule trinexapac-ethyl applications on Agrostis stolonifera golf putting greens. Crop Science 51:2228-2236 (reapply every 200 GDD, base 0 C).
20. Brown, A. (2019). Growing degree-days optimize trinexapac-ethyl reapplications for ultradwarf bermudagrass putting greens. M.S. thesis, Auburn University (200 GDD base 0 C interval).
21. University of Wisconsin Vegetable Entomology. Japanese beetle (adults emerge near 1,000 GDD base 50 F).
22. Potter, D.A. (1998). Destructive Turfgrass Insects: Biology, Diagnosis, and Control. Ann Arbor Press (white grubs, chinch bugs, armyworms; grub thresholds of about 6 to 10 per square foot).
23. University of Wisconsin Turfgrass Diagnostic Lab. Snow mold: preventive fungicide in late fall before persistent snow cover.
24. Penn State Extension and Rutgers Cooperative Extension. Summer patch: preventive fungicide when soil at 2 in reaches about 65 F, repeated about 28 days later.
25. Turgeon, A.J. (2012). Turfgrass Management, 9th ed. Pearson (mowing heights by species and use; remove no more than one third of the leaf at a mowing).
26. USDA Soil Conservation Service (1986). Urban Hydrology for Small Watersheds, TR-55 (curve numbers for open space in good condition; hydrologic soil group by texture, Appendix A).
27. Saxton, K.E., Rawls, W.J. (2006). Soil water characteristic estimates by texture and organic matter for hydrologic solutions. Soil Science Society of America Journal 70:1569-1578.
28. USGA Green Section (2018). USGA Recommendations for a Method of Putting Green Construction (capillary porosity 15 to 25%).
29. Open-Meteo: ERA5 reanalysis (Hersbach et al., 2020, Quarterly Journal of the Royal Meteorological Society 146:1999-2049) for past weather, weather-model forecasts for 16 days, hourly humidity, and FAO-56 Penman-Monteith reference evapotranspiration.
30. McGraw, B. (2025). Annual Bluegrass Weevil. Penn State Extension (range from western North Carolina to Prince Edward Island and west to Ohio, with new finds farther west; adulticide when forsythia is half gold, half green; larvicide as larvae enter the soil).
31. Brandenburg, R., Billeisen, T. (2022). Mole Crickets in Turf. NC State TurfFiles (tawny and southern mole crickets on the Coastal Plain; treat while crickets are under 1/2 inch, June to early July).
32. USDA Agricultural Marketing Service. Pesticide Recordkeeping Program, 7 CFR Part 110 (restricted-use pesticide records for private applicators: within 14 days, kept 2 years). Used for the Records page checklist.
