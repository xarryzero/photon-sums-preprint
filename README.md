# Which Photon Sums Retain a Spectral Decision under Unknown Brightness?

[Zenodo · 10.5281/zenodo.25304881](https://doi.org/10.5281/zenodo.25304881) · [Kaizhe Zhang on ORCID](https://orcid.org/0009-0007-5676-122X) · [Mingkang Zhao on ORCID](https://orcid.org/0009-0003-4485-8092)

Kaizhe Zhang ([ORCID](https://orcid.org/0009-0007-5676-122X)) and Mingkang Zhao ([ORCID](https://orcid.org/0009-0003-4485-8092))

Original material © 2026 Kaizhe Zhang and Mingkang Zhao, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party materials, software, templates and data retain their original terms.

[Preprint](Entropy134-AtomDB-Paper.pdf) · [Supplement](Entropy134-AtomDB-Supplement.pdf) · [中文预印本](Entropy134-AtomDB-Chinese.pdf) · [English sources](Entropy134-AtomDB-LaTeX.zip) · [中文源文件](Entropy134-ChineseSource.zip)

Which photon counts should a detector keep when the applicable atomic data release is unknown? In a proposed 850 ks XRISM/Resolve observation, one rule must work across two AtomDB releases. Under the stated fixed-width Poisson model at 5% size, retaining a companion count and pooling 20 selected channels guarantees power above 84.25%. With the same companion count and all 44 peak channels pooled, guaranteed power is below 78.65% for every rule.

## Reproduction

Use [Formal](Entropy134-Formal.zip) and [Closing](Entropy134-Closing.zip) together for the Lean proofs and their verification instructions. [Detector replay](Entropy134-DetectorReplay.ipynb), [instrument inputs](Entropy132-Instrument.zip), [instrument checks](Entropy134-InstrumentChecks.zip) and [independent audit](Entropy134-DirectAudit.zip) accompany the proofs. Download the named files into the same working directory before extraction. The optional author-copy hash comparison in Formal refers to the frozen review edition. Use SHA256SUMS.txt for the public edition.

Lean verifies mathematical implications under the model assumptions. Instrument calibration, numerical input files and physical interpretation require their own checks.

[Related research notes](https://github.com/xarryzero/information-retention)
