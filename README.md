# ML Fairness Analyzer

An interactive Jupyter-based tool for **evaluating and visualizing fairness in classification models**.

This notebook trains a Random Forest classifier and provides a rich, interactive interface to:
- Inspect **overall model performance**
- Analyze **group-wise fairness metrics**
- **Interactively adjust decision thresholds per sensitive group**
- Explore trade-offs between **accuracy and fairness**

- Fairness metrics:
  - **Demographic Parity**
  - **Equal Opportunity**
  - **Predictive Parity**

Built with **scikit-learn**, **Fairlearn**, **ipywidgets**, and **Matplotlib**.

## 🚀 Usage

### Interactive (CSV Upload)

```python
viz = FairnessVisualizer()
viz.display()
```

### Programmatic Dataset Loading

```python
visualizer = FairnessVisualizer()
# Load the dataset programmatically
visualizer.load_data(df)
visualizer.display()
```