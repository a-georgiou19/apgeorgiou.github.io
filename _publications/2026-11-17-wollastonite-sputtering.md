---
title: "Ion-Induced Atomic and Cluster Sputtering from Amorphous Wollastonite: A Comparison of Empirical and Machine-Learning Interatomic Potentials with BCA Models and Experiments"
collection: publications
category: manuscripts
permalink: /publications/2026-11-17-wollastonite-sputtering
excerpt: 'We used molecular dynamics to simulate 2 keV Ar bombardment of amorphous wollastonite (CaSiO<sub>3</sub>), a common analogue for the surfaces of the Moon and Mercury, and compared an empirical potential (BMP) with a machine-learning potential (NEP) against laboratory experiments and binary collision approximation (BCA) models. Both potentials reproduce the measured total sputtering yield; their differences show up in how individual atoms and clusters are ejected.'
date: 2026-11-17
venue: 'The Journal of Physical Chemistry C'
header:
  teaser: teasers/jpcc2026_sputtering.jpg
paperurl: 'https://doi.org/10.1021/acs.jpcc.6c07249'
bibtexurl: 'https://a-georgiou19.github.io/apgeorgiou.github.io/files/JPCC_Wollastonite_Sputtering_2026.bib'
citation: 'Georgiou, A., Clouter-Gergen, B. A., Jäggi, N., Djurabekova, F., Nordlund, K., Verkercke, S., Dukes, C. A., Huang, Z., &amp; Morrissey, L. S. (2026). &quot;Ion-induced atomic and cluster sputtering from amorphous wollastonite: A comparison of empirical and machine-learning interatomic potentials with BCA models and experiments.&quot; <i>The Journal of Physical Chemistry C, 130(48), 17125–17137</i>. https://doi.org/10.1021/acs.jpcc.6c07249'
---

![Graphical abstract: a 2 keV Ar ion hits an amorphous wollastonite surface and ejects O atoms, SiO2 and CaO clusters]({{ site.url }}{{ site.baseurl }}/images/JPCC_2026/graphical_abstract.jpg){: style="width:100%; display:block; margin:auto; border-radius:8px;" }
*Graphical abstract. A 2 keV Ar ion hits amorphous wollastonite and ejects single O and Ca atoms together with SiO<sub>2</sub> and CaO clusters.*

# Abstract

Sputtering of minerals contributes to exosphere formation on airless planetary bodies, yet experiments provide limited information on the composition of sputtered material, and binary collision approximation (BCA) models depend strongly on accurate surface binding energies (SBEs). Molecular dynamics (MD) simulations include many-body interactions and can resolve ejecta characteristics. Here, we use MD to study the sputtering behavior of wollastonite, a common planetary surface analogue, under 2 keV Ar bombardment, comparing the empirical BMP potential and the machine-learning interatomic potential NEP against experiments and BCA models. Both potentials accurately capture the experimental sputtering yield. BCA calculations using the SDTrimSP input parameters from SpuBase agree closely with both the MD yields and experiment, with a large deviation above 60° from the surface normal, whereas SDTrimSP using MD-derived SBEs underpredicts the yield. The MD sputtered composition shows preferential sputtering of oxygen, corresponding to ∼65–72% of the total yield. Calcium is sputtered more readily as single atoms, with silicon sputtered mainly as part of multi-atomic clusters. While both potentials closely capture the total yield, their main differences occur during atomic and cluster ejection of the individual constituents, up to 20% for atomic oxygen and up to 40% for oxygen sputtered as part of clusters.

This work was carried out together with the Helsinki Accelerator Laboratory at the University of Helsinki.

# Manuscript snippets

## Both potentials reproduce the experiments

![Sputtering yield of wollastonite versus Ar incidence angle from MD, SDTrimSP, SpuBase and experiment]({{ site.url }}{{ site.baseurl }}/images/JPCC_2026/yield_vs_angle.png){: style="width:80%; display:block; margin:auto; border-radius:8px;" }
*Figure 1. Sputtering yield of wollastonite under 2 keV Ar as a function of incidence angle. The MD results with both potentials (BMP and NEP) fall within the experimental uncertainty, while SDTrimSP with MD-derived surface binding energies gives about half the measured yield.*

## Atoms or clusters?

![Fraction of each element sputtered as single atoms and as part of clusters versus incidence angle]({{ site.url }}{{ site.baseurl }}/images/JPCC_2026/atoms_vs_clusters.png){: style="width:80%; display:block; margin:auto; border-radius:8px;" }
*Figure 2. Fraction of the total yield sputtered (a) as single atoms and (b) as part of multi-atom clusters. O and Ca leave mostly as single atoms, while Si leaves mainly inside clusters such as SiO<sub>2</sub> and SiO<sub>3</sub>.*

[Read the paper (J. Phys. Chem. C)](https://doi.org/10.1021/acs.jpcc.6c07249)
