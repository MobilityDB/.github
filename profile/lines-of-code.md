MobilityDB Ecosystem — Lines of Code
====================================

The size of each repository of the ecosystem, counted with [cloc](https://github.com/AlDanial/cloc)
1.98 on 2026-12-02 by [`tools/count_loc.sh`](../tools/count_loc.sh), on a fresh clone of its
default branch at the commit shown (`cloc --exclude-dir=.git .`, submodules not fetched). *Blank*,
*Comment* and *Code* are cloc's columns, and include the code generated from the MEOS catalog.
*Code w/o data* leaves out the CSV and JSON files (`--exclude-lang=CSV,JSON`), which are mostly
test fixtures, sample data and generated catalogs. *Main language* names the languages holding at
least a quarter of the code of the largest one.

| Repository | Commit | Files | Blank | Comment | Code | Code w/o data | Main language |
|---|---|---:|---:|---:|---:|---:|---|
| **Core** | | | | | | | |
| [MobilityDB](https://github.com/MobilityDB/MobilityDB) | `34515c4` 2026-12-02 | 2,544 | 104,554 | 326,675 | 1,429,095 | 1,034,620 | C, SQL |
| **Language bindings** | | | | | | | |
| [PyMEOS](https://github.com/MobilityDB/PyMEOS) | `5bb929a` 2026-11-30 | 178 | 9,895 | 16,475 | 36,652 | 36,652 | Python |
| [PyMEOS-CFFI](https://github.com/MobilityDB/PyMEOS-CFFI) | `877362d` 2026-12-01 | 26 | 11,254 | 490 | 45,208 | 45,208 | Python |
| [JMEOS](https://github.com/MobilityDB/JMEOS) | `8fc9314` 2026-12-02 | 191 | 7,907 | 19,588 | 31,033 | 31,033 | Java |
| [MEOS.NET](https://github.com/MobilityDB/MEOS.NET) | `22f1d4a` 2026-12-01 | 299 | 23,826 | 4,067 | 72,954 | 72,954 | C# |
| [MEOS.js](https://github.com/MobilityDB/MEOS.js) | `86866a4` 2026-12-02 | 95 | 16,692 | 8,052 | 81,214 | 75,632 | TypeScript, C |
| [GoMEOS](https://github.com/MobilityDB/GoMEOS) | `af82885` 2026-12-01 | 237 | 11,638 | 14,757 | 490,425 | 90,782 | Go |
| [meos-rs](https://github.com/MobilityDB/meos-rs) | `2e3c04b` 2026-11-29 | 70 | 1,469 | 4,427 | 44,867 | 44,867 | Rust |
| **Databases and stream processors** | | | | | | | |
| [MobilityDuck](https://github.com/MobilityDB/MobilityDuck) | `9f8564c` 2026-12-02 | 461 | 8,383 | 24,568 | 273,899 | 162,848 | C++ |
| [MobilitySpark](https://github.com/MobilityDB/MobilitySpark) | `cf67714` 2026-12-01 | 20 | 267 | 664 | 2,699 | 2,699 | Java |
| [MobilityFlink](https://github.com/MobilityDB/MobilityFlink) | `d97256e` 2026-12-01 | 226 | 3,116 | 6,019 | 185,713 | 28,838 | Java, Text |
| [MobilityKafka](https://github.com/MobilityDB/MobilityKafka) | `a175288` 2026-12-01 | 63 | 656 | 2,105 | 4,263 | 4,062 | Java |
| [MobilityNebula](https://github.com/MobilityDB/MobilityNebula)¹ | `2eeceeb` 2026-12-02 | 173 | 15,735 | 10,703 | 368,494 | 367,512 | C++ |
| **APIs and catalog** | | | | | | | |
| [MobilityAPI](https://github.com/MobilityDB/MobilityAPI) | `ffe2a7a` 2026-12-01 | 121 | 1,287 | 4,056 | 25,278 | 15,810 | Go |
| [MEOS-API](https://github.com/MobilityDB/MEOS-API) | `d5acf5a` 2026-12-02 | 145 | 4,309 | 9,888 | 22,405 | 19,372 | Python |
| **Benchmark, index and workshop** | | | | | | | |
| [MobilityDB-BerlinMOD](https://github.com/MobilityDB/MobilityDB-BerlinMOD) | `2b841e1` 2026-11-08 | 67 | 1,810 | 3,072 | 23,747 | 23,747 | SVG, SQL |
| [mest](https://github.com/MobilityDB/mest) | `6878af9` 2026-11-27 | 228 | 16,173 | 22,250 | 83,764 | 83,764 | C |
| [MobilityDB-workshop](https://github.com/MobilityDB/MobilityDB-workshop) | `8416aac` 2026-11-27 | 17 | 292 | 50 | 4,276 | 4,276 | XML |
| **Total** | | **5,161** | **239,263** | **477,906** | **3,225,986** | **2,144,676** | |

| Group | Code | Code w/o data |
|---|---:|---:|
| Core | 1,429,095 | 1,034,620 |
| Language bindings | 802,353 | 397,128 |
| Databases and stream processors | 835,068 | 565,959 |
| APIs and catalog | 47,683 | 35,182 |
| Benchmark, index and workshop | 111,787 | 111,787 |
| **All bindings** (language bindings, databases and stream processors, APIs and catalog) | **1,685,104** | **998,269** |
| **Total** | **3,225,986** | **2,144,676** |

¹ MobilityNebula is a fork of [NebulaStream](https://github.com/nebulastream/nebulastream); its
row counts the files it adds or modifies over its NebulaStream base `6c63b6acb1` (2026-11-06)
(`cloc --diff`). The full tree is 578,168 lines of code.

## Notes

- **Data files:** MobilityDB has 391,846 lines of CSV, GoMEOS 399,490, MobilityFlink 156,875
  and MobilityDuck 110,322. These are test and sample data, which is why the *w/o data* column exists.
- **MobilityNebula** is counted on `main` without the NebulaStream engine it carries: the count is
  the lines `main` adds or modifies over its upstream base on NebulaStream `main`, from
  `cloc --diff <nebulastream> <MobilityNebula>`. By `git diff --numstat`, most of the added lines are
  the MEOS plugin (`nes-plugins/MEOS`, generated from the MEOS catalog), then its generators
  (`tools`), its system tests (`nes-systests`), and the NebulaStream core it extends (operators,
  SQL parser, query compiler, data types).
- **Generated code:** a binding's count holds its generated files with its written ones; how much of
  each binding is generated is measured by the generation plan of MobilityDB
  ([#3928](https://github.com/MobilityDB/MobilityDB/pull/3928)), table *How much of each binding is
  generated*.
- **MobilityDB-workshop** is mostly prose: its XML lines are the seven DocBook chapters of the
  workshop (AIS, AIS dashboard, flight data dashboard, GPX, GTFS, location history, and the book
  file), with their SQL listings inline; its other tracked files are PNG figures, zipped datasets
  and a LaTeX style file, which cloc does not count.

## The output of cloc

<details><summary>MobilityDB</summary>

```
--------------------------------------------------------------------------------
Language                      files          blank        comment           code
--------------------------------------------------------------------------------
C                               899          56578         221593         444345
CSV                              20              1              0         391846
SQL                             741          27578          47080         333194
XML                              64           3161            424          93414
C/C++ Header                    403           9509          37751          83230
Text                             27            232              0          25499
YAML                             64            606           1518          16170
Python                           55           2678          10920          12644
Markdown                         60           2582            274          10438
SVG                              18             52             14           5249
CMake                           106            623           3864           4032
JSON                             35              0              0           2629
C++                               4            214            302           1698
Perl                             14            259            379           1694
Bourne Shell                     15            126            880           1043
yacc                              1             67             33            460
Pascal                            1              0           1329            450
CSS                               1             80             45            319
m4                                2             76             79            271
make                              5             61             32            149
lex                               1             20             32            101
Bourne Again Shell                1             12             62             75
XSLT                              3             14             34             58
Dockerfile                        1             11             11             40
INI                               1              7              0             31
TeX                               2              7             19             16
--------------------------------------------------------------------------------
SUM:                           2544         104554         326675        1429095
--------------------------------------------------------------------------------
```

</details>

<details><summary>PyMEOS</summary>

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
Python                         146           9574          16169          35806
YAML                             4             58             33            326
reStructuredText                17            183            257            207
Markdown                         5             54              0            172
TOML                             2             14              8             89
DOS Batch                        1              8              1             26
Text                             2              0              0             17
make                             1              4              7              9
-------------------------------------------------------------------------------
SUM:                           178           9895          16475          36652
-------------------------------------------------------------------------------
```

</details>

<details><summary>PyMEOS-CFFI</summary>

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
Python                          14          11115            418          44483
YAML                             4             98             51            540
Markdown                         4             30              0             98
TOML                             2              8              6             65
Bourne Shell                     1              3             15             17
Text                             1              0              0              5
-------------------------------------------------------------------------------
SUM:                            26          11254            490          45208
-------------------------------------------------------------------------------
```

</details>

<details><summary>JMEOS</summary>

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
Java                           171           7133          17787          27122
Python                           2            461           1626           2538
Markdown                         4            206              0            594
Maven                            2             38             21            372
YAML                             4             52             77            222
XML                              2              2              0             71
Text                             2              0              0             53
Dockerfile                       1             11             24             34
Bourne Shell                     1              4             51             23
Properties                       2              0              2              4
-------------------------------------------------------------------------------
SUM:                           191           7907          19588          31033
-------------------------------------------------------------------------------
```

</details>

<details><summary>MEOS.NET</summary>

```
------------------------------------------------------------------------------------
Language                          files          blank        comment           code
------------------------------------------------------------------------------------
C#                                  283          23235           1525          66115
Markdown                              4            117              4           4844
Python                                3            433           2487           1790
YAML                                  2             20             28             70
MSBuild script                        4             17              7             63
Visual Studio Solution                1              1              1             41
Bourne Shell                          1              3             15             17
Text                                  1              0              0             14
------------------------------------------------------------------------------------
SUM:                                299          23826           4067          72954
------------------------------------------------------------------------------------
```

</details>

<details><summary>MEOS.js</summary>

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
TypeScript                      66          11604           7746          56026
C                                1           4329             60          17402
JSON                             6              0              0           5582
Markdown                        15            663              0           1670
Dockerfile                       1             39            132            242
JavaScript                       2             18             40            141
YAML                             3             36             59            134
Bourne Shell                     1              3             15             17
-------------------------------------------------------------------------------
SUM:                            95          16692           8052          81214
-------------------------------------------------------------------------------
```

</details>

<details><summary>GoMEOS</summary>

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
CSV                              9              0              0         399583
Go                             213          11214          13755          88202
Python                           3            325            929           2089
Markdown                         4             66              0            329
YAML                             3             30             58            122
JSON                             1              0              0             60
XML                              3              0              0             23
Bourne Shell                     1              3             15             17
-------------------------------------------------------------------------------
SUM:                           237          11638          14757         490425
-------------------------------------------------------------------------------
```

</details>

<details><summary>meos-rs</summary>

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
Rust                            54           1297           4266          38628
Text                             1              0              0           5635
Markdown                         4             79              0            184
YAML                             1             39             22            155
Python                           3             35             94            111
TOML                             4             13              0             81
Bourne Shell                     2              6             45             44
C/C++ Header                     1              0              0             29
-------------------------------------------------------------------------------
SUM:                            70           1469           4427          44867
-------------------------------------------------------------------------------
```

</details>

<details><summary>MobilityDuck</summary>

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
C++                             75           6146           4415         115673
CSV                             24              0              0         110322
Text                           148              0              0          28899
C/C++ Header                    87            661           3146           7570
Python                          12            647           6768           6088
Markdown                        18            587              0           2205
SQL                             56            215           2186            914
JSON                            23              1              0            729
Jupyter Notebook                 2              0           7321            658
CMake                            6             53            327            316
YAML                             3             26            166            174
Bourne Shell                     5             39            204            158
SVG                              1              1              1            156
make                             1              7             34             37
-------------------------------------------------------------------------------
SUM:                           461           8383          24568         273899
-------------------------------------------------------------------------------
```

</details>

<details><summary>MobilitySpark</summary>

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
Java                            12            164            548           2070
Markdown                         2             75              0            213
SVG                              1              1              1            156
Maven                            1              6             19            146
YAML                             1             17             50             72
XML                              1              0              8             24
Bourne Shell                     1              4             36             17
Properties                       1              0              2              1
-------------------------------------------------------------------------------
SUM:                            20            267            664           2699
-------------------------------------------------------------------------------
```

</details>

<details><summary>MobilityFlink</summary>

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
CSV                              2              0              0         156875
Java                           183           2619           5774          13316
Text                             3              0              0          12818
Markdown                         8            338              0           1203
Maven                            3             27             45            507
Bourne Shell                    12             52             52            377
YAML                             4             42             79            322
SVG                              1              1              1            156
Dockerfile                       4             18             25             59
Python                           2             17             33             45
XML                              1              0              8             24
SQL                              1              1              0              6
Properties                       2              1              2              5
-------------------------------------------------------------------------------
SUM:                           226           3116           6019         185713
-------------------------------------------------------------------------------
```

</details>

<details><summary>MobilityKafka</summary>

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
Java                            50            534           2036           3228
Markdown                         4             80              0            306
Maven                            3             18             14            284
CSV                              1              0              0            201
SVG                              1              1              1            156
YAML                             1             16             36             63
Bourne Shell                     1              3             14             17
Properties                       2              4              4              8
-------------------------------------------------------------------------------
SUM:                            63            656           2105           4263
-------------------------------------------------------------------------------
```

</details>

<details><summary>MobilityNebula</summary>

```
cloc --diff over NebulaStream; counted: added + modified
--------------------------------------------------------------------------------
Language                      files          blank        comment           code
--------------------------------------------------------------------------------
C++
 same                           536          12672          10118          80109
 modified                        21              0              0            103
 added                           67          13218           1239         353875
 removed                          0              0              0             36
CSV
 same                            45              1              0          56720
 modified                         0              0              0              0
 added                            0              0              0              0
 removed                          0              0              0              0
C/C++ Header
 same                           560           9202          11015          33511
 modified                        15              0              1             11
 added                           24            404            597           1721
 removed                          0              0              0              1
Markdown
 same                            57           1931             45           8272
 modified                         3              0              0              1
 added                            4             58              0            322
 removed                          3             43              0            122
Python
 same                             7            217            215            921
 modified                         1              0              0              1
 added                            7           1979           8653           7407
 removed                          1             50             45            132
CMake
 same                           230           1903           3443           8221
 modified                        10              0              0              0
 added                            5             29             69            137
 removed                          0              0              0              0
YAML
 same                            63            311            695           3219
 modified                         3              0              2             61
 added                            2             28             51            220
 removed                         37            257            173           2990
JSON
 same                            17              0              0           3957
 modified                         0              0              0              0
 added                            3              0              0            982
 removed                          0              0              0              0
diff
 same                            38            286           1325           4861
 modified                         0              0              0              0
 added                            0              0              0              0
 removed                          0              0              0              0
Text
 same                             1              0              0              9
 modified                         0              0              0              0
 added                            1              3              0           3520
 removed                          1              3              0             18
Rust
 same                            16            352            979           2959
 modified                         0              0              0              0
 added                            0              0              0              0
 removed                          0              0              0              0
Nix
 same                            19            181             13           2886
 modified                         1              0              0              7
 added                            0              1              9             13
 removed                          0              0              0              0
Bourne Shell
 same                            19            353            500           2033
 modified                         2              0              1              0
 added                            2             11             72             83
 removed                          0              0              1              0
ANTLR Grammar
 same                             0              0             26            517
 modified                         1              0              0              5
 added                            0              3              4             13
 removed                          0              0              0              0
Dockerfile
 same                             7             48             84            388
 modified                         0              0              0              0
 added                            1              1              5             12
 removed                          0              0              0              0
Bourne Again Shell
 same                             1             56             82            324
 modified                         0              0              0              0
 added                            0              0              0              0
 removed                          0              0              0              0
SCSS
 same                             1             28              0            162
 modified                         0              0              0              0
 added                            0              0              0              0
 removed                          0              0              0              0
Protocol Buffers
 same                             6             42             70            133
 modified                         0              0              0              0
 added                            0              0              0              0
 removed                          0              0              0              0
SQL
 same                            12             10              5            120
 modified                         0              0              0              0
 added                            0              0              0              0
 removed                          0              0              0              0
TOML
 same                             7             35             70            120
 modified                         0              0              0              0
 added                            0              0              0              0
 removed                          0              0              0              0
Pascal
 same                             1             13             11             96
 modified                         0              0              0              0
 added                            0              0              0              0
 removed                          0              0              0              0
HTML
 same                            10              0              0             69
 modified                         0              0              0              0
 added                            0              0              0              0
 removed                          0              0              0              0
JavaScript
 same                             2              8              3             67
 modified                         0              0              0              0
 added                            0              0              0              0
 removed                          0              0              0              0
--------------------------------------------------------------------------------
SUM:
 same                          1655          27649          28699         209674
 modified                        57              0              4            189
 added                          116          15735          10699         368305
 removed                         42            353            219           3299
--------------------------------------------------------------------------------
```

</details>

<details><summary>MobilityAPI</summary>

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
Go                              72            954           2649          13522
JSON                            19              7              0           9468
Markdown                        12            182              0            663
TypeScript                       3             43             72            469
YAML                             3             42            121            387
Jupyter Notebook                 2              0           1052            272
SQL                              2             25             83            155
Java                             2             18             20            138
HTML                             2              0              0            100
Python                           1              6             11             51
Bourne Shell                     2              6             48             41
Text                             1              4              0             12
-------------------------------------------------------------------------------
SUM:                           121           1287           4056          25278
-------------------------------------------------------------------------------
```

</details>

<details><summary>MEOS-API</summary>

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
Python                         106           3818           9453          16493
JSON                            10             10              0           3033
Markdown                        11            347              0           1741
YAML                             7             82            171            702
Bourne Shell                     8             47            264            387
Text                             3              5              0             49
-------------------------------------------------------------------------------
SUM:                           145           4309           9888          22405
-------------------------------------------------------------------------------
```

</details>

<details><summary>MobilityDB-BerlinMOD</summary>

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
SVG                              7              1            156          12865
SQL                             24            993           2558           5307
XML                              5            196              0           2917
Markdown                        13            325              7           1068
Bourne Shell                    10             99            212            713
Python                           3             90             83            415
CSS                              1             79             34            316
YAML                             2             20             11            111
Dockerfile                       1              5              5             29
TeX                              1              2              6              6
-------------------------------------------------------------------------------
SUM:                            67           1810           3072          23747
-------------------------------------------------------------------------------
```

</details>

<details><summary>mest</summary>

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
C                              151          14130          17663          71353
C/C++ Header                    45           1257           4214           8276
SQL                             13            498            219           2766
yacc                             1             67             29            447
CMake                            6             70            100            407
Markdown                         6             71              0            173
Text                             1             37              0            146
lex                              1             24             22            105
Pascal                           1             11              0             58
YAML                             2              3              2             22
make                             1              5              1             11
-------------------------------------------------------------------------------
SUM:                           228          16173          22250          83764
-------------------------------------------------------------------------------
```

</details>

<details><summary>MobilityDB-workshop</summary>

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
XML                              8            133              0           3696
CSS                              1             79             34            316
YAML                             2             18             10            118
Markdown                         3             48              0            109
Dockerfile                       1              5              0             18
Bourne Shell                     1              7              0             13
TeX                              1              2              6              6
-------------------------------------------------------------------------------
SUM:                            17            292             50           4276
-------------------------------------------------------------------------------
```

</details>
