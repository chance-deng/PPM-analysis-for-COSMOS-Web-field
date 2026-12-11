# PPM results for SMGs and SFG control samples

This release contains two FITS catalogs of results from the Poisson Probability Method (PPM).

| File | Contents |
| --- | --- |
| `449SMG_PPM_catalog.fits` | The full sample of 449 submillimeter galaxies (SMGs), including 274 with an associated overdensity candidate and 175 without one. Replaces the association-only SMG table `274unique_SMG_assocwith_ovcandidates.fits`. |
| `3005unique_SFG_assocwith_ovcandidates.fits` | 3,005 unique star-forming galaxy (SFG) control beacons with an associated overdensity candidate. |

The SMG parent sample was drawn from A³COSMOS v20220606 (Liu et al. 2019 and Adscheid et al. 2024). The background galaxy sample for the Python PPM analysis used the LePHARE `zfinal` values from COSMOS2025 (COSMOS-Web DR1, v1).

[Overview figure](https://github.com/chance-deng/PPM-analysis-for-COSMOS-Web-field/blob/main/Figure/image.png)


For the SFG control catalog, apply the Table 1 thresholds to the catalog measurements using the density contrast `peak_ov_density - 1`.

## SMG PPM catalog

The table has one row per SMG. Missing numerical values are stored as NaN. The three recomputed `R_w` values without a 1% crossing within 5 arcmin of the peak are also stored as NaN.

| Column | Description |
| --- | --- |
| `A3COSMOS_ID` | SMG identifier in A³COSMOS v20220606. |
| `COSMOS2025_ID` | Identifier of the matched COSMOS2025 counterpart. |
| `RAdeg`, `DEdeg` | SMG beacon right ascension and declination (J2000, degrees). |
| `z` | Adopted redshift of the SMG. |
| `z_source` | Source of the adopted redshift. Values are `CO_CII` (CO/[C II] spectroscopy), `other_spec` (other spectroscopy), and `photo` (photometric redshift). |
| `zfinal` | LePHARE `zfinal` redshift of the matched COSMOS2025 counterpart. |
| `flux_850` | Estimated observed-frame 850 µm flux density (mJy). |
| `logMstar`, `logSFR` | Base-10 logarithms of stellar mass in solar masses and star formation rate in solar masses per year. |
| `has_PPM` | True if the SMG has an associated candidate in the cumulative Category E sample. |
| `PPM_source` | Implementation used for the selected candidate. Values are `Python`, `Gianluca`, and `none` for sources without an association. |
| `PPM_category` | Highest assigned category (A, B, C, D, or E). A is the most stringent. `none` indicates no association. |
| `z_PPM` | Beacon redshift used in the PPM analysis. It can differ from the adopted sample redshift `z`. |
| `z_ov`, `ez_ov` | Candidate overdensity redshift and its redshift uncertainty. |
| `sig_ov` | PPM detection significance in units of σ. |
| `Nselected` | Number of galaxies selected for the PPM candidate, used as a richness estimate. |
| `delta_z` | Absolute difference between `z_ov` and `z_PPM`. |
| `dz_adopted` | Absolute difference between `z_ov` and `z`. |
| `review_z` | True if an associated candidate has `dz_adopted > 0.3`. |
| `R_PPM_arcmin` | PPM projected-radius estimate (arcmin). Uses the median PPM radius for Castignani’s candidates. |
| `R_w_arcmin`, `R_w_kpc` | Distance from the projected peak to the nearest map pixel where the density ratio reaches 1% of the peak value or lower (arcmin and proper kpc). |
| `peak_ra`, `peak_dec` | Position of the Gaussian-smoothed projected density peak within the PPM radius (J2000, degrees). |
| `theta_w_arcmin` | Angular separation between the SMG beacon and the projected density peak (arcmin). |
| `peak_ov_density` | Ratio of the projected peak galaxy density to the background galaxy density. |
| `delta_peak` | Peak density contrast, equal to `peak_ov_density - 1`. |
| `in_release_v1` | True if the SMG was included in the original v1.0.0 SMG association table. |
| `z_release` | Beacon redshift stored in the original v1.0.0 association table. |

## SFG-control PPM catalog

| Column | Description |
| --- | --- |
| `id` | SFG beacon identifier in COSMOS2025. |
| `ra`, `dec` | SFG beacon right ascension and declination (J2000, degrees). |
| `z` | SFG beacon redshift. |
| `peak_ra`, `peak_dec` | Projected density-peak position (J2000, degrees). |
| `R_w_arcmin`, `R_w_kpc` | Projected radius at which the density ratio falls to 1% of its peak value (arcmin and proper kpc). |
| `theta_w_arcmin` | Angular separation between the SFG beacon and the projected density peak (arcmin). |
| `R_PPM_arcmin` | PPM projected-radius estimate (arcmin). |
| `peak_ov_density`, `beacon_ov_density` | Ratios of the projected galaxy density at the peak and at the beacon to the background galaxy density, respectively. Subtract 1 to obtain the density contrast. |
| `candidate_z_mean`, `candidate_z_rms` | Candidate overdensity redshift and its redshift uncertainty. |
| `candidate_rmax_median` | Median maximum radius across the candidate peak interval (arcmin). |
| `candidate_richness` | Number of galaxies selected for the PPM candidate, used as a richness estimate. |
| `candidate_significance` | PPM detection significance in units of σ. |
| `delta_z` | Absolute difference between the candidate overdensity redshift and the beacon redshift. |
| `Separation` | Angular separation of the matched catalog objects (arcsec). |

