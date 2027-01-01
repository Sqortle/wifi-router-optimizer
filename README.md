# Wi-Fi Router Optimizer

Finds the best position for a Wi-Fi router in a house. Group project for a numerical methods course, written as a Jupyter notebook in Turkish.

> **Note:** This is the early course version, not the code used in our paper. The GPU-based work that came later is described in [Smart Adaptive Zoom Algorithm and GPU Hybrid Optimization of Wi-Fi Signal Propagation in Complex Indoor Environments](https://doi.org/10.54365/adyumbd.1903112) and its code is not included here.

## How it works

The notebook models a house with rooms, walls and furniture, calculates the signal level across the floor plan, and searches for the router position with the best coverage.

Three search strategies are compared:

- Brute-force grid search
- Adaptive zoom search
- Least squares optimization with SciPy

Each strategy runs on a small and a large house, with and without furniture, at 2.4 GHz and 5 GHz. The notebook ends with a comparison table.

## Run

```bash
pip install numpy matplotlib scipy pandas jupyter
jupyter notebook
```

Open the `.ipynb` file and run all cells.

## Team

İsa Mirza Sincap, Selim Genç and Mirza Şakiroğlu
