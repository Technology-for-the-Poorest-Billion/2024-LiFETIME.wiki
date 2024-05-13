# Project Brief
 Wide range of degradation modes -> limits ability to make use of capacity.
- Reuse or recycle??? See the stuff I saw on LinkedIn
- Possible approaches:
	- Intrusive techniques - More and better data, but typically destroys battery.
		- Reconstruction with new electrodes. -> See (2)
		- Analysis of gas generation -> See (3)
		- Calorimetry -> See (4)
	- Non-Intrusive - Allows continued operation and in-situ monitoring but costly (in time and/or money)
		- Cell Cycling
			- Single 2.5Ah cell takes 2.5hrs to charge @1A. Slow charging provides better insight and is less harsh -> see (7). Results in tradeoff. -> unsuitable for rapid or in-situ testing.
		- Electrochemical Impedance Spectroscopy (EIS) -> See (5)
		- Incremental Capacity Analysis -> See (6)
	- "Middle Ground" -> Physically informed modelling
		- "Digital twin" of the cell -> can predict key factors (capacity, likely failure modes).
		- Equivalent Circuit Modelling. -> See (1)
			- eg. represent dielectric as a capacitor with leakage resistance.
			- Can use varying degrees of complexity in the model.

**The goal is to develop a method of NDT that can be used to obtain model parameters.**
## References
1. Westerhoff, U., Kurbach, K., Lienesch, F. & Kurrat, M. Analysis of Lithium-Ion Battery Models Based on 
Electrochemical Impedance Spectroscopy. Energy Technol. 4, 1620–1630 (2016). 
2. Itou, Y. & Ukyo, Y. Performance of LiNiCoO2 materials for advanced lithium-ion batteries. J. Power 
Sources 146, 39–44 (2005). 
3. Kong, W., Li, H., Huang, X. & Chen, L. Gas evolution behaviors for several cathode materials in lithium-ion 
batteries. J. Power Sources 142, 285–291 (2005). 
4. Wang, Q., Sun, J., Yao, X. & Chen, C. Thermal stability of LiPF6/EC  +  DEC electrolyte with charged 
electrodes for lithium ion batteries. Thermochim. Acta 437, 12–16 (2005). 
5. Lohmann, N., Weßkamp, P., Haußmann, P., Melbert, J. & Musch, T. Electrochemical impedance 
spectroscopy for lithium-ion cells: Test equipment and procedures for aging and fast characterization in 
time and frequency domain. J. Power Sources 273, 613–623 (2015). 
6. Dubarry, M. & Anseán, D. Best practices for incremental capacity analysis. Front. Energy Res. 10, (2022). 
7. Fly, A. & Chen, R. Rate dependency of incremental capacity analysis (dQ/dV) as a diagnostic tool for 
lithium-ion batteries. J. Energy Storage 29, 101329 (2020).