Welcome to the PHANTOM wiki!


# PHANTOM
### Profile and Halo Analysis for Numerous Theoretical dark Matter Observables

[![MATLAB](https://img.shields.io/badge/MATLAB-R2020a%2B-blue?logo=mathworks)](https://www.mathworks.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/matc-thaher/PHANTOM/blob/main/LICENSE)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.19700919-blue)](https://doi.org/10.5281/zenodo.19700919)

---

PHANTOM is an open-source MATLAB toolbox for computing dark matter halo properties
across multiple dark matter models. It provides a unified, modular interface for:

- NFW and Einasto halo density profiles
- Concentration–mass relations from multiple published models
- Suppression transfer functions for WDM and FDM relative to CDM
- Fuzzy dark matter (FDM) soliton core physics and core-halo mass relations

PHANTOM is developed and maintained by **Mohammad Abu Thaher Chowdhury**.

---

## Requirements

| Requirement | Details |
|---|---|
| MATLAB | R2020a or later |
| Toolboxes | None required |
| GNU Octave | Core functions compatible (see [Octave Compatibility](Octave-Compatibility)) |

---

## Quick Start

```matlab
% NFW density profile
r   = logspace(-2, 1, 200);   % radii [Mpc/h]
rho = phantom.profiles.nfw(r, 1e7, 0.5);

% Concentration-mass relation (Diemer & Kravtsov 2015)
c = phantom.concentration.diemer(1e12, 0.0);

% FDM core-halo mass (Schive et al. 2014)
Mc = phantom.fdm.corehalo_schive(1e10, 0.0, 1.0);

% WDM suppression transfer function
k = logspace(-1, 2, 300);    % wavenumber [h/Mpc]
T = phantom.suppression.wdm(k, 3.0);
```

→ See **[Installation](Installation)** for setup instructions.

---

## Modules

| Module | Namespace | Description |
|---|---|---|
| Halo Profiles | `phantom.profiles` | NFW & Einasto density, enclosed mass, gravitational potential |
| Concentration | `phantom.concentration` | Bullock+2001, Diemer & Kravtsov 2015, Klypin+2016, and more |
| FDM Soliton | `phantom.fdm` | Soliton profile; core-halo mass relations (Schive, Mocz, Thaher) |
| Suppression | `phantom.suppression` | WDM and FDM transfer function suppression factors |
| Utilities | `phantom.utils` | Critical density, overdensity radii (R200, Rvir), mean density |

---

## Documentation Pages

| Page | Description |
|---|---|
| [Installation](Installation) | Clone, path setup, and `.mltbx` install option |
| [Halo Profiles](Halo-Profiles) | NFW, Einasto — function list and usage |
| [Concentration Relations](Concentration-Relations) | All supported concentration–mass models |
| [FDM Soliton Physics](FDM-Soliton) | Soliton profile and core-halo mass relations |
| [Suppression Functions](Suppression-Functions) | WDM and FDM transfer functions |
| [Cosmological Utilities](Cosmological-Utilities) | Critical density, R200, Rvir |
| [Octave Compatibility](Octave-Compatibility) | Notes on running PHANTOM in GNU Octave |

> 📌 This wiki is actively being built. Pages are added incrementally — check back for updates.

---

## Citation

If you use PHANTOM in your research, please cite:

```bibtex
@software{chowdhury_2026_phantom,
  author    = {Chowdhury, Mohammad Abu Thaher},
  title     = {PHANTOM: Profile and Halo Analysis for Numerous
               Theoretical dark Matter Observables},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.19700919},
  url       = {https://doi.org/10.5281/zenodo.19700919}
}
```

For the core-halo mass relation introduced in PHANTOM, also cite:
> Chowdhury, Mohammad Abu Thaher et al. (in prep.). *[Core-halo mass relation paper]*.

---

## Key References Implemented

- Schive et al. (2014). *Nature Physics*, 10, 496–499.
- Mocz et al. (2017). *MNRAS*, 471, 4559–4570.
- Navarro, Frenk & White (1997). *ApJ*, 490, 493.
- Diemer & Kravtsov (2015). *ApJ*, 799, 108.
- Bullock et al. (2001). *MNRAS*, 321, 559–575.
- Klypin et al. (2016). *MNRAS*, 457, 4340–4359.

---

## Contributing & Issues

Found a bug or want to request a feature?
→ Open an [Issue](https://github.com/matc-thaher/PHANTOM/issues) or see
[CONTRIBUTING.md](https://github.com/matc-thaher/PHANTOM/blob/main/CONTRIBUTING.md).

---

*MIT License — see [LICENSE](https://github.com/matc-thaher/PHANTOM/blob/main/LICENSE)*