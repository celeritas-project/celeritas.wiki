Exported with `geant-exporter-cat ../test/io/data/geant-exporter-data.root > out.md`.


# Particles

| Name              | PDG Code    | Mass [MeV] | Charge [e] | Decay [1/s] |
| ----------------- | ----------- | ---------- | ---------- | ----------- |
| gamma             | 22          | 0          | 0          | 0           |
| e-                | 11          | 0.510999   | -1         | 0           |
| e+                | -11         | 0.510999   | 1          | 0           |


# Elements

| Element ID | Name | Atomic number | Mass (AMU) |
| ---------- | ---- | ------------- | ---------- |
| 0          | Fe   | 26            | 55.8       |
| 1          | Cr   | 24            | 52         |
| 2          | Ni   | 28            | 58.7       |
| 3          | H    | 1             | 1.01       |


# Materials

| Material ID | Name                            | Composition                     |
| ----------- | ------------------------------- | ------------------------------- |
| 0           | G4_Galactic                     | H                               |
| 1           | G4_STAINLESS-STEEL              | Fe, Cr, Ni                      |


## Cutoffs per material

| Material ID | Name                            | Cutoffs [MeV, cm]               |
| ----------- | ------------------------------- | ------------------------------- |
| 0           | G4_Galactic                     | e+: 0.000990, 0.100000          |
|             |                                 | e-: 0.000990, 0.100000          |
|             |                                 | gamma: 0.000990, 0.100000       |
| 1           | G4_STAINLESS-STEEL              | e+: 1.228088, 0.100000          |
|             |                                 | e-: 1.313453, 0.100000          |
|             |                                 | gamma: 0.020923, 0.100000       |


# Processes

| Process        | Particle      | Models                    | Tables                          |
| -------------- | ------------- | ------------------------- | ------------------------------- |
| e_ioni         | e+            | moller_bhabha             | dedx, range, lambda             |
| e_brems        | e+            | e_brems_sb, e_brems_lpm   | lambda                          |
| msc            | e+            | urban_msc                 | lambda                          |
| e_ioni         | e-            | moller_bhabha             | dedx, range, lambda             |
| e_brems        | e-            | e_brems_sb, e_brems_lpm   | lambda                          |
| msc            | e-            | urban_msc                 | lambda                          |
| compton        | gamma         | klein_nishina             | lambda, lambda_prim             |
| photoelectric  | gamma         | livermore_photoelectric   | lambda_prim                     |
| rayleigh       | gamma         | livermore_rayleigh        | lambda, lambda_prim             |
| conversion     | gamma         | bethe_heitler_lpm         | lambda                          |

## e+ e_ioni

Models: moller_bhabha

### Microscopic cross-sections

### Macroscopic cross-sections

------

dedx:

| Type          | Size  | Endpoints (MeV, MeV/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 85    | (0.0001      , 1.54e-22    ) -> (1e+08       , 7.88e-25    ) |
| log           | 85    | (0.0001      , 1.11e+03    ) -> (1e+08       , 11.4        ) |

------

range:

| Type          | Size  | Endpoints (MeV, cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 85    | (0.0001      , 1.3e+18     ) -> (1e+08       , 1.32e+32    ) |
| log           | 85    | (0.0001      , 1.8e-07     ) -> (1e+08       , 8.79e+06    ) |

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 78    | (0.00099     , 0           ) -> (1e+08       , 1.54e-23    ) |
| log           | 56    | (1.31        , 0           ) -> (1e+08       , 0.436       ) |

## e+ e_brems

Models: e_brems_sb, e_brems_lpm

### Microscopic cross-sections

e_brems_sb

- G4_Galactic

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 6     | (0.001       , 3.06e-30    ) -> (1e+03       , 5.34e-25    ) |

- G4_STAINLESS-STEEL

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 5     | (0.0209      , 1.7e-23     ) -> (1e+03       , 7.73e-23    ) |
| Cr            | 5     | (0.0209      , 1.46e-23    ) -> (1e+03       , 6.67e-23    ) |
| Ni            | 5     | (0.0209      , 1.96e-23    ) -> (1e+03       , 8.84e-23    ) |

------

e_brems_lpm

- G4_Galactic

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 5     | (1e+03       , 4.65e-25    ) -> (1e+08       , 8.7e-25     ) |

- G4_STAINLESS-STEEL

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 5     | (1e+03       , 7.71e-23    ) -> (1e+08       , 1.43e-23    ) |
| Cr            | 5     | (1e+03       , 6.64e-23    ) -> (1e+08       , 1.23e-23    ) |
| Ni            | 5     | (1e+03       , 8.84e-23    ) -> (1e+08       , 1.65e-23    ) |

------

### Macroscopic cross-sections

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 78    | (0.00099     , 0           ) -> (1e+08       , 5.2e-26     ) |
| log           | 69    | (0.0209      , 0           ) -> (1e+08       , 1.23        ) |

## e+ msc

Models: urban_msc

### Microscopic cross-sections

### Macroscopic cross-sections

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 43    | (0.0001      , 3.65e-27    ) -> (100         , 1.4e-25     ) |
| log           | 43    | (0.0001      , 0.092       ) -> (100         , 129         ) |

## e- e_ioni

Models: moller_bhabha

### Microscopic cross-sections

### Macroscopic cross-sections

------

dedx:

| Type          | Size  | Endpoints (MeV, MeV/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 85    | (0.0001      , 1.28e-22    ) -> (1e+08       , 7.88e-25    ) |
| log           | 85    | (0.0001      , 840         ) -> (1e+08       , 11.4        ) |

------

range:

| Type          | Size  | Endpoints (MeV, cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 85    | (0.0001      , 1.57e+18    ) -> (1e+08       , 1.32e+32    ) |
| log           | 85    | (0.0001      , 2.38e-07    ) -> (1e+08       , 8.79e+06    ) |

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 76    | (0.00198     , 0           ) -> (1e+08       , 1.54e-23    ) |
| log           | 54    | (2.63        , 0           ) -> (1e+08       , 0.436       ) |

## e- e_brems

Models: e_brems_sb, e_brems_lpm

### Microscopic cross-sections

e_brems_sb

- G4_Galactic

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 6     | (0.001       , 1.12e-26    ) -> (1e+03       , 5.34e-25    ) |

- G4_STAINLESS-STEEL

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 5     | (0.0209      , 1.99e-23    ) -> (1e+03       , 7.73e-23    ) |
| Cr            | 5     | (0.0209      , 1.68e-23    ) -> (1e+03       , 6.67e-23    ) |
| Ni            | 5     | (0.0209      , 2.32e-23    ) -> (1e+03       , 8.84e-23    ) |

------

e_brems_lpm

- G4_Galactic

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 5     | (1e+03       , 4.65e-25    ) -> (1e+08       , 8.7e-25     ) |

- G4_STAINLESS-STEEL

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 5     | (1e+03       , 7.71e-23    ) -> (1e+08       , 1.43e-23    ) |
| Cr            | 5     | (1e+03       , 6.64e-23    ) -> (1e+08       , 1.23e-23    ) |
| Ni            | 5     | (1e+03       , 8.84e-23    ) -> (1e+08       , 1.65e-23    ) |

------

### Macroscopic cross-sections

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 78    | (0.00099     , 0           ) -> (1e+08       , 5.2e-26     ) |
| log           | 69    | (0.0209      , 0           ) -> (1e+08       , 1.23        ) |

## e- msc

Models: urban_msc

### Microscopic cross-sections

### Macroscopic cross-sections

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 43    | (0.0001      , 6.41e-27    ) -> (100         , 1.4e-25     ) |
| log           | 43    | (0.0001      , 0.238       ) -> (100         , 129         ) |

## gamma compton

Models: klein_nishina

### Microscopic cross-sections

klein_nishina

- G4_Galactic

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 13    | (0.0001      , 8.99e-26    ) -> (1e+08       , 2.8e-32     ) |

- G4_STAINLESS-STEEL

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 13    | (0.0001      , 1.01e-24    ) -> (1e+08       , 7.3e-31     ) |
| Cr            | 13    | (0.0001      , 9.64e-25    ) -> (1e+08       , 6.74e-31    ) |
| Ni            | 13    | (0.0001      , 1.04e-24    ) -> (1e+08       , 7.86e-31    ) |

------

### Macroscopic cross-sections

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 29    | (0.0001      , 0           ) -> (1           , 1.27e-26    ) |
| log           | 29    | (0.0001      , 0           ) -> (1           , 0.477       ) |

------

lambda_prim:

| Type          | Size  | Endpoints (MeV, 1/cm-MeV) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 57    | (1           , 1.27e-26    ) -> (1e+08       , 1.68e-25    ) |
| log           | 57    | (1           , 0.477       ) -> (1e+08       , 6.3         ) |

## gamma photoelectric

Models: livermore_photoelectric

### Microscopic cross-sections

### Macroscopic cross-sections

------

lambda_prim:

| Type          | Size  | Endpoints (MeV, 1/cm-MeV) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 62    | (0.2         , 1.95e-33    ) -> (1e+08       , 4.62e-35    ) |
| log           | 62    | (0.2         , 0.0386      ) -> (1e+08       , 0.00081     ) |

## gamma rayleigh

Models: livermore_rayleigh

### Microscopic cross-sections

livermore_rayleigh

- G4_Galactic

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 13    | (0.0001      , 7.26e-25    ) -> (1e+08       , 4.63e-46    ) |

- G4_STAINLESS-STEEL

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 13    | (0.0001      , 1.11e-22    ) -> (1e+08       , 4.04e-42    ) |
| Cr            | 13    | (0.0001      , 9.13e-23    ) -> (1e+08       , 3.26e-42    ) |
| Ni            | 13    | (0.0001      , 1.22e-22    ) -> (1e+08       , 4.96e-42    ) |

------

### Macroscopic cross-sections

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 22    | (0.0001      , 4.33e-26    ) -> (0.1         , 2.76e-29    ) |
| log           | 22    | (0.0001      , 9.42        ) -> (0.1         , 0.301       ) |

------

lambda_prim:

| Type          | Size  | Endpoints (MeV, 1/cm-MeV) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 64    | (0.1         , 2.76e-30    ) -> (1e+08       , 2.76e-39    ) |
| log           | 64    | (0.1         , 0.0301      ) -> (1e+08       , 3.46e-11    ) |

## gamma conversion

Models: bethe_heitler_lpm

### Microscopic cross-sections

bethe_heitler_lpm

- G4_Galactic

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 9     | (1.02        , 3.28e-27    ) -> (1e+08       , 1.97e-26    ) |

- G4_STAINLESS-STEEL

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 9     | (1.02        , 1.46e-24    ) -> (1e+08       , 4.5e-24     ) |
| Cr            | 9     | (1.02        , 1.25e-24    ) -> (1e+08       , 3.88e-24    ) |
| Ni            | 9     | (1.02        , 1.69e-24    ) -> (1e+08       , 5.16e-24    ) |

------

### Macroscopic cross-sections

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 147   | (1.02        , 0           ) -> (1e+08       , 1.18e-27    ) |
| log           | 147   | (1.02        , 0           ) -> (1e+08       , 0.386       ) |


# Volumes

| Volume ID | Volume name                          | Material ID | Material Name               |
| --------- | ------------------------------------ | ----------- | --------------------------- |
| 0         | box0x125555be0                       | 1           | G4_STAINLESS-STEEL          |
| 1         | box0x125556d20                       | 1           | G4_STAINLESS-STEEL          |
| 2         | box0x125557160                       | 1           | G4_STAINLESS-STEEL          |
| 3         | box0x1255575a0                       | 1           | G4_STAINLESS-STEEL          |
| 4         | World0x125555f10                     | 0           | G4_Galactic                 |


# EM parameters

| EM parameter       | Value   |
| ------------------ | ------- |
| energy_loss_fluct  | 1       |
| lpm                | 1       |
| integral_approach  | 1       |
| linear_loss_limit  | 0.01    |
| bins_per_decade    | 7       |
| min_table_energy   | 0.0001  |
| max_table_energy   | 1e+08   |


# Seltzer-Berger data

| Atomic number | Endpoints (x, y, value [mb]) |
| ------------- | ---------------------------------------------------------- |
| 1             | (-6.91  , 1e-12  , 7.85   ) -> (9.21   , 1      , 0.0469 ) |
| 24            | (-6.91  , 1e-12  , 2.34   ) -> (9.21   , 1      , 0.718  ) |
| 26            | (-6.91  , 1e-12  , 2.18   ) -> (9.21   , 1      , 0.749  ) |
| 28            | (-6.91  , 1e-12  , 2.05   ) -> (9.21   , 1      , 0.777  ) |


# Livermore PE data

| Atomic number | Thresholds (low, high) [MeV] | Subshell size |
| ------------- | ---------------------------- | ------------- |
| 1             | (0.00537     , 0.061       ) | 1             |
| 24            | (0.00615     , 0.0617      ) | 10            |
| 26            | (0.00708     , 0.0617      ) | 10            |
| 28            | (0.0083      , 0.0596      ) | 10            |


# Atomic relaxation data

| Atomic number | Subshell size |
| ------------- | ------------- |
| 1             | 0             |
| 24            | 7             |
| 26            | 7             |
| 28            | 7             |
