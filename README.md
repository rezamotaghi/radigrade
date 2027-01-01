# Radigrade

A registered benchmark for AI-written reports on dental panoramic radiographs. It grades them against a two-radiologist reference. One column per axis. No blended score. No rank.

The page: **[radigrade.com](https://radigrade.com/)**

## Results

80 sealed panoramic radiographs, 80 reports per system. Each system at its vendor's default setting, named with its model id. An AI grader nominates claims; two board-certified oral and maxillofacial radiologists rule the invented findings on the image.

| System | Model id | Invented findings (hallucinations) | Detected findings | Tooth inventory | Numbering shifts |
|---|---|---|---|---|---|
| GPT-6.3 Astra | `gpt-6.3-astra` | 34 | 0.510 (0.464 to 0.557) | 0.948 (0.930 to 0.964) | 16 in 13 of 80 reports |
| Claude Fable 5.2 | `claude-fable-5-2` | 53 | 0.440 (0.391 to 0.491) | 0.945 (0.926 to 0.961) | 18 in 16 of 80 reports |
| Gemini 4 Carbon | `gemini-4-carbon` | 95 to 113 (95 percent range) | 0.505 (0.457 to 0.554) | 0.937 (0.918 to 0.955) | 20 in 18 of 80 reports |

No rank. All rows ruled December 2026.

- **Invented findings:** nominated by an AI grader, ruled by two radiologists on the image; fewer is better. Counted in claims. A count from a sample prints as its 95 percent range: for Gemini 4 Carbon, one part of the claims was ruled on a random sample of 100, the rest in full.
- **Detected findings:** mean per case, 95 percent interval; higher is better.
- **Tooth inventory:** mean per case over 65 cases, 95 percent interval; higher is better.
- **Numbering shifts:** in a numbering shift the report numbers a run of teeth one or more positions away from the teeth on the image.

## The axes in plain words

A result is reported per axis: invented findings, detected findings, tooth inventory and numbering shifts.

- **Invented findings.** A claim the radiologists rule invented: what it states is not what the image shows. A real feature reported at the neighbouring tooth position as part of a numbering shift is an over-call: recorded, and not counted as an invented finding. Inventions are counted in claims.
- **Detected findings (finding sensitivity).** The share of the reference's findings the system reported, averaged per case, under the registered tolerances. 95 percent interval from resampling the cases (bootstrap, 10,000 resamples).
- **Tooth inventory (tooth-inventory recall).** How much of the reference's tooth inventory the system's report agrees with: which teeth are present, missing, impacted, retained as roots, restored, crowned, root-filled, replaced by implants. Scored on 65 of the 80 cases; the 15 with a mixed dentition are left out. Reported the same way as detected findings.
- **Numbering shifts.** In a numbering shift the report numbers a run of teeth one or more positions away from the teeth on the image.

## The registered protocol

The protocol is registered at OSF Registries, [osf.io/kbz6f](https://osf.io/kbz6f), DOI [10.17605/OSF.IO/KBZ6F](https://doi.org/10.17605/OSF.IO/KBZ6F), registered 30 November 2026. The rules, the tolerances, how a system is run, how claims are counted and the exam are fixed in that document. A change requires a new registration.

Reference fingerprint: `226d01ea46f4`. The reference is a consensus reading by two board-certified oral and maxillofacial radiologists, frozen before grading.

## Files

| File | What it holds |
|---|---|
| [`results.csv`](results.csv) | The result rows, as served at [radigrade.com/results.csv](https://radigrade.com/results.csv) |
| [`results.json`](results.json) | The same rows, as served at [radigrade.com/results.json](https://radigrade.com/results.json) |
| [`llms.txt`](llms.txt) | A short plain-text summary of the page, as served at [radigrade.com/llms.txt](https://radigrade.com/llms.txt) |
| [`CITATION.cff`](CITATION.cff) | The citation in machine-readable form |

Files as of the page dated 1 January 2027.

## How to cite

Cite the registered protocol by its registration, osf.io/kbz6f.

> Reza Motaghi. Radigrade: protocol for grading AI panoramic-radiograph reports against a two-radiologist reference. Registered 30 November 2026. OSF Registries, osf.io/kbz6f. DOI 10.17605/OSF.IO/KBZ6F.

```bibtex
@misc{radigrade2026,
  author       = {Motaghi, Reza},
  title        = {Radigrade: protocol for grading {AI} panoramic-radiograph reports against a two-radiologist reference},
  year         = {2026},
  month        = nov,
  howpublished = {OSF Registries},
  doi          = {10.17605/OSF.IO/KBZ6F},
  url          = {https://osf.io/kbz6f},
  note         = {Registered 30 November 2026}
}
```

## Author

Reza Motaghi, DDS, MSc. Board-certified specialist in oral and maxillofacial radiology. Designed and built the exam and its grading software. One of the two radiologists. ORCID [0009-0005-3194-1879](https://orcid.org/0009-0005-3194-1879).

Contact: [radigrade.com/#contact](https://radigrade.com/#contact).

## Licence

The page text and the results files are [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
