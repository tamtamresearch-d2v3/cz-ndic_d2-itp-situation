# Schéma cz-ndic_d2-itp-status-v2.1

DATEX II 3.4, vstupní soubor `DATEXII_3_D2Payload.xsd`.

* Schéma vzniklo ve webtoolu DATEX II 3.4 z `sel/cz-ndic_d2-itp-status.sel` (11. 12. 2026) a obsahuje anotace z modelu.
* Výběr je zúžený na obsah, který se publikuje (7 produkčních snímků 30. 9. – 9. 12. 2026 a vzorek). Proti verzi 2.0
  je vypnuto 6 tříd (`AccessStatus`, `ThresholdConfiguration`, `StatusConfiguration`, `Thresholds`,
  `VehiclesOnSiteThresholds`, `HazardousMaterials`), 5 členů a 29 literálů. Ponechány jsou `statusDescription`,
  `measurementOrCalculationTime` a `feedDescription` (ve verzi 2.1 se neuvádí). Rozbor:
  `ndic-d2to3-interni/formaty/cz-ndic_d2-itp-status/README-zuzeni-profilu.md`.
* Verze 2.0 byla vygenerována z téhož výběru bez zúžení (tehdy `cz-ndic_d2-itp-situation.sel`, 15.–16. 11. 2023).
