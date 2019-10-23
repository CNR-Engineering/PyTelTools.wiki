For the Mathematical definitions, see the document: https://github.com/CNR-Engineering/PyTelTools_media/blob/master/latex/mathematical_definitions.pdf.

## Some criteria
- **MSD** = Mean signed deviation (can be negative)
- **MAD** = Mean absolute deviation (≥0)
- **RMSD** = Root mean square deviation (≥0)

## EWSD (Element-Wise signed deviation)
Plot the probability density function of the deviation distribution.

## BSS (Brier Skill Score)
The BSS corresponds to the ratio between modelled evolution and measured evolution.

![BSS](<a href="https://www.codecogs.com/eqnedit.php?latex=BSS&space;=&space;1&space;-&space;\frac{\int_{\omega}^{&space;}&space;(Z_m&space;-&space;Z_t)^{2}&space;ds}{&space;\int_{\omega}^{&space;}&space;(Z_0&space;-&space;Z_t)^{2}&space;ds}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?BSS&space;=&space;1&space;-&space;\frac{\int_{\omega}^{&space;}&space;(Z_m&space;-&space;Z_t)^{2}&space;ds}{&space;\int_{\omega}^{&space;}&space;(Z_0&space;-&space;Z_t)^{2}&space;ds}" title="BSS = 1 - \frac{\int_{\omega}^{ } (Z_m - Z_t)^{2} ds}{ \int_{\omega}^{ } (Z_0 - Z_t)^{2} ds}" /></a>)

* ![Zm](http://mathurl.com/y8jr8vqg.png) : modelled bottom (test file at specified frame)
* ![Zt](http://mathurl.com/yd8f6ky8.png) : target bottom (reference file)
* ![Z0](http://mathurl.com/y9b2tqce.png) : initial bottom (test file at first frame)

| BSS       | Quality     |
| --------- | ----------- |
| 1.0 - 0.5 | Excellent   |
| 0.5 - 0.2 | Good        |
| 0.2 - 0.1 | Reasonable  |
| 0.1 - 0.0 | Mediocre    |
| < 0.0     | Bad         |
