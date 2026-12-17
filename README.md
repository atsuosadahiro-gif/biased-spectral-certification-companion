# Bias Thresholds and the Cost of Spectral Certification Near a Geometric Transition

Atsuo Sadahiro · [ORCID 0009-0007-0245-0426](https://orcid.org/0009-0007-0245-0426)

[Published Hexagon preprint (2612.03087v1)](https://hexagonmath.org/2612.03087v1)

Source version 1.0.0-RC1. The unchanged ZIP is the source submitted for this Hexagon version. It contains the complete manuscript LaTeX and accompanying verification files. Read the paper in PDF format at the Hexagon preprint link above.

## Abstract

We test whether a spectral law is concentrated below a gap or supported above it. Each binary Fourier observation at time t costs max(1,t)^α, with 2 < α ≤ 6. Its conditional mean may deviate from its nominal value by up to β, depending on the action and the history. Near a geometric transition we determine the minimax cost up to constant factors for both pathwise and worst-case expected budgets. Two bias thresholds govern the cost increase. Between them, only the initially cheaper geometry incurs an increasing penalty. Reducing the error target e contributes a factor of log(1/e) for either budget. The lower bound controls relative entropy at resonant times by spreading a common spectral component over an interval. A localized Fourier statistic attains the orders. We characterize identifiability, bound discretization errors and give a finite example in which a two-stage test costs less than any test restricted to one deterministic time.

## Verification

Download and extract `DIRAC-P4-v1.0.0-RC1-Hexagon.zip`. Use a standard Python 3 environment from the extracted folder, after reviewing the code.

```sh
python3 -IB anc/verify.py
```

The scripts check finite or computational parts of the work. The mathematical arguments are in the manuscript.

## AI use and human review

The manuscript is primarily AI-generated. OpenAI ChatGPT was used extensively in mathematical derivations, proof development, drafting and preparation of computational checks. The author reports checking and understanding the research objective and main conclusions; the proofs and verification code have not been reviewed in full by the author. These are internal computational checks. No independent peer review, formal verification, or determination of priority is claimed.

## License

Copyright © 2026 Atsuo Sadahiro. All contents of the unmodified submitted source archive (manuscript, original verification code and data), and the author's accompanying documentation, are offered under Creative Commons Attribution 4.0 International, to the extent of the author's rights. License: https://creativecommons.org/licenses/by/4.0/ .

## Integrity

The archive is unchanged from the submitted source. The SHA-256 checksum is in SHA256SUMS.
