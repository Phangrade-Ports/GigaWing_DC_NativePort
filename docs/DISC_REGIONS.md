# Giga Wing: disc regions

Since `v0.1.1-preview` the port supports the Europe `T7008D 50` V1.000, USA `T1209N` V1.000 and Japan `T1208M` V1.001 discs. Every retail disc catalogued so far is listed below with what the port does
with it. Setup refuses any disc not marked supported with exit code 5, naming the supported discs.

Sources: `(local audit archive)`, `regions.json` and `disc-manifests.json`
(catalogued 2026-12-14), and `(local audit archive)`; copied here
on 2026-12-17 so the region record lives in the repository.

## Support

| Disc | Product | Supported by this port |
|---|---|---|
| Europe (PAL), primary | `T7008D 50` | Yes: the port's translation |
| USA (NTSC-U) | `T1209N` V1.000 | **Yes, since `v0.1.1-preview`:** its own translation and build (the executable is relocated: 12.65% same offsets, 99% of blocks found with RAM addresses masked) |
| Japan (NTSC-J) | `T1208M` V1.001 | **Yes, since `v0.1.1-preview`:** its own translation and build (relocated executable) |
| Japan Taikenban (demo) | `6107358` | No |

### How the regions ship

The USA and Japan executables are relocated against Europe, so one translation cannot serve all three discs. The release package holds one build per disc: `variants.json` at its top and `runtime/Europe`, `runtime/USA` and `runtime/Japan`, each with its own `port.exe` and `SDL3.dll`. Phangrade matches the disc's product number and region to a build and tries the next build if one refuses with exit 5. Run by hand, a build given another region's disc, or another game's disc, exits 5 with a message naming the three supported discs.

| Region | Build | Translated functions | Real-time replay at 2560x1600 (slowest 1% of frames, frames late) | Audio underruns |
|---|---|---|---|---|
| Europe `T7008D 50` | `runtime/Europe/port.exe` | unchanged from `v0.1.0-preview`: identical frames and audio on the same replay | 5.53 ms, 0 of 2195 | 0 |
| USA `T1209N` | `runtime/USA/port.exe` | 4446 (4244 pass, 99 pass at the time cap, 99 fail, 4 not translated) | 5.38 ms, 0 of 2191 | 0 |
| Japan `T1208M` | `runtime/Japan/port.exe` | 4447 (4242 pass, 98 pass at the time cap, 103 fail, 4 not translated) | 5.72 ms, 0 of 2186 | 0 |

Checked for each region: boot, title, main menu, story intro and Stage 1, with no crashes and no missing functions. Not checked yet: Stages 2 to 7 on USA and Japan (including the Stage 5 boss), two-player play, and how the picture and sound look and feel in a window.

The online add-on (`ONLINE` on the main menu) is Europe only for now. On USA and Japan, several of its hooks sit at other addresses and have not been mapped and checked yet.

## Catalog entries (copied unchanged)

### GigaWing: USA

**Own build, high reuse.** 99% of the code is found in Europe once RAM addresses are masked, but it is relocated, so it needs its own function map. Europe-only files: LOGO2.PVR, PAL_MENU.PVR, ST1/CAPLOGO1E.PVR.

- Title `GIGAWING`, boot `1ST_READ.BIN`, peripherals `07BBA10`, device `4BEE GD-ROM1/1`
- `1ST_READ.BIN`: 1539136 bytes, SHA-256 `93c26b170ac5630853d84e5b4aaf4517cccf743c1949ac1d181853001df8bed3`
- Primary `1ST_READ.BIN`: 1551232 bytes, SHA-256 `c100cf78ffbad77407fd1a29f0d002f0c9827f2d5fc7828dcc203c651b04c240`
- Executable comparison: different; size -12096; 12.65% of bytes equal at the same offset; 88.42% of 32-byte blocks found anywhere in the primary (99.04% with addresses masked); first difference 0x60.
- Executables and drivers: `1ST_READ.BIN` 1539136 `93c26b170ac56308`; `2_DP.BIN` 3567876 `65202845d9157801`; `BIN/GGEVENTE.BIN` 63112 `c8df6a774b47ca81`; `BIN/GGEVENTJ.BIN` 56052 `99dbe7ec1733a631`; `BIN/GGHIATTA.BIN` 3350 `6aa919247dfbc6b8`; `BIN/GGNOATTA.BIN` 22294 `c64079beb9ee59f7`; `DPETC/MANATEE.DRV` 36064 `b95396e19897532a`; `MAIGO.BIN` 14856 `a9130ce90d0f40eb`; `MANATEE.DRV` 33328 `49e26ddf0d7e71b8`; `SG_DPLDR.BIN` 14856 `823f58ab9b914226`
- Game files: 2902 identical, 32 differ, 0 only here, 3 only on the primary.
  - Differ: `1ST_READ.BIN`, `DPWWW/INDEX.HTM`, `ST1/FONT.PVM`, `ST1/FONT03.PVR`, `ST1/ICACHE2.PVR`, `ST1/MENU1.PVR`, `ST1/MENU2.PVR`, `ST2/FONT.PVM`, `ST2/FONT03.PVR`, `ST3/FONT.PVM`, `ST3/FONT03.PVR`, `ST4/FONT.PVM` and 20 more
  - Only here: none
  - Only on primary: `LOGO2.PVR`, `PAL_MENU.PVR`, `ST1/CAPLOGO1E.PVR`
- Low-density (PC-readable) files: 2 identical, differ `ABSTRACT.TXT`, `COPYRIGH.TXT`, only here none, only on primary none
- CD audio tracks differing from primary: [2, 11]
- Source archive `GigaWing (USA).7z` (deleted): 273293374 bytes, SHA-256 `585f40592fea336a04544156c0bb65ad5da8dd92512b632892e6a9108d4db6bb`

| IP.BIN field | Value |
|---|---|
| hardware_id | `SEGA SEGAKATANA` |
| maker_id | `SEGA ENTERPRISES` |
| device_info | `4BEE GD-ROM1/1` |
| area_symbols | ` U      ` |
| peripherals | `07BBA10` |
| product_number | `T1209N` |
| version | `V1.000` |
| release_date | `20000128` |
| boot_file | `1ST_READ.BIN` |
| software_maker | `SEGA LC-T-12` |
| title | `GIGAWING` |

| Disc file | Bytes | LBA | SHA-256 |
|---|---|---|---|
| `GigaWing (USA).cue` | 1325 | | `93ec7303b637954a8c6138d4f7fe5704d008dd6c190a8580e24295a1939769b0` |
| `GigaWing (USA) (Track 01).bin` (MODE1/2352) | 1232448 | 0 | `60bc1b80765a5ce4e9b7d634adb16f4e426e85a7b354a30b970ce78c848d731a` |
| `GigaWing (USA) (Track 02).bin` (AUDIO) | 1589952 | 524 | `c021c659506fd32bd6736f5dcc3fba27450e23a18e64d38aae314ad9c3e9cfdc` |
| `GigaWing (USA) (Track 03).bin` (MODE1/2352) | 600613776 | 45000 | `8534f341a67bd97e35cd5669c2183eaaedde23084d598afbbeccb302c2ae311c` |
| `GigaWing (USA) (Track 04).bin` (AUDIO) | 1387680 | 300363 | `81a7fc73421f8361ee219714edf054418e2507eec964a474b9647e8f5595aabe` |
| `GigaWing (USA) (Track 05).bin` (AUDIO) | 23508240 | 300953 | `db6c8cbc9a92232846475ac46a3dbe4580ac5d03ba4cd610d6636fc080339102` |
| `GigaWing (USA) (Track 06).bin` (AUDIO) | 8074416 | 310948 | `80b785a2df19bf9e8a02a1406be46da74251a88cf1bfa131d114f99ddf7e5a64` |
| `GigaWing (USA) (Track 07).bin` (AUDIO) | 27327888 | 314381 | `67c65091ecbbe933a977df6b9ac514a2c53950f5d8592815c596b8f470c795aa` |
| `GigaWing (USA) (Track 08).bin` (AUDIO) | 5414304 | 326000 | `acd1408ef0ad60d42bf78ce9fa288ecfc83f283a67e40d99c675fbb3cb3751ce` |
| `GigaWing (USA) (Track 09).bin` (AUDIO) | 8055600 | 328302 | `a8d853ef1e93b9aa0cfdd5ebeeb52ec06166f73deac242d299a28270fdfeec9f` |
| `GigaWing (USA) (Track 10).bin` (AUDIO) | 11611824 | 331727 | `cca551dc12f203b3b94b5decbeba2a2a86a6382227c777eb605e4070b5bdc153` |
| `GigaWing (USA) (Track 11).bin` (AUDIO) | 27327888 | 336664 | `67c65091ecbbe933a977df6b9ac514a2c53950f5d8592815c596b8f470c795aa` |
| `GigaWing (USA) (Track 12).bin` (MODE1/2352) | 472439184 | 348283 | `a6fd9dd03f242511f55eb8d203fad2ebe27e8e539d9273b7bed4be4a94c0c092` |


### GigaWing: Japan

**Own build, high reuse.** 97% of the code is found in Europe once RAM addresses are masked, but relocated. Europe-only files include LOGO2.PVR and PAL_MENU.PVR.

- Title `GIGAWING`, boot `1ST_READ.BIN`, peripherals `27BBA10`, device `2040 GD-ROM1/1`
- `1ST_READ.BIN`: 1537280 bytes, SHA-256 `dde79c3944134405a0576df445f8af5e2da69396c142c102f4ab70fa08066d46`
- Primary `1ST_READ.BIN`: 1551232 bytes, SHA-256 `c100cf78ffbad77407fd1a29f0d002f0c9827f2d5fc7828dcc203c651b04c240`
- Executable comparison: different; size -13952; 12.58% of bytes equal at the same offset; 86.79% of 32-byte blocks found anywhere in the primary (97.43% with addresses masked); first difference 0x60.
- Executables and drivers: `1ST_READ.BIN` 1537280 `dde79c3944134405`; `2_DP.BIN` 3567876 `65202845d9157801`; `BIN/GGEVENTE.BIN` 63112 `c8df6a774b47ca81`; `BIN/GGEVENTJ.BIN` 56052 `99dbe7ec1733a631`; `BIN/GGHIATTA.BIN` 3350 `6aa919247dfbc6b8`; `BIN/GGNOATTA.BIN` 22294 `c64079beb9ee59f7`; `DPETC/MANATEE.DRV` 36064 `b95396e19897532a`; `MAIGO.BIN` 14856 `a9130ce90d0f40eb`; `MANATEE.DRV` 33328 `49e26ddf0d7e71b8`; `SG_DPLDR.BIN` 14856 `823f58ab9b914226`
- Game files: 2902 identical, 31 differ, 0 only here, 4 only on the primary.
  - Differ: `1ST_READ.BIN`, `ST1/FONT.PVM`, `ST1/FONT03.PVR`, `ST1/ICACHE2.PVR`, `ST1/MENU1.PVR`, `ST1/MENU2.PVR`, `ST2/FONT.PVM`, `ST2/FONT03.PVR`, `ST3/FONT.PVM`, `ST3/FONT03.PVR`, `ST4/FONT.PVM`, `ST4/FONT03.PVR` and 19 more
  - Only here: none
  - Only on primary: `LOGO2.PVR`, `PAL_MENU.PVR`, `ST1/CAPLOG1E.PVR`, `ST1/CAPLOGO1E.PVR`
- Low-density (PC-readable) files: 1 identical, differ `ABSTRACT.TXT`, `BIBLIOGR.TXT`, `COPYRIGH.TXT`, only here none, only on primary none
- CD audio tracks differing from primary: [2, 11]
- Source archive `GigaWing (Japan).7z` (deleted): 273613288 bytes, SHA-256 `58182d894b9dc6df196370666550087f3c37871bbfbae84d2605fc681a7cb453`

| IP.BIN field | Value |
|---|---|
| hardware_id | `SEGA SEGAKATANA` |
| maker_id | `SEGA ENTERPRISES` |
| device_info | `2040 GD-ROM1/1` |
| area_symbols | `J       ` |
| peripherals | `27BBA10` |
| product_number | `T1208M` |
| version | `V1.001` |
| release_date | `19990915` |
| boot_file | `1ST_READ.BIN` |
| software_maker | `SEGA LC-T-12` |
| title | `GIGAWING` |

| Disc file | Bytes | LBA | SHA-256 |
|---|---|---|---|
| `GigaWing (Japan).cue` | 1349 | | `f90ce7df572af3186f3a0a9e0b5965f97c7841615f03efe1aafa962290c72d42` |
| `GigaWing (Japan) (Track 01).bin` (MODE1/2352) | 1232448 | 0 | `d9d76f748f7e937176a8974835b6e9b97761bda365ef3ec3ff38bf9fb5457227` |
| `GigaWing (Japan) (Track 02).bin` (AUDIO) | 2845920 | 524 | `fd85f0e91dc9eca7513896e71c74b200477a7ba23a070a447d24314253730311` |
| `GigaWing (Japan) (Track 03).bin` (MODE1/2352) | 600818400 | 45000 | `cc024c3314596f4d50fee5f08c1197f6a717eb26019859653afe417dad537cce` |
| `GigaWing (Japan) (Track 04).bin` (AUDIO) | 1387680 | 300450 | `81a7fc73421f8361ee219714edf054418e2507eec964a474b9647e8f5595aabe` |
| `GigaWing (Japan) (Track 05).bin` (AUDIO) | 23508240 | 301040 | `db6c8cbc9a92232846475ac46a3dbe4580ac5d03ba4cd610d6636fc080339102` |
| `GigaWing (Japan) (Track 06).bin` (AUDIO) | 8074416 | 311035 | `80b785a2df19bf9e8a02a1406be46da74251a88cf1bfa131d114f99ddf7e5a64` |
| `GigaWing (Japan) (Track 07).bin` (AUDIO) | 27327888 | 314468 | `67c65091ecbbe933a977df6b9ac514a2c53950f5d8592815c596b8f470c795aa` |
| `GigaWing (Japan) (Track 08).bin` (AUDIO) | 5414304 | 326087 | `acd1408ef0ad60d42bf78ce9fa288ecfc83f283a67e40d99c675fbb3cb3751ce` |
| `GigaWing (Japan) (Track 09).bin` (AUDIO) | 8055600 | 328389 | `a8d853ef1e93b9aa0cfdd5ebeeb52ec06166f73deac242d299a28270fdfeec9f` |
| `GigaWing (Japan) (Track 10).bin` (AUDIO) | 11611824 | 331814 | `cca551dc12f203b3b94b5decbeba2a2a86a6382227c777eb605e4070b5bdc153` |
| `GigaWing (Japan) (Track 11).bin` (AUDIO) | 27327888 | 336751 | `67c65091ecbbe933a977df6b9ac514a2c53950f5d8592815c596b8f470c795aa` |
| `GigaWing (Japan) (Track 12).bin` (MODE1/2352) | 472234560 | 348370 | `8e4c8021df17cf87564231ecbba47b076e74c73ad774fe32a2cbcd123ce064af` |



## Region comparison (copied from `(local audit archive)`)

### Giga Wing on Dreamcast — Europe, USA, Japan, Taikenban

**Europe vs USA** · **1,354,987 differing bytes** in the main executable, 2,904 identical files and 34 modified files.

**Europe vs Japan** · **1,356,064 differing bytes** in the main executable, 2,903 identical files and 34 modified files.

**Europe vs Taikenban** · **1,355,438 differing bytes** in the main executable, 2,903 identical files and 34 modified files.

**USA vs Japan** · **1,259,391 differing bytes** in the main executable, 2,930 identical files and 7 modified files.

**USA vs Taikenban** · **1,245,324 differing bytes** in the main executable, 2,930 identical files and 7 modified files.

**Japan vs Taikenban** · **1,240,739 differing bytes** in the main executable, 2,936 identical files and 1 modified files.

This static comparison covers the builds identified below. Gameplay and cross-region save loading have not been tested.

#### Build identification

| Field | Europe | USA | Japan | Taikenban |
| --- | --- | --- | --- | --- |
| Format | CUE | CUE | CUE | CUE |
| Region | Europe | USA | Japan | Japan |
| Size in bytes | 1,201,340,448 | 1,188,583,200 | 1,189,839,168 | 1,189,839,168 |
| Internal title | GIGA WING | GIGAWING | GIGAWING | GIGAWING |
| Product number | T7008D 50 | T1209N | T1208M | 6107358 |
| Version | V1.000 | V1.000 | V1.001 | V1.000 |
| IP.BIN date | 2000-09-02 | 2000-01-28 | 1999-09-15 | 1999-09-14 |
| ISO creation date | 2000-09-04 | 2000-02-08 | 1999-09-15 | 1999-09-14 |
| Area | E | U | J | J |
| Peripherals | 07BBA10 | 07BBA10 | 27BBA10 | 27BBA10 |
| Product/version CRC | 287E | 4BEE | 2040 | 5F08 |
| VGA flag | Set | Set | Set | Set |
| Boot filename | 1ST_READ.BIN | 1ST_READ.BIN | 1ST_READ.BIN | 1ST_READ.BIN |

| Build | SHA-256 |
| --- | --- |
| Europe | `ab9e26763742858a76333087775d1a6b3c219f4fd7ed70583d09143f42e003a1` |
| USA | `a22cf01eff43519cdc972b667f689761744f6b39cd6bea56a1335a3d6e985834` |
| Japan | `377fa71c3c51ce6142b310e1a23d0a3e4894aea149d0d250d4352da299533dc3` |
| Taikenban | `a5995a26628c7b43565015c4d44983122bc052eabde20532d63a046bf04ee44f` |

Image sizes and hashes cover stored tracks in order, excluding the descriptor.

#### Track layout

Each entry gives the track type, start LBA and stored sectors. Counts exclude any incomplete final sector.

| Track | Europe | USA | Japan | Taikenban |
| --- | --- | --- | --- | --- |
| 01 | Data · 0 · 524 × 2,352 | Data · 0 · 524 × 2,352 | Data · 0 · 524 × 2,352 | Data · 0 · 524 × 2,352 |
| 02 | Audio · 674 · 6,100 × 2,352 | Audio · 674 · 676 × 2,352 | Audio · 674 · 1,210 × 2,352 | Audio · 674 · 1,210 × 2,352 |
| 03 | Data · 45,000 · 266,306 × 2,352 | Data · 45,000 · 255,363 × 2,352 | Data · 45,000 · 255,450 × 2,352 | Data · 45,000 · 255,450 × 2,352 |
| 04 | Audio · 311,456 · 590 × 2,352 | Audio · 300,513 · 590 × 2,352 | Audio · 300,600 · 590 × 2,352 | Audio · 300,600 · 590 × 2,352 |
| 05 | Audio · 312,046 · 9,995 × 2,352 | Audio · 301,103 · 9,995 × 2,352 | Audio · 301,190 · 9,995 × 2,352 | Audio · 301,190 · 9,995 × 2,352 |
| 06 | Audio · 322,041 · 3,433 × 2,352 | Audio · 311,098 · 3,433 × 2,352 | Audio · 311,185 · 3,433 × 2,352 | Audio · 311,185 · 3,433 × 2,352 |
| 07 | Audio · 325,474 · 11,619 × 2,352 | Audio · 314,531 · 11,619 × 2,352 | Audio · 314,618 · 11,619 × 2,352 | Audio · 314,618 · 11,619 × 2,352 |
| 08 | Audio · 337,093 · 2,302 × 2,352 | Audio · 326,150 · 2,302 × 2,352 | Audio · 326,237 · 2,302 × 2,352 | Audio · 326,237 · 2,302 × 2,352 |
| 09 | Audio · 339,395 · 3,425 × 2,352 | Audio · 328,452 · 3,425 × 2,352 | Audio · 328,539 · 3,425 × 2,352 | Audio · 328,539 · 3,425 × 2,352 |
| 10 | Audio · 342,820 · 4,937 × 2,352 | Audio · 331,877 · 4,937 × 2,352 | Audio · 331,964 · 4,937 × 2,352 | Audio · 331,964 · 4,937 × 2,352 |
| 11 | Data · 347,832 · 201,543 × 2,352 | Audio · 336,814 · 11,619 × 2,352 | Audio · 336,901 · 11,619 × 2,352 | Audio · 336,901 · 11,619 × 2,352 |
| 12 | — | Data · 348,508 · 200,867 × 2,352 | Data · 348,595 · 200,780 × 2,352 | Data · 348,595 · 200,780 × 2,352 |

##### CD audio

Hashes cover raw stored audio including stored pregaps. Different boundaries can change a hash even when the recordings match.

**Europe vs USA** · 7 matching audio tracks (04, 05, 06, 07, 08, 09, 10).

**Europe vs Japan** · 7 matching audio tracks (04, 05, 06, 07, 08, 09, 10).

**Europe vs Taikenban** · 7 matching audio tracks (04, 05, 06, 07, 08, 09, 10).

**USA vs Japan** · 8 matching audio tracks (04, 05, 06, 07, 08, 09, 10, 11).

**USA vs Taikenban** · 8 matching audio tracks (04, 05, 06, 07, 08, 09, 10, 11).

**Japan vs Taikenban** · 9 matching audio tracks (02, 04, 05, 06, 07, 08, 09, 10, 11).

| Build | Track | Stored pregap | SHA-256 |
| --- | --- | --- | --- |
| Europe | 2 | 150 | `481815811decf999f119a991c8d5d64cffaa3c8a81f41e3aedc8dad80444bf40` |
| Europe | 4 | 150 | `81a7fc73421f8361ee219714edf054418e2507eec964a474b9647e8f5595aabe` |
| Europe | 5 | 150 | `db6c8cbc9a92232846475ac46a3dbe4580ac5d03ba4cd610d6636fc080339102` |
| Europe | 6 | 150 | `80b785a2df19bf9e8a02a1406be46da74251a88cf1bfa131d114f99ddf7e5a64` |
| Europe | 7 | 150 | `67c65091ecbbe933a977df6b9ac514a2c53950f5d8592815c596b8f470c795aa` |
| Europe | 8 | 150 | `acd1408ef0ad60d42bf78ce9fa288ecfc83f283a67e40d99c675fbb3cb3751ce` |
| Europe | 9 | 150 | `a8d853ef1e93b9aa0cfdd5ebeeb52ec06166f73deac242d299a28270fdfeec9f` |
| Europe | 10 | 150 | `cca551dc12f203b3b94b5decbeba2a2a86a6382227c777eb605e4070b5bdc153` |
| USA | 2 | 150 | `c021c659506fd32bd6736f5dcc3fba27450e23a18e64d38aae314ad9c3e9cfdc` |
| USA | 4 | 150 | `81a7fc73421f8361ee219714edf054418e2507eec964a474b9647e8f5595aabe` |
| USA | 5 | 150 | `db6c8cbc9a92232846475ac46a3dbe4580ac5d03ba4cd610d6636fc080339102` |
| USA | 6 | 150 | `80b785a2df19bf9e8a02a1406be46da74251a88cf1bfa131d114f99ddf7e5a64` |
| USA | 7 | 150 | `67c65091ecbbe933a977df6b9ac514a2c53950f5d8592815c596b8f470c795aa` |
| USA | 8 | 150 | `acd1408ef0ad60d42bf78ce9fa288ecfc83f283a67e40d99c675fbb3cb3751ce` |
| USA | 9 | 150 | `a8d853ef1e93b9aa0cfdd5ebeeb52ec06166f73deac242d299a28270fdfeec9f` |
| USA | 10 | 150 | `cca551dc12f203b3b94b5decbeba2a2a86a6382227c777eb605e4070b5bdc153` |
| USA | 11 | 150 | `67c65091ecbbe933a977df6b9ac514a2c53950f5d8592815c596b8f470c795aa` |
| Japan | 2 | 150 | `fd85f0e91dc9eca7513896e71c74b200477a7ba23a070a447d24314253730311` |
| Japan | 4 | 150 | `81a7fc73421f8361ee219714edf054418e2507eec964a474b9647e8f5595aabe` |
| Japan | 5 | 150 | `db6c8cbc9a92232846475ac46a3dbe4580ac5d03ba4cd610d6636fc080339102` |
| Japan | 6 | 150 | `80b785a2df19bf9e8a02a1406be46da74251a88cf1bfa131d114f99ddf7e5a64` |
| Japan | 7 | 150 | `67c65091ecbbe933a977df6b9ac514a2c53950f5d8592815c596b8f470c795aa` |
| Japan | 8 | 150 | `acd1408ef0ad60d42bf78ce9fa288ecfc83f283a67e40d99c675fbb3cb3751ce` |
| Japan | 9 | 150 | `a8d853ef1e93b9aa0cfdd5ebeeb52ec06166f73deac242d299a28270fdfeec9f` |
| Japan | 10 | 150 | `cca551dc12f203b3b94b5decbeba2a2a86a6382227c777eb605e4070b5bdc153` |
| Japan | 11 | 150 | `67c65091ecbbe933a977df6b9ac514a2c53950f5d8592815c596b8f470c795aa` |
| Taikenban | 2 | 150 | `fd85f0e91dc9eca7513896e71c74b200477a7ba23a070a447d24314253730311` |
| Taikenban | 4 | 150 | `81a7fc73421f8361ee219714edf054418e2507eec964a474b9647e8f5595aabe` |
| Taikenban | 5 | 150 | `db6c8cbc9a92232846475ac46a3dbe4580ac5d03ba4cd610d6636fc080339102` |
| Taikenban | 6 | 150 | `80b785a2df19bf9e8a02a1406be46da74251a88cf1bfa131d114f99ddf7e5a64` |
| Taikenban | 7 | 150 | `67c65091ecbbe933a977df6b9ac514a2c53950f5d8592815c596b8f470c795aa` |
| Taikenban | 8 | 150 | `acd1408ef0ad60d42bf78ce9fa288ecfc83f283a67e40d99c675fbb3cb3751ce` |
| Taikenban | 9 | 150 | `a8d853ef1e93b9aa0cfdd5ebeeb52ec06166f73deac242d299a28270fdfeec9f` |
| Taikenban | 10 | 150 | `cca551dc12f203b3b94b5decbeba2a2a86a6382227c777eb605e4070b5bdc153` |
| Taikenban | 11 | 150 | `67c65091ecbbe933a977df6b9ac514a2c53950f5d8592815c596b8f470c795aa` |

#### Filesystem and assets

Paths are paired without regard to case where each spelling is unique. Identical files have matching SHA-256 hashes. A missing payload counts as unreadable. Sizes are declared bytes.

| Build | Listed files | Complete files | Declared bytes | Readable file bytes |
| --- | --- | --- | --- | --- |
| Europe | 2,941 | 2,941 | 407,926,764 | 407,926,764 |
| USA | 2,938 | 2,938 | 406,565,748 | 406,565,748 |
| Japan | 2,937 | 2,937 | 406,389,036 | 406,389,036 |
| Taikenban | 2,937 | 2,937 | 406,388,684 | 406,388,684 |

| Comparison | Identical | Modified | Resized | Same size, changed | Left only | Right only | Unreadable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Europe vs USA | 2,904 | 34 | 25 | 9 | 3 | 0 | 0 |
| Europe vs Japan | 2,903 | 34 | 25 | 9 | 4 | 0 | 0 |
| Europe vs Taikenban | 2,903 | 34 | 25 | 9 | 4 | 0 | 0 |
| USA vs Japan | 2,930 | 7 | 5 | 2 | 1 | 0 | 0 |
| USA vs Taikenban | 2,930 | 7 | 5 | 2 | 1 | 0 | 0 |
| Japan vs Taikenban | 2,936 | 1 | 1 | 0 | 0 | 0 | 0 |

##### Europe vs USA

`ST1` accounts for 5 of 34 modified files. Its declared size changes by -169,260 bytes.

| Top folder | Left bytes | Right bytes | Identical | Resized | Same size, changed | Only L / R | Unreadable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `PCM1` | 135,313,150 | 135,313,150 | 823 | 0 | 0 | 0 / 0 | 0 |
| `ST1` | 34,154,008 | 33,984,748 | 289 | 4 | 1 | 1 / 0 | 0 |
| `DPWWW` | 30,330,875 | 30,330,879 | 14 | 1 | 0 | 0 / 0 | 0 |
| `ST6` | 23,738,608 | 24,093,576 | 204 | 3 | 1 | 0 / 0 | 0 |
| `ST7` | 22,026,032 | 22,381,000 | 190 | 3 | 1 | 0 / 0 | 0 |
| `ST9` | 21,554,940 | 21,909,924 | 188 | 4 | 1 | 0 / 0 | 0 |
| `DPETC` | 21,586,089 | 21,586,089 | 8 | 0 | 0 | 0 / 0 | 0 |
| `ST8` | 20,977,228 | 21,332,196 | 183 | 3 | 1 | 0 / 0 | 0 |
| `ST2` | 18,454,224 | 18,459,696 | 197 | 1 | 1 | 0 / 0 | 0 |
| `ST3` | 17,824,944 | 17,830,416 | 222 | 1 | 1 | 0 / 0 | 0 |
| `ST4` | 17,577,776 | 17,583,248 | 222 | 1 | 1 | 0 / 0 | 0 |
| `ST5` | 17,152,752 | 17,158,224 | 192 | 1 | 1 | 0 / 0 | 0 |
| `MIDI` | 7,157,472 | 7,157,472 | 34 | 0 | 0 | 0 / 0 | 0 |
| `(root)` | 8,421,386 | 5,787,818 | 6 | 1 | 0 | 2 / 0 | 0 |
| `DPTEX` | 4,604,480 | 4,604,480 | 18 | 0 | 0 | 0 / 0 | 0 |
| `DPFONT` | 4,028,928 | 4,028,928 | 4 | 0 | 0 | 0 / 0 | 0 |
| `Track 01` | 717,184 | 717,216 | 2 | 2 | 0 | 0 / 0 | 0 |
| `CAPLOGO` | 676,648 | 676,648 | 11 | 0 | 0 | 0 / 0 | 0 |
| `ONES` | 621,408 | 621,408 | 8 | 0 | 0 | 0 / 0 | 0 |
| `BIN` | 558,760 | 558,760 | 7 | 0 | 0 | 0 / 0 | 0 |
| `DPSS` | 378,768 | 378,768 | 65 | 0 | 0 | 0 / 0 | 0 |
| `PALETTE` | 71,104 | 71,104 | 17 | 0 | 0 | 0 / 0 | 0 |

| Extension | Left bytes | Right bytes | Identical | Resized | Same size, changed | Only L / R | Unreadable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `.pvr` | 173,973,328 | 172,624,372 | 1,841 | 21 | 0 | 3 / 0 | 0 |
| `.p04` | 135,313,150 | 135,313,150 | 823 | 0 | 0 | 0 / 0 | 0 |
| `.sfd` | 30,218,240 | 30,218,240 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.pvm` | 27,300,928 | 27,300,928 | 78 | 0 | 9 | 0 / 0 | 0 |
| `.afs` | 19,390,464 | 19,390,464 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.mpb` | 7,109,536 | 7,109,536 | 16 | 0 | 0 | 0 / 0 | 0 |
| `.bin` | 5,293,628 | 5,281,532 | 7 | 1 | 0 | 0 / 0 | 0 |
| `.dat` | 4,745,728 | 4,745,728 | 5 | 0 | 0 | 0 / 0 | 0 |
| `.mlt` | 2,358,880 | 2,358,880 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.osb` | 621,408 | 621,408 | 8 | 0 | 0 | 0 / 0 | 0 |
| `.map` | 413,952 | 413,952 | 3 | 0 | 0 | 0 / 0 | 0 |
| `.dps` | 376,161 | 376,161 | 4 | 0 | 0 | 0 / 0 | 0 |
| `.gif` | 263,637 | 263,637 | 59 | 0 | 0 | 0 / 0 | 0 |
| `.nj` | 172,336 | 172,336 | 8 | 0 | 0 | 0 / 0 | 0 |
| `.jpg` | 117,569 | 117,569 | 7 | 0 | 0 | 0 / 0 | 0 |
| `.drv` | 69,392 | 69,392 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.pal` | 65,536 | 65,536 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.msb` | 47,936 | 47,936 | 18 | 0 | 0 | 0 / 0 | 0 |
| `.ini` | 42,286 | 42,286 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.njm` | 25,596 | 25,596 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.pvp` | 5,568 | 5,568 | 16 | 0 | 0 | 0 / 0 | 0 |
| `.htm` | 1,121 | 1,125 | 0 | 1 | 0 | 0 / 0 | 0 |
| `.txt` | 384 | 416 | 1 | 2 | 0 | 0 / 0 | 0 |

**Only in Europe** · `LOGO2.PVR`, `PAL_MENU.PVR`, `ST1/CAPLOGO1E.PVR`.

**Embedded textures.** Across 30 changed pairs with GVRT or PVRT headers, 72 chunks match byte for byte within the same files out of 102 on the left and 102 on the right.

| Text file | Left lines | Right lines | Different line positions |
| --- | --- | --- | --- |
| `Track 01/ABSTRACT.TXT` | 6 | 5 | 3 |
| `Track 01/COPYRIGH.TXT` | 5 | 4 | 3 |

###### Modified files

The 16 largest changes by differing byte count out of 34 modified files.

| Path on left | Left bytes | Right bytes | Differing bytes | Decoded AKLZ differences |
| --- | --- | --- | --- | --- |
| `1ST_READ.BIN` | 1,551,232 | 1,539,136 | 1,354,987 | — |
| `ST6/END1.PVR` | 524,320 | 699,068 | 693,618 | — |
| `ST7/END1.PVR` | 524,320 | 699,068 | 693,618 | — |
| `ST8/END1.PVR` | 524,320 | 699,068 | 693,618 | — |
| `ST9/END1.PVR` | 524,320 | 699,068 | 693,618 | — |
| `ST6/END10.PVR` | 524,320 | 699,068 | 692,223 | — |
| `ST7/END10.PVR` | 524,320 | 699,068 | 692,223 | — |
| `ST8/END10.PVR` | 524,320 | 699,068 | 692,223 | — |
| `ST9/END10.PVR` | 524,320 | 699,068 | 692,223 | — |
| `ST1/MENU2.PVR` | 131,088 | 131,104 | 122,627 | — |
| `ST1/MENU1.PVR` | 131,088 | 131,104 | 121,899 | — |
| `ST1/FONT03.PVR` | 18,464 | 23,936 | 23,723 | — |
| `ST2/FONT03.PVR` | 18,464 | 23,936 | 23,723 | — |
| `ST3/FONT03.PVR` | 18,464 | 23,936 | 23,723 | — |
| `ST4/FONT03.PVR` | 18,464 | 23,936 | 23,723 | — |
| `ST5/FONT03.PVR` | 18,464 | 23,936 | 23,723 | — |

##### Europe vs Japan

`ST1` accounts for 5 of 34 modified files. Its declared size changes by -344,040 bytes.

| Top folder | Left bytes | Right bytes | Identical | Resized | Same size, changed | Only L / R | Unreadable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `PCM1` | 135,313,150 | 135,313,150 | 823 | 0 | 0 | 0 / 0 | 0 |
| `ST1` | 34,154,008 | 33,809,968 | 288 | 4 | 1 | 2 / 0 | 0 |
| `DPWWW` | 30,330,875 | 30,330,875 | 15 | 0 | 0 | 0 / 0 | 0 |
| `ST6` | 23,738,608 | 24,093,576 | 204 | 3 | 1 | 0 / 0 | 0 |
| `ST7` | 22,026,032 | 22,381,000 | 190 | 3 | 1 | 0 / 0 | 0 |
| `ST9` | 21,554,940 | 21,909,924 | 188 | 4 | 1 | 0 / 0 | 0 |
| `DPETC` | 21,586,089 | 21,586,089 | 8 | 0 | 0 | 0 / 0 | 0 |
| `ST8` | 20,977,228 | 21,332,196 | 183 | 3 | 1 | 0 / 0 | 0 |
| `ST2` | 18,454,224 | 18,459,696 | 197 | 1 | 1 | 0 / 0 | 0 |
| `ST3` | 17,824,944 | 17,830,416 | 222 | 1 | 1 | 0 / 0 | 0 |
| `ST4` | 17,577,776 | 17,583,248 | 222 | 1 | 1 | 0 / 0 | 0 |
| `ST5` | 17,152,752 | 17,158,224 | 192 | 1 | 1 | 0 / 0 | 0 |
| `MIDI` | 7,157,472 | 7,157,472 | 34 | 0 | 0 | 0 / 0 | 0 |
| `(root)` | 8,421,386 | 5,785,962 | 6 | 1 | 0 | 2 / 0 | 0 |
| `DPTEX` | 4,604,480 | 4,604,480 | 18 | 0 | 0 | 0 / 0 | 0 |
| `DPFONT` | 4,028,928 | 4,028,928 | 4 | 0 | 0 | 0 / 0 | 0 |
| `Track 01` | 717,184 | 717,144 | 1 | 3 | 0 | 0 / 0 | 0 |
| `CAPLOGO` | 676,648 | 676,648 | 11 | 0 | 0 | 0 / 0 | 0 |
| `ONES` | 621,408 | 621,408 | 8 | 0 | 0 | 0 / 0 | 0 |
| `BIN` | 558,760 | 558,760 | 7 | 0 | 0 | 0 / 0 | 0 |
| `DPSS` | 378,768 | 378,768 | 65 | 0 | 0 | 0 / 0 | 0 |
| `PALETTE` | 71,104 | 71,104 | 17 | 0 | 0 | 0 / 0 | 0 |

| Extension | Left bytes | Right bytes | Identical | Resized | Same size, changed | Only L / R | Unreadable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `.pvr` | 173,973,328 | 172,449,592 | 1,840 | 21 | 0 | 4 / 0 | 0 |
| `.p04` | 135,313,150 | 135,313,150 | 823 | 0 | 0 | 0 / 0 | 0 |
| `.sfd` | 30,218,240 | 30,218,240 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.pvm` | 27,300,928 | 27,300,928 | 78 | 0 | 9 | 0 / 0 | 0 |
| `.afs` | 19,390,464 | 19,390,464 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.mpb` | 7,109,536 | 7,109,536 | 16 | 0 | 0 | 0 / 0 | 0 |
| `.bin` | 5,293,628 | 5,279,676 | 7 | 1 | 0 | 0 / 0 | 0 |
| `.dat` | 4,745,728 | 4,745,728 | 5 | 0 | 0 | 0 / 0 | 0 |
| `.mlt` | 2,358,880 | 2,358,880 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.osb` | 621,408 | 621,408 | 8 | 0 | 0 | 0 / 0 | 0 |
| `.map` | 413,952 | 413,952 | 3 | 0 | 0 | 0 / 0 | 0 |
| `.dps` | 376,161 | 376,161 | 4 | 0 | 0 | 0 / 0 | 0 |
| `.gif` | 263,637 | 263,637 | 59 | 0 | 0 | 0 / 0 | 0 |
| `.nj` | 172,336 | 172,336 | 8 | 0 | 0 | 0 / 0 | 0 |
| `.jpg` | 117,569 | 117,569 | 7 | 0 | 0 | 0 / 0 | 0 |
| `.drv` | 69,392 | 69,392 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.pal` | 65,536 | 65,536 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.msb` | 47,936 | 47,936 | 18 | 0 | 0 | 0 / 0 | 0 |
| `.ini` | 42,286 | 42,286 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.njm` | 25,596 | 25,596 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.pvp` | 5,568 | 5,568 | 16 | 0 | 0 | 0 / 0 | 0 |
| `.htm` | 1,121 | 1,121 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.txt` | 384 | 344 | 0 | 3 | 0 | 0 / 0 | 0 |

**Only in Europe** · `LOGO2.PVR`, `PAL_MENU.PVR`, `ST1/CAPLOG1E.PVR`, `ST1/CAPLOGO1E.PVR`.

**Embedded textures.** Across 30 changed pairs with GVRT or PVRT headers, 72 chunks match byte for byte within the same files out of 102 on the left and 102 on the right.

| Text file | Left lines | Right lines | Different line positions |
| --- | --- | --- | --- |
| `Track 01/ABSTRACT.TXT` | 6 | 7 | 5 |
| `Track 01/BIBLIOGR.TXT` | 2 | 3 | 2 |
| `Track 01/COPYRIGH.TXT` | 5 | 5 | 1 |

###### Modified files

The 16 largest changes by differing byte count out of 34 modified files.

| Path on left | Left bytes | Right bytes | Differing bytes | Decoded AKLZ differences |
| --- | --- | --- | --- | --- |
| `1ST_READ.BIN` | 1,551,232 | 1,537,280 | 1,356,064 | — |
| `ST6/END1.PVR` | 524,320 | 699,068 | 693,618 | — |
| `ST7/END1.PVR` | 524,320 | 699,068 | 693,618 | — |
| `ST8/END1.PVR` | 524,320 | 699,068 | 693,618 | — |
| `ST9/END1.PVR` | 524,320 | 699,068 | 693,618 | — |
| `ST6/END10.PVR` | 524,320 | 699,068 | 692,223 | — |
| `ST7/END10.PVR` | 524,320 | 699,068 | 692,223 | — |
| `ST8/END10.PVR` | 524,320 | 699,068 | 692,223 | — |
| `ST9/END10.PVR` | 524,320 | 699,068 | 692,223 | — |
| `ST1/MENU2.PVR` | 131,088 | 131,104 | 122,621 | — |
| `ST1/MENU1.PVR` | 131,088 | 131,104 | 121,922 | — |
| `ST1/FONT03.PVR` | 18,464 | 23,936 | 23,723 | — |
| `ST2/FONT03.PVR` | 18,464 | 23,936 | 23,723 | — |
| `ST3/FONT03.PVR` | 18,464 | 23,936 | 23,723 | — |
| `ST4/FONT03.PVR` | 18,464 | 23,936 | 23,723 | — |
| `ST5/FONT03.PVR` | 18,464 | 23,936 | 23,723 | — |

##### Europe vs Taikenban

`ST1` accounts for 5 of 34 modified files. Its declared size changes by -344,040 bytes.

| Top folder | Left bytes | Right bytes | Identical | Resized | Same size, changed | Only L / R | Unreadable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `PCM1` | 135,313,150 | 135,313,150 | 823 | 0 | 0 | 0 / 0 | 0 |
| `ST1` | 34,154,008 | 33,809,968 | 288 | 4 | 1 | 2 / 0 | 0 |
| `DPWWW` | 30,330,875 | 30,330,875 | 15 | 0 | 0 | 0 / 0 | 0 |
| `ST6` | 23,738,608 | 24,093,576 | 204 | 3 | 1 | 0 / 0 | 0 |
| `ST7` | 22,026,032 | 22,381,000 | 190 | 3 | 1 | 0 / 0 | 0 |
| `ST9` | 21,554,940 | 21,909,924 | 188 | 4 | 1 | 0 / 0 | 0 |
| `DPETC` | 21,586,089 | 21,586,089 | 8 | 0 | 0 | 0 / 0 | 0 |
| `ST8` | 20,977,228 | 21,332,196 | 183 | 3 | 1 | 0 / 0 | 0 |
| `ST2` | 18,454,224 | 18,459,696 | 197 | 1 | 1 | 0 / 0 | 0 |
| `ST3` | 17,824,944 | 17,830,416 | 222 | 1 | 1 | 0 / 0 | 0 |
| `ST4` | 17,577,776 | 17,583,248 | 222 | 1 | 1 | 0 / 0 | 0 |
| `ST5` | 17,152,752 | 17,158,224 | 192 | 1 | 1 | 0 / 0 | 0 |
| `MIDI` | 7,157,472 | 7,157,472 | 34 | 0 | 0 | 0 / 0 | 0 |
| `(root)` | 8,421,386 | 5,785,610 | 6 | 1 | 0 | 2 / 0 | 0 |
| `DPTEX` | 4,604,480 | 4,604,480 | 18 | 0 | 0 | 0 / 0 | 0 |
| `DPFONT` | 4,028,928 | 4,028,928 | 4 | 0 | 0 | 0 / 0 | 0 |
| `Track 01` | 717,184 | 717,144 | 1 | 3 | 0 | 0 / 0 | 0 |
| `CAPLOGO` | 676,648 | 676,648 | 11 | 0 | 0 | 0 / 0 | 0 |
| `ONES` | 621,408 | 621,408 | 8 | 0 | 0 | 0 / 0 | 0 |
| `BIN` | 558,760 | 558,760 | 7 | 0 | 0 | 0 / 0 | 0 |
| `DPSS` | 378,768 | 378,768 | 65 | 0 | 0 | 0 / 0 | 0 |
| `PALETTE` | 71,104 | 71,104 | 17 | 0 | 0 | 0 / 0 | 0 |

| Extension | Left bytes | Right bytes | Identical | Resized | Same size, changed | Only L / R | Unreadable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `.pvr` | 173,973,328 | 172,449,592 | 1,840 | 21 | 0 | 4 / 0 | 0 |
| `.p04` | 135,313,150 | 135,313,150 | 823 | 0 | 0 | 0 / 0 | 0 |
| `.sfd` | 30,218,240 | 30,218,240 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.pvm` | 27,300,928 | 27,300,928 | 78 | 0 | 9 | 0 / 0 | 0 |
| `.afs` | 19,390,464 | 19,390,464 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.mpb` | 7,109,536 | 7,109,536 | 16 | 0 | 0 | 0 / 0 | 0 |
| `.bin` | 5,293,628 | 5,279,324 | 7 | 1 | 0 | 0 / 0 | 0 |
| `.dat` | 4,745,728 | 4,745,728 | 5 | 0 | 0 | 0 / 0 | 0 |
| `.mlt` | 2,358,880 | 2,358,880 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.osb` | 621,408 | 621,408 | 8 | 0 | 0 | 0 / 0 | 0 |
| `.map` | 413,952 | 413,952 | 3 | 0 | 0 | 0 / 0 | 0 |
| `.dps` | 376,161 | 376,161 | 4 | 0 | 0 | 0 / 0 | 0 |
| `.gif` | 263,637 | 263,637 | 59 | 0 | 0 | 0 / 0 | 0 |
| `.nj` | 172,336 | 172,336 | 8 | 0 | 0 | 0 / 0 | 0 |
| `.jpg` | 117,569 | 117,569 | 7 | 0 | 0 | 0 / 0 | 0 |
| `.drv` | 69,392 | 69,392 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.pal` | 65,536 | 65,536 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.msb` | 47,936 | 47,936 | 18 | 0 | 0 | 0 / 0 | 0 |
| `.ini` | 42,286 | 42,286 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.njm` | 25,596 | 25,596 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.pvp` | 5,568 | 5,568 | 16 | 0 | 0 | 0 / 0 | 0 |
| `.htm` | 1,121 | 1,121 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.txt` | 384 | 344 | 0 | 3 | 0 | 0 / 0 | 0 |

**Only in Europe** · `LOGO2.PVR`, `PAL_MENU.PVR`, `ST1/CAPLOG1E.PVR`, `ST1/CAPLOGO1E.PVR`.

**Embedded textures.** Across 30 changed pairs with GVRT or PVRT headers, 72 chunks match byte for byte within the same files out of 102 on the left and 102 on the right.

| Text file | Left lines | Right lines | Different line positions |
| --- | --- | --- | --- |
| `Track 01/ABSTRACT.TXT` | 6 | 7 | 5 |
| `Track 01/BIBLIOGR.TXT` | 2 | 3 | 2 |
| `Track 01/COPYRIGH.TXT` | 5 | 5 | 1 |

###### Modified files

The 16 largest changes by differing byte count out of 34 modified files.

| Path on left | Left bytes | Right bytes | Differing bytes | Decoded AKLZ differences |
| --- | --- | --- | --- | --- |
| `1ST_READ.BIN` | 1,551,232 | 1,536,928 | 1,355,438 | — |
| `ST6/END1.PVR` | 524,320 | 699,068 | 693,618 | — |
| `ST7/END1.PVR` | 524,320 | 699,068 | 693,618 | — |
| `ST8/END1.PVR` | 524,320 | 699,068 | 693,618 | — |
| `ST9/END1.PVR` | 524,320 | 699,068 | 693,618 | — |
| `ST6/END10.PVR` | 524,320 | 699,068 | 692,223 | — |
| `ST7/END10.PVR` | 524,320 | 699,068 | 692,223 | — |
| `ST8/END10.PVR` | 524,320 | 699,068 | 692,223 | — |
| `ST9/END10.PVR` | 524,320 | 699,068 | 692,223 | — |
| `ST1/MENU2.PVR` | 131,088 | 131,104 | 122,621 | — |
| `ST1/MENU1.PVR` | 131,088 | 131,104 | 121,922 | — |
| `ST1/FONT03.PVR` | 18,464 | 23,936 | 23,723 | — |
| `ST2/FONT03.PVR` | 18,464 | 23,936 | 23,723 | — |
| `ST3/FONT03.PVR` | 18,464 | 23,936 | 23,723 | — |
| `ST4/FONT03.PVR` | 18,464 | 23,936 | 23,723 | — |
| `ST5/FONT03.PVR` | 18,464 | 23,936 | 23,723 | — |

##### USA vs Japan

`Track 01` accounts for 3 of 7 modified files. Its declared size changes by -72 bytes.

| Top folder | Left bytes | Right bytes | Identical | Resized | Same size, changed | Only L / R | Unreadable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `PCM1` | 135,313,150 | 135,313,150 | 823 | 0 | 0 | 0 / 0 | 0 |
| `ST1` | 33,984,748 | 33,809,968 | 291 | 0 | 2 | 1 / 0 | 0 |
| `DPWWW` | 30,330,879 | 30,330,875 | 14 | 1 | 0 | 0 / 0 | 0 |
| `ST6` | 24,093,576 | 24,093,576 | 208 | 0 | 0 | 0 / 0 | 0 |
| `ST7` | 22,381,000 | 22,381,000 | 194 | 0 | 0 | 0 / 0 | 0 |
| `ST9` | 21,909,924 | 21,909,924 | 193 | 0 | 0 | 0 / 0 | 0 |
| `DPETC` | 21,586,089 | 21,586,089 | 8 | 0 | 0 | 0 / 0 | 0 |
| `ST8` | 21,332,196 | 21,332,196 | 187 | 0 | 0 | 0 / 0 | 0 |
| `ST2` | 18,459,696 | 18,459,696 | 199 | 0 | 0 | 0 / 0 | 0 |
| `ST3` | 17,830,416 | 17,830,416 | 224 | 0 | 0 | 0 / 0 | 0 |
| `ST4` | 17,583,248 | 17,583,248 | 224 | 0 | 0 | 0 / 0 | 0 |
| `ST5` | 17,158,224 | 17,158,224 | 194 | 0 | 0 | 0 / 0 | 0 |
| `MIDI` | 7,157,472 | 7,157,472 | 34 | 0 | 0 | 0 / 0 | 0 |
| `(root)` | 5,787,818 | 5,785,962 | 6 | 1 | 0 | 0 / 0 | 0 |
| `DPTEX` | 4,604,480 | 4,604,480 | 18 | 0 | 0 | 0 / 0 | 0 |
| `DPFONT` | 4,028,928 | 4,028,928 | 4 | 0 | 0 | 0 / 0 | 0 |
| `Track 01` | 717,216 | 717,144 | 1 | 3 | 0 | 0 / 0 | 0 |
| `CAPLOGO` | 676,648 | 676,648 | 11 | 0 | 0 | 0 / 0 | 0 |
| `ONES` | 621,408 | 621,408 | 8 | 0 | 0 | 0 / 0 | 0 |
| `BIN` | 558,760 | 558,760 | 7 | 0 | 0 | 0 / 0 | 0 |
| `DPSS` | 378,768 | 378,768 | 65 | 0 | 0 | 0 / 0 | 0 |
| `PALETTE` | 71,104 | 71,104 | 17 | 0 | 0 | 0 / 0 | 0 |

| Extension | Left bytes | Right bytes | Identical | Resized | Same size, changed | Only L / R | Unreadable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `.pvr` | 172,624,372 | 172,449,592 | 1,859 | 0 | 2 | 1 / 0 | 0 |
| `.p04` | 135,313,150 | 135,313,150 | 823 | 0 | 0 | 0 / 0 | 0 |
| `.sfd` | 30,218,240 | 30,218,240 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.pvm` | 27,300,928 | 27,300,928 | 87 | 0 | 0 | 0 / 0 | 0 |
| `.afs` | 19,390,464 | 19,390,464 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.mpb` | 7,109,536 | 7,109,536 | 16 | 0 | 0 | 0 / 0 | 0 |
| `.bin` | 5,281,532 | 5,279,676 | 7 | 1 | 0 | 0 / 0 | 0 |
| `.dat` | 4,745,728 | 4,745,728 | 5 | 0 | 0 | 0 / 0 | 0 |
| `.mlt` | 2,358,880 | 2,358,880 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.osb` | 621,408 | 621,408 | 8 | 0 | 0 | 0 / 0 | 0 |
| `.map` | 413,952 | 413,952 | 3 | 0 | 0 | 0 / 0 | 0 |
| `.dps` | 376,161 | 376,161 | 4 | 0 | 0 | 0 / 0 | 0 |
| `.gif` | 263,637 | 263,637 | 59 | 0 | 0 | 0 / 0 | 0 |
| `.nj` | 172,336 | 172,336 | 8 | 0 | 0 | 0 / 0 | 0 |
| `.jpg` | 117,569 | 117,569 | 7 | 0 | 0 | 0 / 0 | 0 |
| `.drv` | 69,392 | 69,392 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.pal` | 65,536 | 65,536 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.msb` | 47,936 | 47,936 | 18 | 0 | 0 | 0 / 0 | 0 |
| `.ini` | 42,286 | 42,286 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.njm` | 25,596 | 25,596 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.pvp` | 5,568 | 5,568 | 16 | 0 | 0 | 0 / 0 | 0 |
| `.htm` | 1,125 | 1,121 | 0 | 1 | 0 | 0 / 0 | 0 |
| `.txt` | 416 | 344 | 0 | 3 | 0 | 0 / 0 | 0 |

**Only in USA** · `ST1/CAPLOG1E.PVR`.

**Embedded textures.** Across 2 changed pairs with GVRT or PVRT headers, 0 chunks match byte for byte within the same files out of 2 on the left and 2 on the right.

| Text file | Left lines | Right lines | Different line positions |
| --- | --- | --- | --- |
| `Track 01/ABSTRACT.TXT` | 5 | 7 | 6 |
| `Track 01/BIBLIOGR.TXT` | 2 | 3 | 2 |
| `Track 01/COPYRIGH.TXT` | 4 | 5 | 4 |

###### Modified files

| Path on left | Left bytes | Right bytes | Differing bytes | Decoded AKLZ differences |
| --- | --- | --- | --- | --- |
| `1ST_READ.BIN` | 1,539,136 | 1,537,280 | 1,259,391 | — |
| `ST1/MENU2.PVR` | 131,104 | 131,104 | 3,714 | — |
| `ST1/MENU1.PVR` | 131,104 | 131,104 | 3,511 | — |
| `DPWWW/INDEX.HTM` | 1,125 | 1,121 | 398 | — |
| `Track 01/ABSTRACT.TXT` | 256 | 164 | 252 | — |
| `Track 01/BIBLIOGR.TXT` | 60 | 103 | 100 | — |
| `Track 01/COPYRIGH.TXT` | 100 | 77 | 90 | — |

##### USA vs Taikenban

`Track 01` accounts for 3 of 7 modified files. Its declared size changes by -72 bytes.

| Top folder | Left bytes | Right bytes | Identical | Resized | Same size, changed | Only L / R | Unreadable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `PCM1` | 135,313,150 | 135,313,150 | 823 | 0 | 0 | 0 / 0 | 0 |
| `ST1` | 33,984,748 | 33,809,968 | 291 | 0 | 2 | 1 / 0 | 0 |
| `DPWWW` | 30,330,879 | 30,330,875 | 14 | 1 | 0 | 0 / 0 | 0 |
| `ST6` | 24,093,576 | 24,093,576 | 208 | 0 | 0 | 0 / 0 | 0 |
| `ST7` | 22,381,000 | 22,381,000 | 194 | 0 | 0 | 0 / 0 | 0 |
| `ST9` | 21,909,924 | 21,909,924 | 193 | 0 | 0 | 0 / 0 | 0 |
| `DPETC` | 21,586,089 | 21,586,089 | 8 | 0 | 0 | 0 / 0 | 0 |
| `ST8` | 21,332,196 | 21,332,196 | 187 | 0 | 0 | 0 / 0 | 0 |
| `ST2` | 18,459,696 | 18,459,696 | 199 | 0 | 0 | 0 / 0 | 0 |
| `ST3` | 17,830,416 | 17,830,416 | 224 | 0 | 0 | 0 / 0 | 0 |
| `ST4` | 17,583,248 | 17,583,248 | 224 | 0 | 0 | 0 / 0 | 0 |
| `ST5` | 17,158,224 | 17,158,224 | 194 | 0 | 0 | 0 / 0 | 0 |
| `MIDI` | 7,157,472 | 7,157,472 | 34 | 0 | 0 | 0 / 0 | 0 |
| `(root)` | 5,787,818 | 5,785,610 | 6 | 1 | 0 | 0 / 0 | 0 |
| `DPTEX` | 4,604,480 | 4,604,480 | 18 | 0 | 0 | 0 / 0 | 0 |
| `DPFONT` | 4,028,928 | 4,028,928 | 4 | 0 | 0 | 0 / 0 | 0 |
| `Track 01` | 717,216 | 717,144 | 1 | 3 | 0 | 0 / 0 | 0 |
| `CAPLOGO` | 676,648 | 676,648 | 11 | 0 | 0 | 0 / 0 | 0 |
| `ONES` | 621,408 | 621,408 | 8 | 0 | 0 | 0 / 0 | 0 |
| `BIN` | 558,760 | 558,760 | 7 | 0 | 0 | 0 / 0 | 0 |
| `DPSS` | 378,768 | 378,768 | 65 | 0 | 0 | 0 / 0 | 0 |
| `PALETTE` | 71,104 | 71,104 | 17 | 0 | 0 | 0 / 0 | 0 |

| Extension | Left bytes | Right bytes | Identical | Resized | Same size, changed | Only L / R | Unreadable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `.pvr` | 172,624,372 | 172,449,592 | 1,859 | 0 | 2 | 1 / 0 | 0 |
| `.p04` | 135,313,150 | 135,313,150 | 823 | 0 | 0 | 0 / 0 | 0 |
| `.sfd` | 30,218,240 | 30,218,240 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.pvm` | 27,300,928 | 27,300,928 | 87 | 0 | 0 | 0 / 0 | 0 |
| `.afs` | 19,390,464 | 19,390,464 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.mpb` | 7,109,536 | 7,109,536 | 16 | 0 | 0 | 0 / 0 | 0 |
| `.bin` | 5,281,532 | 5,279,324 | 7 | 1 | 0 | 0 / 0 | 0 |
| `.dat` | 4,745,728 | 4,745,728 | 5 | 0 | 0 | 0 / 0 | 0 |
| `.mlt` | 2,358,880 | 2,358,880 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.osb` | 621,408 | 621,408 | 8 | 0 | 0 | 0 / 0 | 0 |
| `.map` | 413,952 | 413,952 | 3 | 0 | 0 | 0 / 0 | 0 |
| `.dps` | 376,161 | 376,161 | 4 | 0 | 0 | 0 / 0 | 0 |
| `.gif` | 263,637 | 263,637 | 59 | 0 | 0 | 0 / 0 | 0 |
| `.nj` | 172,336 | 172,336 | 8 | 0 | 0 | 0 / 0 | 0 |
| `.jpg` | 117,569 | 117,569 | 7 | 0 | 0 | 0 / 0 | 0 |
| `.drv` | 69,392 | 69,392 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.pal` | 65,536 | 65,536 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.msb` | 47,936 | 47,936 | 18 | 0 | 0 | 0 / 0 | 0 |
| `.ini` | 42,286 | 42,286 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.njm` | 25,596 | 25,596 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.pvp` | 5,568 | 5,568 | 16 | 0 | 0 | 0 / 0 | 0 |
| `.htm` | 1,125 | 1,121 | 0 | 1 | 0 | 0 / 0 | 0 |
| `.txt` | 416 | 344 | 0 | 3 | 0 | 0 / 0 | 0 |

**Only in USA** · `ST1/CAPLOG1E.PVR`.

**Embedded textures.** Across 2 changed pairs with GVRT or PVRT headers, 0 chunks match byte for byte within the same files out of 2 on the left and 2 on the right.

| Text file | Left lines | Right lines | Different line positions |
| --- | --- | --- | --- |
| `Track 01/ABSTRACT.TXT` | 5 | 7 | 6 |
| `Track 01/BIBLIOGR.TXT` | 2 | 3 | 2 |
| `Track 01/COPYRIGH.TXT` | 4 | 5 | 4 |

###### Modified files

| Path on left | Left bytes | Right bytes | Differing bytes | Decoded AKLZ differences |
| --- | --- | --- | --- | --- |
| `1ST_READ.BIN` | 1,539,136 | 1,536,928 | 1,245,324 | — |
| `ST1/MENU2.PVR` | 131,104 | 131,104 | 3,714 | — |
| `ST1/MENU1.PVR` | 131,104 | 131,104 | 3,511 | — |
| `DPWWW/INDEX.HTM` | 1,125 | 1,121 | 398 | — |
| `Track 01/ABSTRACT.TXT` | 256 | 164 | 252 | — |
| `Track 01/BIBLIOGR.TXT` | 60 | 103 | 100 | — |
| `Track 01/COPYRIGH.TXT` | 100 | 77 | 90 | — |

##### Japan vs Taikenban

`(root)` accounts for 1 of 1 modified files. Its declared size changes by -352 bytes.

| Top folder | Left bytes | Right bytes | Identical | Resized | Same size, changed | Only L / R | Unreadable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `PCM1` | 135,313,150 | 135,313,150 | 823 | 0 | 0 | 0 / 0 | 0 |
| `ST1` | 33,809,968 | 33,809,968 | 293 | 0 | 0 | 0 / 0 | 0 |
| `DPWWW` | 30,330,875 | 30,330,875 | 15 | 0 | 0 | 0 / 0 | 0 |
| `ST6` | 24,093,576 | 24,093,576 | 208 | 0 | 0 | 0 / 0 | 0 |
| `ST7` | 22,381,000 | 22,381,000 | 194 | 0 | 0 | 0 / 0 | 0 |
| `ST9` | 21,909,924 | 21,909,924 | 193 | 0 | 0 | 0 / 0 | 0 |
| `DPETC` | 21,586,089 | 21,586,089 | 8 | 0 | 0 | 0 / 0 | 0 |
| `ST8` | 21,332,196 | 21,332,196 | 187 | 0 | 0 | 0 / 0 | 0 |
| `ST2` | 18,459,696 | 18,459,696 | 199 | 0 | 0 | 0 / 0 | 0 |
| `ST3` | 17,830,416 | 17,830,416 | 224 | 0 | 0 | 0 / 0 | 0 |
| `ST4` | 17,583,248 | 17,583,248 | 224 | 0 | 0 | 0 / 0 | 0 |
| `ST5` | 17,158,224 | 17,158,224 | 194 | 0 | 0 | 0 / 0 | 0 |
| `MIDI` | 7,157,472 | 7,157,472 | 34 | 0 | 0 | 0 / 0 | 0 |
| `(root)` | 5,785,962 | 5,785,610 | 6 | 1 | 0 | 0 / 0 | 0 |
| `DPTEX` | 4,604,480 | 4,604,480 | 18 | 0 | 0 | 0 / 0 | 0 |
| `DPFONT` | 4,028,928 | 4,028,928 | 4 | 0 | 0 | 0 / 0 | 0 |
| `Track 01` | 717,144 | 717,144 | 4 | 0 | 0 | 0 / 0 | 0 |
| `CAPLOGO` | 676,648 | 676,648 | 11 | 0 | 0 | 0 / 0 | 0 |
| `ONES` | 621,408 | 621,408 | 8 | 0 | 0 | 0 / 0 | 0 |
| `BIN` | 558,760 | 558,760 | 7 | 0 | 0 | 0 / 0 | 0 |
| `DPSS` | 378,768 | 378,768 | 65 | 0 | 0 | 0 / 0 | 0 |
| `PALETTE` | 71,104 | 71,104 | 17 | 0 | 0 | 0 / 0 | 0 |

| Extension | Left bytes | Right bytes | Identical | Resized | Same size, changed | Only L / R | Unreadable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `.pvr` | 172,449,592 | 172,449,592 | 1,861 | 0 | 0 | 0 / 0 | 0 |
| `.p04` | 135,313,150 | 135,313,150 | 823 | 0 | 0 | 0 / 0 | 0 |
| `.sfd` | 30,218,240 | 30,218,240 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.pvm` | 27,300,928 | 27,300,928 | 87 | 0 | 0 | 0 / 0 | 0 |
| `.afs` | 19,390,464 | 19,390,464 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.mpb` | 7,109,536 | 7,109,536 | 16 | 0 | 0 | 0 / 0 | 0 |
| `.bin` | 5,279,676 | 5,279,324 | 7 | 1 | 0 | 0 / 0 | 0 |
| `.dat` | 4,745,728 | 4,745,728 | 5 | 0 | 0 | 0 / 0 | 0 |
| `.mlt` | 2,358,880 | 2,358,880 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.osb` | 621,408 | 621,408 | 8 | 0 | 0 | 0 / 0 | 0 |
| `.map` | 413,952 | 413,952 | 3 | 0 | 0 | 0 / 0 | 0 |
| `.dps` | 376,161 | 376,161 | 4 | 0 | 0 | 0 / 0 | 0 |
| `.gif` | 263,637 | 263,637 | 59 | 0 | 0 | 0 / 0 | 0 |
| `.nj` | 172,336 | 172,336 | 8 | 0 | 0 | 0 / 0 | 0 |
| `.jpg` | 117,569 | 117,569 | 7 | 0 | 0 | 0 / 0 | 0 |
| `.drv` | 69,392 | 69,392 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.pal` | 65,536 | 65,536 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.msb` | 47,936 | 47,936 | 18 | 0 | 0 | 0 / 0 | 0 |
| `.ini` | 42,286 | 42,286 | 2 | 0 | 0 | 0 / 0 | 0 |
| `.njm` | 25,596 | 25,596 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.pvp` | 5,568 | 5,568 | 16 | 0 | 0 | 0 / 0 | 0 |
| `.htm` | 1,121 | 1,121 | 1 | 0 | 0 | 0 / 0 | 0 |
| `.txt` | 344 | 344 | 3 | 0 | 0 | 0 / 0 | 0 |

###### Modified files

| Path on left | Left bytes | Right bytes | Differing bytes | Decoded AKLZ differences |
| --- | --- | --- | --- | --- |
| `1ST_READ.BIN` | 1,537,280 | 1,536,928 | 1,240,739 | — |

#### Executables and code

| Build | Executable | Bytes | SHA-256 |
| --- | --- | --- | --- |
| Europe | `1ST_READ.BIN` | 1,551,232 | `c100cf78ffbad77407fd1a29f0d002f0c9827f2d5fc7828dcc203c651b04c240` |
| USA | `1ST_READ.BIN` | 1,539,136 | `93c26b170ac5630853d84e5b4aaf4517cccf743c1949ac1d181853001df8bed3` |
| Japan | `1ST_READ.BIN` | 1,537,280 | `dde79c3944134405a0576df445f8af5e2da69396c142c102f4ab70fa08066d46` |
| Taikenban | `1ST_READ.BIN` | 1,536,928 | `8214daa1b53f2fe21147f40f56a8358c87f77c46337cff3d2e7ca8e6a8ef9587` |

| Comparison | Differing bytes | Unpaired tail | Same positions (%) |
| --- | --- | --- | --- |
| Europe vs USA | 1,354,987 | 12,096 | 12.650912 |
| Europe vs Japan | 1,356,064 | 13,952 | 12.581484 |
| Europe vs Taikenban | 1,355,438 | 14,304 | 12.621839 |
| USA vs Japan | 1,259,391 | 1,856 | 18.175457 |
| USA vs Taikenban | 1,245,324 | 2,208 | 19.089411 |
| Japan vs Taikenban | 1,240,739 | 352 | 19.28998 |

Byte counts include any unmatched tail. Moving a block can change many positions without changing its contents.

| Field | Europe | USA | Japan | Taikenban |
| --- | --- | --- | --- | --- |
| Entry point | — | — | — | — |
| SDK / library builds | Shinobi Ver 1.42, bu Ver 1.44, gdFs Ver 1.07, pd Ver 1.46, syStart Ver 1.07 | Shinobi Ver 1.42, bu Ver 1.44, gdFs Ver 1.07, pd Ver 1.46, syStart Ver 1.07 | Shinobi Ver 1.42, bu Ver 1.44, gdFs Ver 1.07, pd Ver 1.46, syStart Ver 1.07 | Shinobi Ver 1.42, bu Ver 1.44, gdFs Ver 1.07, pd Ver 1.46, syStart Ver 1.07 |

Each non-overlapping 32-byte block unique among the left file's blocks is searched at every even offset on the right. Only unique matches count. These cover both code and data.

| Comparison | Eligible blocks | Same offset | Moved |
| --- | --- | --- | --- |
| Europe vs USA | 44,472 | 1,515 | 29,685 |
| Europe vs Japan | 44,472 | 1,515 | 28,865 |
| Europe vs Taikenban | 44,472 | 1,515 | 28,685 |
| USA vs Japan | 44,013 | 2,879 | 28,248 |
| USA vs Taikenban | 44,013 | 2,879 | 28,090 |
| Japan vs Taikenban | 43,959 | 2,920 | 28,750 |

##### Port compatibility

Select the build by SHA-256. Verify entry points, hooks and asset lookups against each build before reusing an address map.

#### Save compatibility

| Field | Europe | USA | Japan | Taikenban |
| --- | --- | --- | --- | --- |
| Product number | T7008D 50 | T1209N | T1208M | 6107358 |
| Filename candidates | Unresolved | Unresolved | Unresolved | Unresolved |

Check VMU filename collisions and version fields on a spare card. Matching identifiers alone cannot establish save compatibility.

