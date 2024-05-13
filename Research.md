## Analysis of Lithium-Ion Battery Models Based on Electrochemical Impedance Spectroscopy.
*Westerhoff, U., Kurbach, K., Lienesch, F. & Kurrat, M. Analysis of Lithium-Ion Battery Models Based on Electrochemical Impedance Spectroscopy. Energy Technol. 4, 1620–1630 (2016).*
###### What does the paper do?
- Presents and evaluates equivalent circuit models based on accuracy (based on difference between simulated and measured impedance spectra) and parameterization time.
- Impedance spectra measured at different states of
	- Charge
	- Health
	- Temperature
- Parameters extracted using least-squares and the [Levenbery-Marquardt](https://en.wikipedia.org/wiki/Levenberg%E2%80%93Marquardt_algorithm) algorithm.
###### Results
- 2 RC + 1 R element sufficient for lower dynamics.
- 5 RC or a constant phase element promising for larger dynamics or diagnostics.
#todo read the rest

## Best practices for incremental capacity analysis.
*Dubarry, M. & Anseán, D. Best practices for incremental capacity analysis. Front. Energy Res. 10, (2022)*
There is a 2023 correction to this article, where they had accidentally placed figure 12 twice.
- Incremental capacity analysis $\frac{dQ}{dV} = f(V)$, first introduced by [[#Bloom-2005]] can identify battery degradation modes.
- Current, voltage (things we already sense) => material chemistry/thermo => state of battery.
- Analysis is chemistry dependent  -> unknown generality -> Literature is a "minefield" according to [[[#Xu-2022]]]
- Article provides synthetic and real training set.
#todo unfinished

# Further Reading
## Xu-2022
*Xu, K. (2022). Navigating the minefield of battery literature. Commun. Mat. 3(1), 31. doi:10.1038/s43246-022-00251-5*

## Incremental capacity analysis / Differential Voltage
### Bloom-2005
Bloom, I., Jansen, A. N., Abraham, D. P., Knuth, J., Jones, S. A., Battaglia, V. S., et al. (2005). Differential voltage analyses of high-power, lithium-ion cells: 1. Technique and application. J. Power Sources 139 (1–2), 295–303. doi:10.1016/j. jpowsour.2004.07.021 