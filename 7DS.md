# List
- [Scientific Cases](#scientific-cases)
    - [Multimessenger Astronomy](#multimessengaer-astronomy)
    - [Supermassive Black Holes and AGN](#supermassive-black-holes-and-agn)
    - [Galaxy Evolution](#galaxy-evolution)
    - [Cosmology](#cosmology)
    - [Stellar Population](#stellar-population)
    - [Transients](#transients)
    - [Solar System](#solar-system)
    - [Exoplanet](#exoplanet)
- [7DS Forecast](#7ds-forecast)
    - [Photometric Redshifts](#photometric-redshift)
    - [Physical Parameters](#physical-parameters-from-sed-fitting)
- [Synergy with Other Surveys](#synergy-with-other-surveys)
    - [LSST](#lsst)
    - [Euclid](#euclid)
    - [SPHEREx](#spherex)
    - [VIKING](#viking)
- [Previous Surveys](#previous-surveys)
- [Miscellaneous](#miscellaneous)

---

# Scientific Cases
## Multimessengaer Astronomy
Transient Search & Follow-up
- Prediction study for identification and classification of KN
    - [Gregory S.H Paek](https://github.com/SilverRon/7DT-SED-Classifier), under construction

## Supermassive Black Holes and AGN
- [Kim et al. 2021](https://ui.adsabs.harvard.edu/abs/2021JKAS...54...37K/abstract): SPHEREx + Optical observation strategy for AGN research

## Galaxy Evolution

- Prediction study is under way in this repo.

### Galaxy Cluster Catalogs
#### All-sky galaxy cluster catalogs
- [Galaxy clusters from KiDS DR2](https://ui.adsabs.harvard.edu/abs/2017A%26A...598A.107R/abstract)
    - 1,858 candidates cluster at $0 < z < 0.7$ over an area of $114 deg^{2}$ from KiDS ESO-DR2
    - based on galaxy overdensities using Optimal Filtering technique
- [Galxy clusters from KiDS DR3, Maturi et al. 2018](https://ui.adsabs.harvard.edu/abs/2019MNRAS.485..498M/abstract)
    - 7,988 candidates cluster at $0.1 < z < 0.8$, S/N > 3.5, purity ~ 95% over an area of $440 deg^{2}$
    - 24.3, 25.1, 24.9, 23.8 for u, g, r, i
    - 
- [Wen et al. 2018](https://ui.adsabs.harvard.edu/abs/2018MNRAS.475..343W/abstract)
    - all sky galaxy cluster catalogs of 2MASS, WISE and SuperCOSMOS
    - 47,600 cluster from photometric data at $0.025 < z < 0.3$


## Cosmology
- To be updated

## Stellar Population
- To be updated

## Transients
- To be updated

## Solar System
- To be updated

## Exoplanet
- To be updated

---

# 7DS Forecast
Details will be updated soon.
- photo-z estimates that will be observed in 7DS and synergy with other upcoming surveys
- large-sky galaxy survey metrics

## Photometric Redshift
**7DS Simulator repository will be updated soon.**
- [X] Filter Transmission Curve Generation
- [X] Mock data generation
    - [X] 7DS
    - [X] SPHEREx
    - [X] LSST
    - [X] Euclid
    - [ ] VIKING
- [ ] Metrics of photometric redshifts
- [ ] SED Analysis
    - [ ] photo-z indicators and power of 7DS medium band filter systems
- [ ] Astrophysical and Cosmological constraints by 7DS
    - [ ] # of sources
    - [ ] Fisher Matrix

### Brief history on photometric redshift
- Original idea from [Baum 1962](https://adsabs.harvard.edu/full/1962IAUS...15..390B) was to the measure of redshifts for elliptical galaxies in distant clusters
- [Bolzonella et al. 2000](https://adsabs.harvard.edu/full/2000A%26A...363..476B)
    - Review for SED fitting methods / `hyper-z`
    - Section 4: Influence of the different parameters on zphot accuracy - `Templates`, `Age of stellar population`, `Cosmology`, `Reddening`, `Metalicity`, `IMF`, `Emission lines`
    - Section 5: Deep pencil beam surveys vs. Shallow wide-field survey
    - See Figure 1 for schematic view
- [Photo-z as a special case of SED fitting, Walter et al. 2010](https://ui.adsabs.harvard.edu/abs/2011Ap%26SS.331....1W/abstract)
    - SED fitting overview
    - an unified framework for photo-z and physical parameters from SED fitting

### Model SEDs
- [Saito et al. 2020](https://ui.adsabs.harvard.edu/abs/2020MNRAS.494..199S/abstract)

## Physical Parameters from SED fitting
- Prdiction study by S.K. Lee, to be updated


# Synergy with Other Surveys
## LSST
- photometric redshift prediction
    - [Graham et al. 2018](https://ui.adsabs.harvard.edu/abs/2018AJ....155....1G/abstract)
    - [Graham et al. 2020](https://ui.adsabs.harvard.edu/abs/2021AAS...23751006G/abstract)

- observing strategy on cosmological constraints
    - [Michelle et al. 2022](https://ui.adsabs.harvard.edu/abs/2022ApJS..259...58L/abstract)
- survey website
    - [Survey strategy](https://www.lsst.org/scientists/survey-design)
    - [Science book(intro)](https://www.lsst.org/sites/default/files/docs/sciencebook/SB_1.pdf)
    - [Key numbers](https://www.lsst.org/scientists/keynumbers)
        - Sky coverage 2,000 squared degrees
        - 20B galaxies

## Euclid
- [Euclid Definition Study Report](https://ui.adsabs.harvard.edu/abs/2011arXiv1110.3193L/abstract)

- Euclid Collaboration
    - [**Euclid preparation. I. The Euclid Wide Survey**](https://ui.adsabs.harvard.edu/abs/2022A%26A...662A.112E/abstract)
    - [**Euclid preparation: II. The EUCLIDEMULATOR - a tool to compute the cosmology dependence of the nonlinear matter power spectrum**](https://ui.adsabs.harvard.edu/abs/2019MNRAS.484.5509E/abstract)
    - [**Euclid preparation. III. Galaxy cluster detection in the wide photometric survey, performance and algorithm selection**](https://ui.adsabs.harvard.edu/abs/2019A%26A...627A..23E/abstract)
    - [Euclid preparation. IV. Impact of undetected galaxies on weak-lensing shear measurements](https://ui.adsabs.harvard.edu/abs/2019A%26A...627A..59E/abstract)
    - [Euclid preparation. V. Predicted yield of redshift 7 < z < 9 quasars from the wide survey](https://ui.adsabs.harvard.edu/abs/2019A%26A...631A..85E/abstract)
    - [**Euclid preparation. VI. Verifying the performance of cosmic shear experiments**](https://ui.adsabs.harvard.edu/abs/2020A%26A...635A.139E/abstract)
    - [**Euclid preparation. VII. Forecast validation for Euclid cosmological probes**](https://ui.adsabs.harvard.edu/abs/2020A%26A...642A.191E/abstract)
    - [**Euclid preparation. VIII. The Complete Calibration of the Colour-Redshift Relation survey: VLT/KMOS observations and data release**](https://ui.adsabs.harvard.edu/abs/2020A%26A...642A.192E/abstract)
    - [Euclid preparation: IX. EuclidEmulator2 - power spectrum emulation with massive neutrinos and self-consistent dark energy perturbations](https://ui.adsabs.harvard.edu/abs/2021MNRAS.505.2840E/abstract)
    - [**Euclid preparation. X. The Euclid photometric-redshift challenge**](https://ui.adsabs.harvard.edu/abs/2020A%26A...644A..31E/abstract)
    - [**Euclid preparation. XI. Mean redshift determination from galaxy redshift probabilities for cosmic shear tomography**](https://ui.adsabs.harvard.edu/abs/2021A%26A...647A.117E/abstract)
    - [**Euclid preparation. XII. Optimizing the photometric sample of the Euclid survey for galaxy clustering and galaxy-galaxy lensing analyses**](https://ui.adsabs.harvard.edu/abs/2021A%26A...655A..44E/abstract)
    - [Euclid preparation. XIII. Forecasts for galaxy morphology with the Euclid Survey using deep generative models](https://ui.adsabs.harvard.edu/abs/2022A%26A...657A..90E/abstract)
    - [**Euclid Preparation. XIV. The Complete Calibration of the Color-Redshift Relation (C3R2) Survey: Data Release 3**](https://ui.adsabs.harvard.edu/abs/2021ApJS..256....9S/abstract)
    - [Euclid preparation. XV. Forecasting cosmological constraints for the Euclid and CMB joint analysis](https://ui.adsabs.harvard.edu/abs/2022A%26A...657A..91E/abstract)
    - [Euclid preparation. XVI. Exploring the ultra-low surface brightness Universe with Euclid/VIS](https://ui.adsabs.harvard.edu/abs/2022A%26A...657A..92E/abstract)
    - [**Euclid preparation. XVIII. The NISP photometric system**](https://ui.adsabs.harvard.edu/abs/2022A%26A...662A..92E/abstract)
    - [**Euclid preparation. XIX. Impact of magnification on photometric galaxy clustering**](https://ui.adsabs.harvard.edu/abs/2022A%26A...662A..93E/abstract)
- Survey Prediction
    - [Sartoris et al. 2015](https://ui.adsabs.harvard.edu/abs/2016MNRAS.459.1764S/abstract) (galaxy cluster)



## SPHEREx
- [white paper](https://arxiv.org/pdf/1412.4872.pdf)
    - 1.4 billion galaxies will be detected (from Table IV).
    - 25,000 clusters
- [overview1](https://arxiv.org/abs/1606.07039)
- [overview2 - science & synergy](https://arxiv.org/pdf/1805.05489.pdf)
    - deep field: 2 pole regions ~ 100 $deg^{2}$
    - all-sky: 30940 $deg^{2}$
- [Zemcov et al. 22](https://ui.adsabs.harvard.edu/abs/2018AAS...23135424Z/abstract)
    - EBL(extragalactic background light) prediction
    - See Figure 1 & Table 1
    - ***SPHEREx recently modified its design to have 102 frequency channels covering the same wavelength range. As this has a negligible impact on our results, we use their 96 channel configuration with published sensitivity forecasts for this work.***

## VIKING
- [DR4 Release paper](https://www.eso.org/rm/api/v1/public/releaseDescriptions/135)
    - Covering a final area of 1350 squared degrees
    - a total of 94,819,861 sources (including low-reliability single-band detections)
    - 5-sigma detection limit: Z(21.4), Y(20.6), J(20.1), H(19.0), Ks(18.6)
- [Wright et al. 2019](https://ui.adsabs.harvard.edu/abs/2019A%26A...632A..34W/abstract)
    - ugri-band imaging from KiDS and ZYJHK-band imagings from VIKING over 458$deg^{2}$ with $r < 25$
    - BPZ code for photo-z calculation, 49275030 sources with $\sigma < 0.05$
    - Section 3.2: Implication of adding VKING data
    > The statistics as a function of zspec demonstrate that it is the combination of all 9-bands which performs the best across both the full gambit of statistics and the redshift baseline. 
        - Addition of Z-band: at $z = 0.9$, 4000 $\AA$ break enters the i band
        - Y-band: at $z > 1$, large reduction of scatters 
        - J, H, K-band: a reduction of outliers at $0.2 < z < 0.4$ where a color degeneracy populates a cloud.


---

# Previous Surveys
Previous sky surveys with medium/narrow bandwidth systems

## COMBO-17
- [Wolf et al. 2003](https://ui.adsabs.harvard.edu/abs/2003A%26A...401...73W/abstract)
    - First 12 medium-band (+ 5 broad bands) surveys over $\sim 1 deg^{2}$
    - $\sigma_{NMAD} \sim 0.03$ at $0.2 < z < 1.2$
    - evolution of luminosity function and SED in different spectral types

## MUSYC
- [Cardamone et al. 2010](https://ui.adsabs.harvard.edu/abs/2010ApJS..189..270C/abstract)
    - Improved photo-z metrics when compared to COMBO-17

## NEWFIRM
- [Whitaker et al. 2011](https://ui.adsabs.harvard.edu/abs/2011ApJ...735...86W/abstract)
    - NIR medium band survey, [Van Dokkum et al. 2009](https://ui.adsabs.harvard.edu/abs/2009PASP..121....2V/abstract)


## SHARDS
- [SHARDS paper](https://www.google.com/search?client=safari&rls=en&q=SHARDS%3A+AN+OPTICAL+SPECTRO-PHOTOMETRIC+SURVEY+OF+DISTANT+GALAXIES&ie=UTF-8&oe=UTF-8)
- Survey for High-z Absorption Red and Dead Sources (SHARDS), an ultra-deep optical spectro-photometric survey of the GOODS-N field covering 130 $arcmin^{2}$ at wavelengths between 500 and 950 nm with 24 contiguous medium-band filters (providing a spectral resolution R∼50)
- 10.4m Gran Telescopio Canarias (GTC), AB magnitude of 26.5 (at least at a 3σ level) with sub-arcsec seeing in all bands

## miniJPAS
- [JPAS overview](https://ui.adsabs.harvard.edu/abs/2014arXiv1403.5237B/abstract)
    - [Bonoli et al. 2021](https://ui.adsabs.harvard.edu/abs/2021A%26A...653A..31B/abstract)
        - miniJPAS Overview
    - [Hernán-Caballero et al. 2021](https://ui.adsabs.harvard.edu/abs/2021A%26A...654A.101H/abstract)
        - Photometric redshift catalog from miniJPAS

## COSMOS-30
- [Photo-z, Ilbert et al. 2009](https://ui.adsabs.harvard.edu/abs/2009ApJ...690.1236I/abstract)


---

# Miscellaneous
## Archive
- [LSST github](https://github.com/lsst)
- [LSST Data Management github](https://github.com/lsst-dm)
- [LSST + DES Collaboration github](https://github.com/LSSTDESC)
- [LSST self contribution github](https://github.com/LSST-nonproject/sims_maf_contrib/tree/f311e149c5a2802fc29388f8ac1ce1e7e468b6da)
- [SPHEREx github](https://github.com/SPHEREx)
