# Progressive modeling of a wind turbine tower

This repository holds a single Jupyter notebook that builds five models of the tower of the NREL 5-MW reference wind turbine, from a single-degree-of-freedom oscillator to a finite element model with rigid bodies and blade flap. Each model keeps everything the previous one had and incorporates a single increase in complexity, so the difference between two consecutive results is the effect of that increase.

The notebook accompanies the article "Do oscilador de um grau de liberdade aos elementos finitos: modelagem progressiva da torre de uma turbina eólica" (From the single-degree-of-freedom oscillator to finite elements: progressive modeling of a wind turbine tower), by V. S. Vianna, T. H. Machado, I. C. Rodriguez, A. O. Warol, and G. B. Daniel, written for Revista Brasileira de Ensino de Física. It reproduces the numerical results of the article: the natural frequencies, the mode shapes, and the statistics of the response to turbulent wind.

## The five models

| Model | Degrees of freedom | Increase in complexity | Effect on the results |
|---|---|---|---|
| 1 | 1 | Bending stiffness and top mass (starting point) | One natural frequency |
| 2 | 1 | Distributed mass of the tower | Natural frequency 7.9% lower |
| 3 | 48 | Deflected shape computed by beam finite elements | Frequency 3.5% lower and higher modes |
| 4 | 144 | Nacelle and rotor as rigid bodies | Distinct bending planes and a torsion mode |
| 5 | 146 | Asymmetric flap of the blades | Flap modes and a higher second fore-aft mode |

An increase in complexity is what is incorporated into the model, and an effect is the change that it causes in the results. The tower is clamped at the base in all models. Model 5 includes only the two asymmetric flap coordinates of the blades. The collective flap, the higher flap modes, and the bending in the rotor plane are left out, and the notebook measures the effect of the collective flap in a separate check.

## How to run

The notebook needs Python 3.10 or later with NumPy, SciPy, Matplotlib, and Jupyter.

```
pip install -r requirements.txt
jupyter notebook tower_progressive_modeling.ipynb
```

The full run takes about three minutes. Most of that time is spent on the wind response, which integrates the five models for 100 wind realizations of 600 s each. The file is stored with its outputs, so the results can also be read on GitHub without running anything.

## Main results

| Model | 1st fore-aft [Hz] | 1st side-to-side [Hz] | 2nd fore-aft [Hz] | 2nd side-to-side [Hz] |
|---|---|---|---|---|
| 1 | 0.3786 | 0.3786 | | |
| 2 | 0.3487 | 0.3487 | | |
| 3 | 0.3363 | 0.3363 | 3.0741 | 3.0741 |
| 4 | 0.3216 | 0.3251 | 2.2125 | 2.8751 |
| 5 | 0.3209 | 0.3251 | 2.7922 | 2.8690 |

The standard deviation of the top displacement under turbulent wind stays between 0.52 mm and 0.57 mm in the five models, because the response is dominated by resonance in the first mode. The position of the first natural frequency, in contrast, depends on the model.

## Data source

The tower and rotor data come from J. Jonkman, S. Butterfield, W. Musial, and G. Scott, *Definition of a 5-MW reference wind turbine for offshore system development* (National Renewable Energy Laboratory, Golden, 2009), which is in the public domain.

## License

The code is released under the MIT License. See the file `LICENSE`.
