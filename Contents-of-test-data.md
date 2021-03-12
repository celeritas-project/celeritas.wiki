Exported with `geant-exporter-cat ../test/io/data/geant-exporter-data.root > out.md`.

# Particles

| Name              | PDG Code    | Mass [MeV] | Charge [e] | Decay [1/s] |
| ----------------- | ----------- | ---------- | ---------- | ----------- |
| gamma             | 22          | 0          | 0          | 0           |
| e-                | 11          | 0.510999   | -1         | 0           |
| e+                | -11         | 0.510999   | 1          | 0           |
| mu-               | 13          | 105.658    | -1         | 4.55e+05    |
| mu+               | -13         | 105.658    | 1          | 4.55e+05    |
| pi+               | 211         | 139.57     | 1          | 3.84e+07    |
| pi-               | -211        | 139.57     | -1         | 3.84e+07    |
| kaon+             | 321         | 493.677    | 1          | 8.08e+07    |
| kaon-             | -321        | 493.677    | -1         | 8.08e+07    |
| proton            | 2212        | 938.272    | 1          | 0           |
| anti_proton       | -2212       | 938.272    | -1         | 0           |
| deuteron          | 1000010020  | 1875.61    | 1          | 0           |
| anti_deuteron     | -1000010020 | 1875.61    | -1         | 0           |
| He3               | 1000020030  | 2808.39    | 2          | 0           |
| anti_He3          | -1000020030 | 2808.39    | -2         | 0           |
| triton            | 1000010030  | 2808.92    | 1          | 0           |
| anti_triton       | -1000010030 | 2808.92    | -1         | 0           |
| alpha             | 1000020040  | 3727.38    | 2          | 0           |
| anti_alpha        | -1000020040 | 3727.38    | -2         | 0           |

# Processes

| Process        | Particle      | Models                   | Tables                   |
| -------------- | ------------- | ------------------------ | ------------------------ |
| photoelectric  | gamma         | livermore_photoelectric  | lambda_prim              |
| compton        | gamma         | klein_nishina            | lambda, lambda_prim      |
| conversion     | gamma         | bethe_heitler_lpm        | lambda                   |
| rayleigh       | gamma         | livermore_rayleigh       | lambda, lambda_prim      |
| msc            | e-            | urban_msc, wentzel_VI_uni | lambda, lambda           |
| coulomb_scat   | e-            | e_coulomb_scattering     | lambda                   |
| e_ioni         | e-            | moller_bhabha            | dedx, range, lambda      |
| e_brem         | e-            | e_brem_sb, e_brem_lpm    | dedx, lambda             |
| msc            | e+            | urban_msc, wentzel_VI_uni | lambda, lambda           |
| coulomb_scat   | e+            | e_coulomb_scattering     | lambda                   |
| e_ioni         | e+            | moller_bhabha            | dedx, range, lambda      |
| e_brem         | e+            | e_brem_sb, e_brem_lpm    | dedx, lambda             |
| annihilation   | e+            | e_plus_to_gg             |                          |

## gamma photoelectric

Models: livermore_photoelectric

------

lambda_prim:

| Type          | Size  | Endpoints (MeV, 1/cm-MeV) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 62    | (0.2         , 1.95e-33    ) -> (1e+08       , 4.62e-35    ) |
| log           | 62    | (0.2         , 0.0386      ) -> (1e+08       , 0.00081     ) |

## gamma compton

Models: klein_nishina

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

## gamma conversion

Models: bethe_heitler_lpm

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 147   | (1.02        , 0           ) -> (1e+08       , 1.18e-27    ) |
| log           | 147   | (1.02        , 0           ) -> (1e+08       , 0.386       ) |

## gamma rayleigh

Models: livermore_rayleigh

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

## e- msc

Models: urban_msc, wentzel_VI_uni

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 43    | (0.0001      , 6.41e-27    ) -> (100         , 1.4e-25     ) |
| log           | 43    | (0.0001      , 0.238       ) -> (100         , 129         ) |

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 43    | (100         , 1.51e-25    ) -> (1e+08       , 1.6e-25     ) |
| log           | 43    | (100         , 115         ) -> (1e+08       , 117         ) |

## e- coulomb_scat

Models: e_coulomb_scattering

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 43    | (100         , 1.67e-32    ) -> (1e+08       , 4.02e-31    ) |
| log           | 43    | (100         , 0.00597     ) -> (1e+08       , 0.00639     ) |

## e- e_ioni

Models: moller_bhabha

------

dedx:

| Type          | Size  | Endpoints (MeV, MeV/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 85    | (0.0001      , 1.28e-22    ) -> (1e+08       , 7.88e-25    ) |
| log           | 85    | (0.0001      , 840         ) -> (1e+08       , 11.2        ) |

------

range:

| Type          | Size  | Endpoints (MeV, cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 85    | (0.0001      , 1.57e+18    ) -> (1e+08       , 1.32e+32    ) |
| log           | 85    | (0.0001      , 2.38e-07    ) -> (1e+08       , 8.92e+06    ) |

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 76    | (0.00198     , 0           ) -> (1e+08       , 1.54e-23    ) |
| log           | 55    | (1.94        , 0           ) -> (1e+08       , 0.59        ) |

## e- e_brem

Models: e_brem_sb, e_brem_lpm

------

dedx:

| Type          | Size  | Endpoints (MeV, MeV/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 85    | (0.0001      , 9.36e-29    ) -> (1e+08       , 2.08e-30    ) |
| log           | 85    | (0.0001      , 0.0169      ) -> (1e+08       , 1.15e-14    ) |

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 78    | (0.00099     , 0           ) -> (1e+08       , 5.2e-26     ) |
| log           | 69    | (0.0173      , 0           ) -> (1e+08       , 1.23        ) |

## e+ msc

Models: urban_msc, wentzel_VI_uni

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 43    | (0.0001      , 3.65e-27    ) -> (100         , 1.4e-25     ) |
| log           | 43    | (0.0001      , 0.092       ) -> (100         , 129         ) |

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 43    | (100         , 1.51e-25    ) -> (1e+08       , 1.6e-25     ) |
| log           | 43    | (100         , 115         ) -> (1e+08       , 117         ) |

## e+ coulomb_scat

Models: e_coulomb_scattering

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 43    | (100         , 1.67e-32    ) -> (1e+08       , 4.02e-31    ) |
| log           | 43    | (100         , 0.00526     ) -> (1e+08       , 0.00563     ) |

## e+ e_ioni

Models: moller_bhabha

------

dedx:

| Type          | Size  | Endpoints (MeV, MeV/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 85    | (0.0001      , 1.54e-22    ) -> (1e+08       , 7.88e-25    ) |
| log           | 85    | (0.0001      , 1.11e+03    ) -> (1e+08       , 11.2        ) |

------

range:

| Type          | Size  | Endpoints (MeV, cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 85    | (0.0001      , 1.3e+18     ) -> (1e+08       , 1.32e+32    ) |
| log           | 85    | (0.0001      , 1.8e-07     ) -> (1e+08       , 8.92e+06    ) |

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 78    | (0.00099     , 0           ) -> (1e+08       , 1.54e-23    ) |
| log           | 57    | (0.971       , 0           ) -> (1e+08       , 0.59        ) |

## e+ e_brem

Models: e_brem_sb, e_brem_lpm

------

dedx:

| Type          | Size  | Endpoints (MeV, MeV/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 85    | (0.0001      , 4.44e-29    ) -> (1e+08       , 2.08e-30    ) |
| log           | 85    | (0.0001      , 6.05e-06    ) -> (1e+08       , 1.15e-14    ) |

------

lambda:

| Type          | Size  | Endpoints (MeV, 1/cm) |
| ------------- | ----- | ------------------------------------------------------------ |
| log           | 78    | (0.00099     , 0           ) -> (1e+08       , 5.2e-26     ) |
| log           | 69    | (0.0173      , 0           ) -> (1e+08       , 1.23        ) |

## e+ annihilation

Models: e_plus_to_gg

# GDML properties

## Elements

| Element ID | Name | Atomic number | Mass (AMU) |
| ---------- | ---- | ------------- | ---------- |
| 0          | Fe   | 26            | 55.8       |
| 1          | Cr   | 24            | 52         |
| 2          | Ni   | 28            | 58.7       |
| 3          | H    | 1             | 1.01       |

## Materials

| Material ID | Name                            | Composition                     |
| ----------- | ------------------------------- | ------------------------------- |
| 0           | G4_Galactic                     | H                               |
| 1           | G4_STAINLESS-STEEL              | Fe, Cr, Ni                      |

## Cutoffs per material

| Material ID | Name                            | Cutoffs [MeV, cm]               |
| ----------- | ------------------------------- | ------------------------------- |
| 0           | G4_Galactic                     | e+: 0.000990, 0.070000          |
|             |                                 | e-: 0.000990, 0.070000          |
|             |                                 | gamma: 0.000990, 0.070000       |
|             |                                 | proton: 0.070000, 0.070000      |
| 1           | G4_STAINLESS-STEEL              | e+: 0.917488, 0.070000          |
|             |                                 | e-: 0.967990, 0.070000          |
|             |                                 | gamma: 0.017286, 0.070000       |
|             |                                 | proton: 0.070000, 0.070000      |

## Volumes

| Volume ID | Material ID | Solid Name                           | Material Name               |
| --------- | ----------- | ------------------------------------ | --------------------------- |
| 0         | 1           | box                                  | G4_STAINLESS-STEEL          |
| 1         | 1           | boxReplica                           | G4_STAINLESS-STEEL          |
| 2         | 1           | boxReplica2                          | G4_STAINLESS-STEEL          |
| 3         | 1           | boxReplica3                          | G4_STAINLESS-STEEL          |
| 4         | 0           | World                                | G4_Galactic                 |