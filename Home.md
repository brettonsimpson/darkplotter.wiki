# Calculating galactic rotation curves from potentials

This package demonstrates the calculation of galactic rotation curves for different gravitational potentials.


## Rotation Curve

The rotation curve (velocity) is computed from the potential using the mathematical formula:

$$
v(r) = \sqrt{r \left| \frac{d\Phi(r)}{dr} \right|}
$$

$v(r)$ is the rotation velocity as a function of the radial distance $r$ and $\Phi(r)$ is the gravitational potential.


## Galactic potentials

We examine four cases of galactic potentials $Φ(r)$, namely Navarro-Frenk-White (NFW), Hernquist, Plummer and Plummer. Their mathematical formulae are given below. In all of them, we make the approximation that the mass of the Milky Way is kept constant as a function of radial distance ($M(r)=M$).


## Navarro-Frenk-White (NFW) Potential

The NFW potential is given by:

$$
\Phi_{\text{NFW}}(r) = -\frac{G M}{r} \ln\left(1 + \frac{r}{a}\right)
$$

where $a$ is the scale radius.


## Hernquist Potential

The Hernquist potential is given by:

$$
\Phi_{\text{Her.}}(r) = -\frac{G M}{r + a} 
$$

where $a$ is the scale radius.


## Plummer Potential

The Plummer potential is given by:

$$
\Phi_{\text{Plum.}}(r) = -\frac{\sqrt{G M}}{r^2 + a^2} 
$$

where $a$ is the scale radius.


## Jaffe Potential

The Plummer potential is given by:

$$
\Phi_{\text{Plum.}}(r) = -\frac{G M}{a} ln\left(1 + \frac{a}{r} \right)
$$

where $a$ is the scale radius.


## Observational data

Observational data of the galactic rotation curve are extracted from Ou et al. 2024.


## Plotting

Below iteractive plots of the galactic rotation curves are plotted.


![plot_10 0_10 0_10 0_10 0](https://github.com/user-attachments/assets/d0f2c194-2dd8-4b6e-bcc1-8ade6bf33c8b)
![plot_20 0_30 0_10 0_5 0](https://github.com/user-attachments/assets/e10b20fb-427d-4580-8bca-d4753fda73f7)

