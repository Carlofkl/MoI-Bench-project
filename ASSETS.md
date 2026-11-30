# Asset provenance

Manuscript: user-supplied `_ArXiv__MI_Bench.pdf`, 36 pages (copied unchanged to `assets/paper/MoI-Bench.pdf`).

| Asset | Source |
| --- | --- |
| overview.webp | Manuscript page 2, Figure 1, cropped without its caption |
| statistics.webp | Manuscript page 6, Figure 2, cropped without its caption |
| qualitative.webp | Manuscript page 13, Figure 3, cropped without its caption |
| example-*.webp | Corresponding row from Figure 3, retaining model headings |
| capabilities.webp | Re-rendered from the existing capability_radars/radar_data.json snapshot, with uniform 11 pt regular text; includes legend and radial scales |
| heatmap.webp | Author-provided updated `behavior_content_heatmaps_combined.pdf` |
| quality-deployability.webp | Author-provided `qd_tier.pdf` |
| favicon.svg | Simple original four-cell mark created for this website |

The website uses the paper's existing measurements and examples. No new model outputs or scores were generated. Source figure text and model labels are retained. No VBench imagery or video is reused.

`assets/images/supplement/01.webp`–`24.webp`: individually cropped examples from manuscript Figures 7–8 (pages 33–34), preserving model labels, inputs, outputs and instructions.
Color palette follows https://carlofkl.github.io/dreamlite/ (#2563eb, #1d4ed8, #f8fafc, #1e293b, #64748b, #e2e8f0).

Supplement examples updated from `_ArXiv__MI_Bench (1).pdf` (39 pages), Figures 7–12 on pages 34–39: 64 separate crops preserving original titles, prompts and model labels. Examples 63–64 retain their full-width layouts. Paper download is unchanged.

Website renamed to MoI-Bench / MoI-Eval. The downloadable PDF filename is MoI-Bench.pdf; its manuscript contents remain the supplied version pending a renamed manuscript.

Sample 13 uses `13.svg`, which embeds the original WebP and corrects only the heading to Local (Addition); the input, outputs and instruction remain unchanged.

2026-11-30 update: overview.webp is Figure 1 from `_ICML27_MoI_Bench (2).pdf`, page 2. capabilities.webp is rendered from the updated `Desktop/ICML2027 MoI-Bench/pdf/capability_radars.pdf` (2026-11-26); its DreamLite and Ovis-U1 criterion values match manuscript Table 4. Overall quality is presented as an HTML table transcribed from manuscript Table 2. The old deployment/tier figure is no longer displayed.
