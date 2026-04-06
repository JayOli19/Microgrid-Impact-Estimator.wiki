# Model Architecture

The overall system structure is represented using a **Causal Loop Diagram (CLD)** and a **hybrid SD–ABM architecture**.

The CLD builds on prior work assessing the sustainability of rural mini-grids and captures reinforcing and balancing feedback loops linking:
- Adoption
- Energy use
- Reliability
- Income
- Health
- Education
- Emissions

The model architecture was implemented using the **BPTK-Py** Python library, which supports SD, ABM, and hybrid modeling.

## Hybrid Execution Logic
1. The SD sub-model computes system-level states such as reliability, net income, and available jobs.
2. The ABM instantiates household agents and member agents.
3. Households decide whether to connect to the microgrid and adopt appliances.
4. Social, economic, and environmental indicators are computed at the agent level.
5. Aggregated indicators are passed back to the SD model.
6. The process repeats at each time step.

Below is a UML diagram of the hybrid model
![alt](https://github.com/JayOli19/Microgrid-Impact-Estimator/blob/main/wiki_images/UML%20SD_ABM.png)