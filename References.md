# References

If you use FLIMKit in published work, please also cite the relevant dependencies where appropriate:

**Lifetime distribution fitting** - theoretical basis for Gaussian and Lorentzian α(τ) models:
> Lakowicz, J.R. (2006). *Principles of Fluorescence Spectroscopy* (3rd ed.). Springer. §4.11.2 (Lifetime Distributions), pp. 141-144.

**PhasorPy** - phasor computation, calibration, and cursor analysis:
> Gohlke, C. et al. PhasorPy. Zenodo. https://doi.org/10.5281/zenodo.13862586

**ptufile / sdtfile / lfdfiles / tifffile** - instrument file decoding for PicoQuant `.ptu`, Becker & Hickl `.sdt`, the SimFCS and ISS formats, and TIFF:
> Gohlke, C. https://github.com/cgohlke/ptufile, https://github.com/cgohlke/sdtfile, https://github.com/cgohlke/lfdfiles, https://github.com/cgohlke/tifffile

**photonsfile** - Photonscore LINCam `.photons` (D7) decoding:
> Hunt, A. and A. Akram. photonsfile. Zenodo. https://doi.org/10.5281/zenodo.21360199

**Poisson maximum-likelihood amplitudes** - the default estimator for fixed-lifetime per-pixel fits, which finds the amplitudes and a constant offset that maximise the Poisson likelihood by the multiplicative expectation-maximisation update. Why a Poisson likelihood for decay counts:
> Maus, M. et al. (2001). An experimental comparison of the maximum likelihood estimation and nonlinear least-squares fluorescence lifetime analysis of single molecules. *Analytical Chemistry* 73(9), 2078-2086.
> Kim, J. and Seok, J. (2013). Statistical properties of amplitude and decay parameter estimators for fluorescence lifetime imaging. *Optics Express* 21(5), 6061-6075. https://doi.org/10.1364/OE.21.006061
> Laurence, T.A. and Chromy, B.A. (2010). Efficient maximum likelihood estimator fitting of histograms. *Nature Methods* 7(5), 338-339.

The update itself:
> Shepp, L.A. and Vardi, Y. (1982). Maximum likelihood reconstruction for emission tomography. *IEEE Transactions on Medical Imaging* 1(2), 113-122.
> Lee, D.D. and Seung, H.S. (2000). Algorithms for non-negative matrix factorization. *Advances in Neural Information Processing Systems* 13. With the basis held fixed, their update for the generalised Kullback-Leibler divergence is the one FLIMKit runs.

**Tile stitching** - phase-correlation registration algorithm:
> Preibisch, S., Saalfeld, S. and Tomancak, P. (2009). Globally optimal stitching of tiled 3D microscopic image acquisitions. *Bioinformatics* 25(11), 1463-1465. https://doi.org/10.1093/bioinformatics/btp184

**Cellpose-SAM** - cell segmentation model used for masking and Segment Cells:
> Pachitariu, M. and Stringer, C. (2025). Cellpose-SAM: segment anything in microscopy images. *bioRxiv*. https://doi.org/10.1101/2025.04.28.651001
