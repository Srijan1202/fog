# ICEAMST-309: changes from the submitted paper to the camera-ready version

- Submitted: `ICEAMST-309_submitted.pdf` (14 Nov 2026)
- Camera-ready: `ICEAMST-309_camera_ready.pdf` / `.docx` (17 Nov 2026)
- Response to reviewers: `ICEAMST-309_response_to_reviewers.pdf` / `.docx`

The changes below were found by a sentence-level comparison of the two PDFs.

## A. Sentences added

**Sec. II-B, Workload (R1.2, R2.2)**
> We used fixed-work matrix multiplication for three reasons. It makes the work of every job identical and deterministic, which allowed HOT and COOL to be matched to within 0.05 % in cold latency; it lets the CPU duty of each class be set precisely (0.994 and 0.385); and matrix multiplication is the main operation in the dense layers of neural-network inference. It does not reproduce the memory, I/O or accelerator behaviour of real inference (Sec. III-L).

**Sec. II-C, Orderings and sequences (R1.3, R2.4)**
> The start temperature of 77 °C was set about 4 °C below the 80.8 °C knee, so that whether a sequence crosses the knee depends on its ordering. A common start state also removes carry-over between sequences. A 600-job sequence lasts about 2 min, which gives the blocked orderings a 60 s HOT block. Other start temperatures were not tested (Sec. III-L).

**Sec. II-E, Thermal knee (R1.5)**
> The knee is expressed in the same sysfs temperature that is used in Experiment 3: it is the lowest sysfs temperature at which the firmware clock read below 98 % of its maximum. Time above the knee is therefore measured on the same temperature scale. Its resolution is limited by the 0.487 °C sensor step and the 0.2 s sampling interval, which are the same for every ordering.

**Sec. II-G, Statistics (R2.5)**
> Because P99 is computed per sequence and then summarised by the median over 10 sequences, a single extreme job or sequence has limited influence on the comparison. We also report P95, which is less sensitive to extremes (Table II), and the pooled P99 over all 6,000 jobs as a check (Sec. III-J).

**Sec. III-A, moved from the Fig. 1 caption (R1.7)**
> Points are jittered by ±0.15 °C for visibility.

**Sec. III-E, moved from the Fig. 3 caption (R1.7)**
> For each ordering the line is the median and the band the interquartile range over its 10 sequences, all aligned at the start of the sequence:

**Sec. III-J, moved from the Fig. 7 caption (R1.7)**
> The first sequence needed no cooldown.

**Sec. III-L, Limitations (R2.3)**
> Only one matched HOT/COOL pair was validated; other duty ratios and mixes were not tested.

## B. Sentences rewritten

| Where | Submitted | Camera-ready |
|---|---|---|
| Sec. I-B (R1.6) | We propose no new scheduling algorithm and do not claim that ordering never matters. | This study does not propose a new scheduling algorithm, and its findings do not imply that job ordering is ineffective in general. |
| Sec. III-L (R1.1) | We used a single device in a single environment, and the bare-board configuration was confirmed only afterwards, not logged on the day. | We used a single device in a single environment, so variation between boards was not tested, and the bare-board configuration was confirmed only afterwards, not logged on the day. |
| Sec. IV, future scope (R1.1, R1.3, R1.4, R2.3) | They are: hot blocks long enough to reach the deep throttling plateau, within safe limits; fixed initial temperatures and controlled ambient conditions; tail-focused designs sized by a power analysis that uses the variance we report; and tests on other boards, other cooling setups and real inference workloads. | They are: repeating the study on several boards and cooling setups; hot blocks long enough to reach the deep throttling plateau, within safe limits; several fixed initial temperatures, with ambient temperature logged; other HOT/COOL duty ratios and mixes; tail-focused designs sized by a power analysis that uses the variance we report; and real inference workloads. |
| Sec. III-H heading (R1.6) | Why temperature changed but latency did not, and replace its first paragraph with: | Thermal Effect Without a Latency Effect |
| Sec. III-K heading (R1.6) | Other explanations, and what the data support, then replace the three parts: | Alternative Explanations and Supported Claims |
| Sec. IV paragraph label (R1.6) | What this means in practice. | Practical implications. |
| Sec. I-A | The order matters in a literal, physical world . | The order matters in a literal, physical sense. |
| Sec. I-B | …slowed by enoughSo if a reordering… | …slowed by enough. So, if a reordering… |
| Sec. III-E | Ordering changed the thermal trajectory, as can be seen in Fig. 3 shows that the temperature curves depend strongly on ordering: | Ordering changed the thermal trajectory. Fig. 3 shows that the temperature curves depend strongly on ordering. |
| Sec. III-L | …since the protocol's sweep over three start temperatures was not run.Only one matched… | Missing space added; the sentences were split. |
| Table III caption | …TWO-SIDED BOOTSTRAP P, HOLM DECISION, CLIFF'S Δ | …TWO-SIDED BOOTSTRAP p, HOLM DECISION, CLIFF'S δ |
| Fig. 1 caption (R1.7) | Experiment 1: firmware ARM clock against SoC temperature (6,894 samples at 5 Hz, four-core load). The knee (80.8 °C) is the lowest temperature at which the clock fell below 98 % of its maximum. Points are jittered by ±0.15 °C for visibility. | Experiment 1: firmware ARM clock against SoC temperature (6,894 samples at 5 Hz). |
| Fig. 7 caption (R1.7) | Exploratory: cooldown before each sequence, time above the knee, and P99 per sequence against session time. The first 70 min show long cooldowns and, for the blocked orderings, long times above the knee and higher P99. (The first sequence needed no cooldown.) | Exploratory: cooldown, time above the knee and P99 per sequence against session time. |
| Sec. II, procedure item 3 | The fix was a paced warm-up (A5), which was approved by the experimenter's assistant under delegation and accepted by the experimenter afterwards. | The fix was a paced warm-up (A5). |
| Sec. III-L | Amendment A5 was approved under delegation before the experimenter had reviewed it, and two runs of Experiment 2 ended inconclusive before G2 was decided. | Two runs of Experiment 2 ended inconclusive before G2 was decided. |
| Author block | First author's institutional email | First author's personal email |

## C. Sentences removed

- Sec. II-C: the repeated introduction "Four orderings were tested (names follow the protocol):".
- Sec. III-E: the leftover fragments "shows the same thing per sequence." and "Each point is one sequence and the bar is the median of the ordering."
- Fig. 2 caption (R1.7): "The preregistered OLS slope and its cluster-bootstrap CI summarise a step at the 80.8 °C knee."
- Fig. 6 caption (R1.7): "Not the preregistered statistic; pooled tails are dominated by a few early-session sequences."

## Highlighted copy

`ICEAMST-309_changes_highlighted.pdf` / `.docx` (20 Nov 2026) is the revised paper with the changes marked by highlighting. It was made from version 8. Its text matches the camera-ready version except for two small details: the first author's email and the comma in "So, if a reordering…" (Sec. I-B).
