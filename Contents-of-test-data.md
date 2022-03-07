Exported with `geant-exporter-cat ../test/io/data/geant-exporter-data.root > out.md`.


# Particles

| Name              | PDG Code    | Mass [MeV] | Charge [e] | Decay [1/s] |
| ----------------- | ----------- | ---------- | ---------- | ----------- |
| gamma             | 22          | 0          | 0          | 0           |
| e-                | 11          | 0.510999   | -1         | 0           |
| e+                | -11         | 0.510999   | 1          | 0           |
| proton            | 2212        | 938.272    | 1          | 0           |

info: Loaded 4 elements

# Elements

| Element ID | Name | Atomic number | Mass (AMU) |
| ---------- | ---- | ------------- | ---------- |
| 0          | Fe   | 26            | 55.8       |
| 1          | Cr   | 24            | 52         |
| 2          | Ni   | 28            | 58.7       |
| 3          | H    | 1             | 1.01       |

info: Loaded 2 materials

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
|             |                                 | proton: 0.100000, 0.100000      |
| 1           | G4_STAINLESS-STEEL              | e+: 1.228088, 0.100000          |
|             |                                 | e-: 1.313453, 0.100000          |
|             |                                 | gamma: 0.020923, 0.100000       |
|             |                                 | proton: 0.100000, 0.100000      |

info: Loaded 10 processes

# Processes

| Process        | Particle      | Models                    | Tables                          |
| -------------- | ------------- | ------------------------- | ------------------------------- |
| e_ioni         | e+            | moller_bhabha             | dedx, range, lambda             |
| e_brems        | e+            | e_brems_sb                | lambda                          |
| msc            | e+            | urban_msc                 | lambda                          |
| e_ioni         | e-            | moller_bhabha             | dedx, range, lambda             |
| e_brems        | e-            | e_brems_sb                | lambda                          |
| msc            | e-            | urban_msc                 | lambda                          |
| compton        | gamma         | klein_nishina             | lambda, lambda_prim             |
| photoelectric  | gamma         | livermore_photoelectric   | lambda_prim                     |
| rayleigh       | gamma         | livermore_rayleigh        | lambda, lambda_prim             |
| conversion     | gamma         | bethe_heitler             | lambda                          |

## e+ e_ioni

Models: moller_bhabha

### Microscopic cross-sections

moller_bhabha

- G4_Galactic

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| H             | 12    | (0.00099     , 6.05e-21    ) -> (1e+08       , 2.58e-22    ) |

- G4_STAINLESS-STEEL

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 9     | (1.23        , 3.4e-24     ) -> (1e+08       , 5.4e-24     ) |
| Cr            | 9     | (1.23        , 3.14e-24    ) -> (1e+08       , 4.98e-24    ) |
| Ni            | 9     | (1.23        , 3.67e-24    ) -> (1e+08       , 5.81e-24    ) |

------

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

Models: e_brems_sb

### Microscopic cross-sections

e_brems_sb

- G4_Galactic

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| H             | 7     | (0.00099     , 2.42e-25    ) -> (1e+03       , 2.42e-25    ) |

- G4_STAINLESS-STEEL

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 3     | (1.23        , 1.02e-24    ) -> (1e+03       , 1.02e-24    ) |
| Cr            | 3     | (1.23        , 8.69e-25    ) -> (1e+03       , 8.69e-25    ) |
| Ni            | 3     | (1.23        , 1.17e-24    ) -> (1e+03       , 1.17e-24    ) |

------

### Macroscopic cross-sections

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 78    | (0.00099     , 0           ) -> (1e+08       , 5.42e-26    ) |
| log           | 69    | (0.0209      , 0           ) -> (1e+08       , 6.6         ) |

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

moller_bhabha

- G4_Galactic

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| H             | 12    | (0.00099     , 4.58e-21    ) -> (1e+08       , 2.58e-22    ) |

- G4_STAINLESS-STEEL

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 9     | (1.31        , 4.58e-24    ) -> (1e+08       , 5.05e-24    ) |
| Cr            | 9     | (1.31        , 4.22e-24    ) -> (1e+08       , 4.66e-24    ) |
| Ni            | 9     | (1.31        , 4.93e-24    ) -> (1e+08       , 5.44e-24    ) |

------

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

Models: e_brems_sb

### Microscopic cross-sections

e_brems_sb

- G4_Galactic

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| H             | 7     | (0.00099     , 2.5e-25     ) -> (1e+03       , 2.5e-25     ) |

- G4_STAINLESS-STEEL

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 3     | (1.31        , 1.3e-24     ) -> (1e+03       , 1.3e-24     ) |
| Cr            | 3     | (1.31        , 1.1e-24     ) -> (1e+03       , 1.1e-24     ) |
| Ni            | 3     | (1.31        , 1.52e-24    ) -> (1e+03       , 1.52e-24    ) |

------

### Macroscopic cross-sections

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 78    | (0.00099     , 0           ) -> (1e+08       , 5.42e-26    ) |
| log           | 69    | (0.0209      , 0           ) -> (1e+08       , 6.6         ) |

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
| H             | 12    | (0.00099     , 8.9e-26     ) -> (1e+08       , 2.8e-32     ) |

- G4_STAINLESS-STEEL

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 11    | (0.0209      , 1.13e-23    ) -> (1e+08       , 7.3e-31     ) |
| Cr            | 11    | (0.0209      , 1.06e-23    ) -> (1e+08       , 6.74e-31    ) |
| Ni            | 11    | (0.0209      , 1.19e-23    ) -> (1e+08       , 7.86e-31    ) |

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

livermore_photoelectric

- G4_Galactic

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| H             | 12    | (0.00099     , 1.18e-23    ) -> (1e+08       , 7.74e-42    ) |

- G4_STAINLESS-STEEL

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 11    | (0.0209      , 2.06e-21    ) -> (1e+08       , 9.53e-35    ) |
| Cr            | 11    | (0.0209      , 1.52e-21    ) -> (1e+08       , 6.63e-35    ) |
| Ni            | 11    | (0.0209      , 2.72e-21    ) -> (1e+08       , 1.33e-34    ) |

------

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
| H             | 12    | (0.00099     , 5.88e-25    ) -> (1e+08       , 4.63e-46    ) |

- G4_STAINLESS-STEEL

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 11    | (0.0209      , 4.77e-23    ) -> (1e+08       , 4.04e-42    ) |
| Cr            | 11    | (0.0209      , 3.9e-23     ) -> (1e+08       , 3.26e-42    ) |
| Ni            | 11    | (0.0209      , 5.78e-23    ) -> (1e+08       , 4.96e-42    ) |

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

Models: bethe_heitler

### Microscopic cross-sections

bethe_heitler

- G4_Galactic

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| H             | 9     | (1.02        , 3.28e-27    ) -> (1e+08       , 3.06e-25    ) |

- G4_STAINLESS-STEEL

| Element       | Size  | Endpoints (MeV, cm^2) |
| ------------- | ----- | ------------------------------------------------------------ |
| Fe            | 9     | (1.02        , 1.46e-24    ) -> (1e+08       , 5.92e-24    ) |
| Cr            | 9     | (1.02        , 1.25e-24    ) -> (1e+08       , 4.97e-24    ) |
| Ni            | 9     | (1.02        , 1.69e-24    ) -> (1e+08       , 7.03e-24    ) |

------

### Macroscopic cross-sections

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 147   | (1.02        , 0           ) -> (1e+08       , 1.83e-26    ) |
| log           | 147   | (1.02        , 0           ) -> (1e+08       , 0.508       ) |

info: Loaded 5 volumes

# Volumes

| Volume ID | Material ID | Solid Name                           | Material Name               |
| --------- | ----------- | ------------------------------------ | --------------------------- |
| 0         | 1           | box                                  | G4_STAINLESS-STEEL          |
| 1         | 1           | boxReplica                           | G4_STAINLESS-STEEL          |
| 2         | 1           | boxReplica2                          | G4_STAINLESS-STEEL          |
| 3         | 1           | boxReplica3                          | G4_STAINLESS-STEEL          |
| 4         | 0           | World                                | G4_Galactic                 |