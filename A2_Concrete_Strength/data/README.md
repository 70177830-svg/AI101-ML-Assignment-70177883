# A2: Concrete Compressive Strength — Dataset

- **Dataset:** Concrete Compressive Strength (UCI Machine Learning Repository, ID 165)
- **Source URL:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **Download / Load in Python:**
  ```python
  from ucimlrepo import fetch_ucirepo
  concrete = fetch_ucirepo(id=165)
  X = concrete.data.features
  y = concrete.data.targets
