# Progressive modeling of a wind turbine tower

This repository holds a Jupyter notebook that builds five models of the tower of the NREL 5-MW reference wind turbine, from a single-degree-of-freedom oscillator to a finite element model with rigid bodies and blade flap. Each model keeps everything the previous one had and incorporates a single increase in complexity, so the difference between two consecutive results is the effect of that increase.

The notebook is available in two languages, with the same code and the same results.

| File | Language |
|---|---|
| `modelagem_progressiva_torre.ipynb` | Portuguese |
| `tower_progressive_modeling.ipynb` | English |

It accompanies the article "Do oscilador de um grau de liberdade aos elementos finitos: modelagem progressiva da torre de uma turbina eólica" (From the single-degree-of-freedom oscillator to finite elements: progressive modeling of a wind turbine tower), by V. S. Vianna, T. H. Machado, I. C. Rodriguez, A. O. Warol, and G. B. Daniel, written for Revista Brasileira de Ensino de Física, and reproduces its numerical results. The tag `v1.0` marks the version that corresponds to the article.

## Em português

Este repositório contém um notebook em Python que constrói cinco modelos da torre da turbina eólica de referência de 5 MW do NREL, do oscilador de um grau de liberdade aos elementos finitos. A versão em português, `modelagem_progressiva_torre.ipynb`, traz o texto, os comentários do código e os resultados em português. Cada modelo parte de uma previsão que o estudante pode fazer antes do cálculo, e a Seção 2 inclui um exemplo de atividade com os Modelos 1 e 2, pensado para uma aula com planilha. Para usar o notebook em aula, limpe os resultados antes de distribuí-lo (no Jupyter, menu Edit, Clear Outputs of All Cells). As instruções de instalação estão em "How to run", abaixo. A etiqueta (tag) `v1.0` marca a versão que corresponde ao artigo.

## The five models

| Model | Degrees of freedom | Increase in complexity | Effect on the results |
|---|---|---|---|
| 1 | 1 | Bending stiffness and top mass (starting point) | One natural frequency |
| 2 | 1 | Distributed mass of the tower | Natural frequency 7.9% lower |
| 3 | 48 | Discretization by finite elements | First frequency 3.5% lower and higher modes |
| 4 | 144 | Nacelle and rotor as rigid bodies | Distinct bending planes and a torsion mode |
| 5 | 146 | Asymmetric flap of the blades | Flap modes and a higher second fore-aft mode |

An increase in complexity is what is incorporated into the model, and an effect is the change that it causes in the results. The tower is clamped at the base in all models.

## Contents of the notebook

| Section | Content |
|---|---|
| 1 | Data of the tower and of the rotor-nacelle assembly |
| 2 | Models 1 and 2, limits of the frequency, effective mass, and example of activity for the classroom |
| 3 | Model 3, weights of Rayleigh's principle, mesh study with 12 to 96 elements, properties integrated along the element, and tower with the top pinned |
| 4 | Model 4, predicted drop of the frequency, locked rotor, and mass moments about the tower axis |
| 5 | Model 5, apparent inertia of the blades, collective flap, and stiffness of the flap spring |
| 6 | Natural frequencies, comparison with the complete turbine, and mode shapes |
| 7 | Response to turbulent wind, without and with spatial coherence |
| 8 | What the sequence shows, and questions to go further |

## How to run

The notebook needs Python 3.10 or later with NumPy, SciPy, Matplotlib, and Jupyter.

```
pip install -r requirements.txt
jupyter notebook modelagem_progressiva_torre.ipynb
```

The full run takes about five minutes. Most of that time is spent on the wind response, which integrates the five models for 100 realizations of each of the two winds, of 600 s each. To shorten it, reduce the constant `N_REALIZATIONS` in Section 7. The files are stored with their outputs, so the results can also be read on GitHub without running anything.

## Main results

| Model | 1st fore-aft [Hz] | 1st side-to-side [Hz] | 2nd fore-aft [Hz] | 2nd side-to-side [Hz] |
|---|---|---|---|---|
| 1 | 0.3786 | 0.3786 | | |
| 2 | 0.3487 | 0.3487 | | |
| 3 | 0.3363 | 0.3363 | 3.0741 | 3.0741 |
| 4 | 0.3216 | 0.3251 | 2.2129 | 2.8751 |
| 5 | 0.3209 | 0.3251 | 2.7928 | 2.8692 |

The standard deviation of the displacement of the top under turbulent wind changes little among the five models. It goes from 0.52 mm to 0.57 mm when the wind has no spatial coherence and the response is dominated by the resonance in the first mode. With spatial coherence, slow fluctuations prevail, the tower responds to them almost statically, and the standard deviation goes from 0.97 mm to 1.04 mm. The position of the first natural frequency, in contrast, depends on the model.

## Data source

The tower and rotor data come from J. Jonkman, S. Butterfield, W. Musial, and G. Scott, *Definition of a 5-MW reference wind turbine for offshore system development* (National Renewable Energy Laboratory, Golden, 2009), which is in the public domain.

## License

The code is released under the MIT License. See the file `LICENSE`.
