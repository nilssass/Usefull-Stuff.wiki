# Polarization
### 1. Setup
An instruction to install the complete setup for polarization calculations can be found in this [README](https://github.com/yukarpenko/particlizationCalc/tree/polar_xi). In the following I quickly summarize the necessary steps.

To calculate polarizations from the hyper surface, two stages are needed: 
1) An updated version of vHLLE which extends the output to include all components of the thermal vorticity tensor _(called `dbeta` in the code)_
$$\varpi_{\mu\nu}=-\frac{1}{2} (\partial_\mu \beta_\nu - \partial_\nu \beta_\mu)$$
This extension of vHLLE can be found on the vHLLE branch `polarization_dbeta_dec2021` ([vHLLE_polarization](https://github.com/yukarpenko/vhlle/tree/polarization_dbeta_dec2021))
The most important output of this hydro version is the file `beta.dat`. It's output columns are
```
τ x y η dΣ[4] u[4] T μB μQ μS ϖ[16]
```

2) A sampling method that calculates the $\Lambda$ polarization from the previous outputs. This updated sampler can be found on the `polar_xi` branch in Iurii's `particlizationCalc` repository ([particlizationCalc](https://github.com/yukarpenko/particlizationCalc/tree/polar_xi)).

### 2. Code & Calculations

The actual calculation of the polarization is done in `particlizationCalc/src/gen.cpp` lines 219-226. The formula that is currently implemented has two contributions:
#### 2.1. Standard Polarization Term 
The first contribution (`Pi_num[ipt][iphi][mu]` in line 220) is the numerator of the standard polarization expression known from [arXiv:1610.04717](https://arxiv.org/pdf/1610.04717.pdf). It can easily be obtained by inserting Eq.(9) into Eq.(10). The code uses the following nomenclature:

```
Pi_num[ipt][iphi][mu] += pds * nf * (1. - nf) * levi(mu, nu, rh, sg) 
                       * p_[sg] * surf[iel].dbeta[nu][rh];
```
where
> `pds` $=d\Sigma_\lambda p^\lambda$ \
> `nf` - Fermi-Dirac distribution \
> `levi(mu, nu, rh, sg)` $=\epsilon^{\mu\nu\rho\sigma}$ \
> `p_` $=p_\mu=g_{\mu\nu}p^\nu$ \
> `dbeta` $=\varpi_{\nu\rho}$ \

The denominator of Eq.(10) is calculated in line 214 and reads:
```
Pi_den[ipt][iphi] += pds * nf ;
```
#### 2.2. Polarization from Thermal Shear

The second contribution which is also implemented in the code originates from thermal shear contributions. In lines 224-226 the numerator of the shear contributions is implemented and reads (see [arXiv:2103.14621](https://arxiv.org/pdf/2103.14621.pdf) Eq.(3))
```
Pi_num_xi[ipt][iphi][mu] += pds * nf * (1. - nf) * levi(mu, nu, rh, sg)
                     * p_[sg] * p[ta] / p[0] * tvect[nu]
                     * ( surf[iel].dbeta[rh][ta] + surf[iel].dbeta[ta][rh]);
```

### 3. Adding New Polarization Contribution

The new expression to be added is presented in Eq.(26) of [arXiv:2208.01955](https://arxiv.org/pdf/2208.01955.pdf) (see [arXiv:2203.04766](https://arxiv.org/pdf/2203.04766.pdf) for the more detailed paper).

#### 3.1. First approach
As a first approach, we want to set 
$$\tilde{\Omega}^{\mu\nu}=\tilde{\varpi}^{\mu\nu}$$
in Eq.(26) (and neglect the $\chi$ part) which should then coincide with the standard polarization expression from Becattini. We want to check that the results from this part reproduce the results by Becattini ([PhysRevLett:127.272302](https://journals.aps.org/prl/pdf/10.1103/PhysRevLett.127.272302) Fig.2 upper right P_varpi)

# Isobar