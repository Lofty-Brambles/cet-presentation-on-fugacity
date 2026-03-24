--- -->
theme: shibainu
layout: cover
title: Estimation of fugacity coefficient from Equations of States
info: |
  Jadavpur University | Chemical Engineering Thermodynamics
  UG 2nd Year | 2024-28
transition: slide-left
addons: []
---

# Estimation of fugacity coefficient from Equations of States

Jadavpur University | Chemical Engineering Thermodynamics [ChE/PC/B/T/223]

<style>
  p {
    color: #000;
    font-weight: 600;
  }
</style>

---
layout: default-5
transition: slide-up
---

# Index

- [What is the Fugacity Coefficient?](/3)
- [Fugacity Coefficient under different conditions](/5)
- [Equations of State (EOS)](/6)
- [Deriving Fugacity Coefficient for a Real Gas](/7)
- [Fugacity Coefficient from Van der Waals](/10)
- [For The Other EOS](/12)
- [Visualization of Fugacity Coefficient](/13)
- [Conclusion](/14)
- [References](/15)

---
layout: default-6
transition: slide-right
---

## What is the Fugacity Coefficient? [1]

<br />

Fugacity ($f$) is a property used for representing the "escaping tendency" of a substance, acting as an effective pressure in real gases and liquids where ideal gas laws do not apply.

$$

(g - g^0) = RTln(\frac{f}{P}) = \int_{P=0}^{P_0} (v - \frac{RT}{P}) dP


$$

The ratio of the fugacity to the pressure is called the fugacity coefficient ($\phi$):

$$

\phi = \frac{f}{P}


$$

---
layout: default-3
transition: slide-down
---

## What is the Fugacity Coefficient? [2]

<br />

$$

\frac{(g - g^0)}{RT} = \ln(\phi) = \ln(\frac{f}{P}) = \frac{1}{RT}\int_{P=0}^{P_0} (v - \frac{RT}{P}) dP


$$

$$

\implies \ln(\phi) = \int_{P=0}^{P_0} (\frac{v}{RT} - \frac{1}{P}) dP


$$

$$

\implies \ln(\phi) = \int_{P=0}^{P_0} (Z - 1) \frac{dP}{P} \\


$$

<br />

Thus we can estimate the fugacity coefficient from the compressibility factor ($Z$) obtained from an equation of state (EOS).

---
layout: default-2
transition: slide-left
---

## Fugacity Coefficient under different conditions

<br />

| Condition     | Fugacity Coefficient                                                   |
| ------------- | ---------------------------------------------------------------------- |
| Ideal Gas     | $\phi = 1$ (fugacity equals pressure)                                  |
| Real Gas      | $\phi$ depends on intermolecular forces and conditions                 |
| High Pressure | $\phi$ typically decreases due to increased intermolecular attractions |
| Low Pressure  | $\phi$ approaches 1 as the gas behaves more ideally                    |

---
layout: default
transition: slide-up
---

## Equations of State (EOS)

<br />

An equation of state is a mathematical relationship between thermodynamic properties (pressure, volume, temperature) of a substance. Common EOS models include:

- **Ideal Gas Law**: $PV_m = nRT$

- **Van der Waals**: $\left(P + \frac{a}{V_m^2}\right)(V_m - b) = RT$

- **Peng-Robinson**: $P = \frac{RT}{V_m - b} - \frac{a\alpha}{V_m^2 + 2bV_m - b^2}$

- **Soave-Redlich-Kwong (SRK)**: $P = \frac{RT}{V_m - b} - \frac{a\alpha}{V_m(V_m + b)}$

---
layout: default
transition: slide-right
---

## Deriving Fugacity Coefficient for a Real Gas [1]

<br />

The commonly used Equations of State explicitly state Pressure ($P$) and since the estimation of the fugacity coefficient ($\phi$) requires theknowledge of $\int{vdP}$ we substitute this value using the product rule on $Pv$:

$$

\int{d({Pv})} = \int{vdP} + \int{PdV} \\
\implies \int{vdP} = \int{d({Pv})} - \int{PdV}


$$

Thus we substitute the value of $\int{vdP}$ in the expression for $\ln(\phi)$:

$$
\ln(\phi) = \frac{1}{RT}\int_{P=0}^{P_0} (v - \frac{RT}{P}) dP = \frac{1}{RT}\left[\int{d(Pv)} - \int{Pdv} - RT\int{\frac{dP}{P}}\right]
$$

---
layout: default-2
transition: slide-down
---

## Deriving Fugacity Coefficient for a Real Gas [2]

<br />

$$

\ln(\phi) = \frac{1}{RT}(Pv - RT) - \int_{v=\infty}^{v_0} \frac{Pdv}{RT} - \int_{Pv=RT}^{Pv_0} \frac{d(Pv)}{Pv} + \int_{v=\infty}^{v_0} \frac{dv}{v}


$$

$$

\implies \ln(\phi) = Z - 1 - \int_{v=\infty}^{v_0} \frac{Pdv}{RT} - \int_{Pv=RT}^{Pv_0} d(\ln{Pv}) + \int_{v=\infty}^{v_0} \frac{dv}{v}


$$

$$

\implies \ln(\phi) = Z - 1 - \int_{v=\infty}^{v_0} \frac{Pdv}{RT} - \ln{Z} + \ln(\frac{v_0}{v_\infty})


$$

As $v_\infty$ is the ideal gas volume

$$

\frac{v_0}{v_\infty} = \frac{v_0}{\frac{RT}{P}} = Z


$$

---
layout: default-4
transition: slide-left
---

## Deriving Fugacity Coefficient for a Real Gas [3]

<br />

$$

\implies \ln(\phi) = \ln(\frac{f}{P}) = Z - 1 - \frac{1}{RT}\int_{v=\infty}^{v_0} Pdv


$$

Thus when we have the Equation of State for a real gas, we can estimate the fugacity coefficient by evaluating the integral $\int{Pdv}$ and directly substituting the value of it into the above expression.

We can also express the above expression in terms of Gibbs free energy, enthalpy and entropy departure functions:

$$

\ln{\phi} = \frac{g - g_0}{RT} = \frac{h - h_0}{RT} - \frac{T(s - s_0)}{RT}


$$

---
layout: default-6
transition: slide-up
---

## Fugacity Coefficient from Van der Waals [1]

For a van der Waals gas, we know that:

$$

(P + \frac{a}{v^2})(v - b) = RT
\implies P = \frac{RT}{v - b} - \frac{a}{v^2}

$$

$$

\int_{v=\infty}^{v_0} Pdv = \int_{v=\infty}^{v_0} \left(\frac{RT}{v - b} - \frac{a}{v^2}\right) dv = RT\ln{\left(\frac{v_0 - b}{v_\infty - b}\right)} + \frac{a}{v_0} - \frac{a}{v_\infty}

$$

<br />

Since $v_\infty$ is extremely large, $\frac{a}{v_\infty}$ is negligible and $v_\infty - b \approx v_\infty = \frac{RT}{P}$, we have:

$$

\int_{v=\infty}^{v_0} Pdv = RT\ln{\frac{P(v_0 - b)}{RT}} + \frac{a}{v_0}

$$

---
layout: default-6
transition: slide-right
---

## Fugacity Coefficient from Van der Waals [2]

This leaves us with the expression for the fugacity coefficient of a van der Waals gas:

$$

\ln{\phi} = Z - 1 - \ln{\frac{P(v_0 - b)}{RT}} - \frac{a}{RTv_0}

$$

This can be also be estimated from the enthalpy and entropy departure functions of the van der Waals gas, as we know that, from the Van der Waals EOS:

$$

(h - h_0) = Pv - RT + \frac{2a}{v} \\
(s - s_0) = R\ln{\frac{P(v - b)}{RT}}

$$

$$

\implies \ln{\phi} = \frac{h - h_0}{RT} - \frac{T(s - s_0)}{RT} = Z - 1  - \frac{a}{RTv} - \ln{\frac{P(v - b)}{RT}}

$$

---
layout: default-3
transition: slide-down
---

## For The Other EOS

Redlich-Kwong, Peng-Robinson and Soave-Redlich-Kwong EOS have similar expressions for the fugacity coefficient, which can be derived by evaluating the integral $\int{Pdv}$.

### Redlich-Kwong equation

$$
\ln{\phi} = Z - 1 - \ln{(Z - B)} - \frac{a}{bRT}\ln{(\frac{Z + B}{Z})}
$$

### Peng-Robinson equation

$$
\ln{\phi} = Z - 1 - \ln{(Z - B)} + \frac{a}{2\sqrt{2}bRT}\ln{\left(\frac{Z + (1 + \sqrt{2})B}{Z + (1 - \sqrt{2})B}\right)}
$$

### Soave-Redlich-Kwong equation

$$
\ln{\phi} = Z - 1 - \ln{(Z - B)} - \frac{a}{bRT}\ln{(\frac{Z + B}{Z})}
$$

<style>
  h3 {
    color: #fff;
  }
</style>

---
layout: center
transition: slide-left
---

## Visualization of Fugacity Coefficient

Here in a demonstration in a Wolfram Mathematica notebook, the fugacity coefficient $ϕ$ are calculated for water using the Peng–Robinson equation of state (EOS).

![Mathematica notebook](./fugacity_coefficient_20s.gif)

<style>
  img {
    display: block;
    margin: 0 auto;
    max-width: 100%;
    height: auto;
  }
  
  p {
    color: #111;
  }
</style>


---
layout: center
transition: slide-up
title: Conclusion
---

![fugacity meme](./meme.png)

## So, we end on a note of humor. Thank you for your attention!
### Find the full comic here: [Surviving the World](http://survivingtheworld.net/ScienceComic5.html)

---
layout: default
transition: slide-left
---

## References

<br />

- Chemical Engineering Thermodynamics, Y.V.C. Rao, Universities Press, 2001.
- Introduction to Chemical Engineering Thermodynamics, J.M. Smith, H.C. Van Ness, M.M. Abbott, McGraw-Hill Education, 2005.
- [Demonstration of fugacity coefficient estimation in Wolfram Mathematica](https://youtu.be/TvtE-nJZfj8)

## Acknowledgements

Thanks to our professor, Ranjana Das Ma'am, for all the guidance and support throughout the course and for providing us with the foundations to explain the concepts in this presentation.
