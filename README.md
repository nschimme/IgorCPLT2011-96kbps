# IgorC Public AAC Listening Test @ 96 kbps (July 2011)

Mirror of the sample set and results of the public AAC listening test run by
IgorC at 96 kbps, published at:
https://listening-tests.hydrogenaudio.org/igorc/aac-96-a/results.html

The 20 reference samples are stored as FLAC (`NN_name.flac`, 16-bit, 44.1 kHz,
stereo). The results page gives only sample numbers, not names or sources.

Codecs tested (approximately 96 kbps): Nero, QuickTime CVBR, QuickTime TVBR,
FhG, CT CBR, plus a low anchor. Overall bootstrap means over 280
results: Nero 3.698, CVBR 4.391, TVBR 4.342, FhG 4.253, CT 4.039,
low anchor 1.545.

| # | File | Name | Length [s] |
|--:|------|------|-----------:|
| 1 | `01_reunion_blues.flac` | Reunion Blues (jazz) (Lars Erstrand, TEST CD 4 XRCD24; name per Kamedo2PLT2012 `25rb_`) | 30.0 |
| 2 | `02_castanets.flac` | Castanets (name per IgorCPBLT2020 `01 castanets`) | 9.2 |
| 3 | `03_berling_drug.flac` | Berling Drug (name per IgorCPBLT2020) | 13.1 |
| 4 | `04_enola.flac` | Enola (name per IgorCPBLT2020 `05 Enola`) | 28.3 |
| 5 | `05_symphony_no3_d_minor.flac` | Symphony No. 3 in D minor, Vienna Philharmonic (name supplied manually) | 30.0 |
| 6 | `06_toms_dinar.flac` | Tom's Dinar (vocal) (name per Kamedo2PLT2012 `24td_`) | 19.9 |
| 7 | `07_i_want_to_break_free.flac` | I Want to Break Free (Single Remix), Queen (name supplied manually) | 21.6 |
| 8 | `08_great_wisdom.flac` | Great Wisdom, Skinny Puppy (name supplied manually) | 27.7 |
| 9 | `09_fugue_bwv892.flac` | Prelude & Fugue in B major, BWV 892: Fugue (J. S. Bach; name supplied manually) | 9.2 |
| 10 | `10_jerkin_back_n_forth.flac` | Jerkin' Back 'N' Forth, Devo (name supplied manually) | 30.3 |
| 11 | `11_blackwater_park.flac` | Blackwater Park, Opeth (name supplied manually) | 20.3 |
| 12 | `12_three_cowboy_songs.flac` | Three Cowboy Songs, Dave Grusin (name supplied manually) | 15.5 |
| 13 | `13_convulsion.flac` | Convulsion, Skinny Puppy (name supplied manually) | 9.7 |
| 14 | `14_trumpet.flac` | Trumpet (name per IgorCPBLT2020 `06 trumpet`) | 10.0 |
| 15 | `15_atrain.flac` | ATrain (jazz) (name per Kamedo2PLT2012 `12at_`) | 19.1 |
| 16 | `16_enchantment.flac` | Enchantment, Paradise Lost (name supplied manually) | 28.0 |
| 17 | `17_experiencia.flac` | experiencia (Latin) (name per Kamedo2PLT2012 `22ex_`) | 20.0 |
| 18 | `18_male_speech_english.flac` | Male Speech (English), mono (AcoustID match, score 0.99) | 18.0 |
| 19 | `19_quiet_live_atlanta_1993.flac` | Quiet (Live in Atlanta, 1993), The Smashing Pumpkins (name supplied manually) | 16.2 |
| 20 | `20_on_the_rooftop_with_quasimodo.flac` | On the Rooftop with Quasimodo, Apocalyptica (name supplied manually) | 30.0 |

Names come from the other mirrored sets (clips shared with them), an AcoustID
lookup (sample 18) and manual identification. The test itself published only
sample numbers; `NN` in each filename is the sample number used in the results
files.

## Layout

- `NN_name.flac` — the reference samples.
- `results/` — the listener results: `Analysis/` (combined ratings,
  bootstrap output, per-sample Chunky tables), `Sorted by sample/`,
  `Sorted by listener/` (raw ABC/HR result files) and `key_AAC_2011.key`
  (the codec key).
- `supporting/` — the saved results page (`results.webarchive`, `results.html`)
  and its two plots (`nonblocked_means.png`, `nonblocked_means_all.png`).
