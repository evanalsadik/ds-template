# Data Science Project Template

This template is designed to help me start machine learning projects with an organized structure following industry standards.

## Template Purpose

1. **Structure Standardization**: Provides consistent folder structure for all data science projects
2. **Reproducibility**: Facilitates replication of results and experiments
3. **Collaboration**: Enables teams to work efficiently using the same structure
4. **Maintainability**: Separates code, data, and models for easier maintenance
5. **Best Practices**: Follows industry standards in data science project organization

## Directory Structure

```
├── data                              # Contains all datasets used in the project
│   ├── result                        # Prediction results/model output
│   ├── processed                     # Data ready for model training
│   └── raw                           # Raw data directly from source, unmodified
├── models                            # Storage for trained model files (.pkl, .joblib, etc.)
├── notebooks                         # Jupyter notebooks for exploration, visualization, and experiments
├── reports                           # Final project reports, evaluation results, graphs
│   └── figures                       # Graphics and visualizations (confusion matrix, model plots, etc.)
└── src                               # Main project source code, organized by function:
    ├── data
    │   └── prepocessing.py           # Script for data cleaning and preparation
    ├── features
    │   └── features_engineering.py   # Script for feature engineering and transformation
    ├── models
    │   ├── predict.py                # Script for predictions
    │   └── train.py                  # Script for model training
    └── visualization
        └── plots.py                  # Script to create visualizations
├── .gitignore                        # File specifying which files/folders Git should not track
├── .python-version                   # Specifies Python version for the project (for pyenv)
├── ds.code-workspace                 # Visual Studio Code workspace configuration
├── LICENSE                           # Project license (MIT, GPL, etc.)
├── main.py                           # Main script to run the entire pipeline
├── pyptoject.toml                    # Python project configuration (for Poetry, Flit, or Hatch)
└── README.md                         # Main project documentation
```

## How to Use

**Just clone or copy this template** and start a new data science project

## Benefits of Using This Template

- ✅ **Consistency** across all data science projects
- ✅ **Clear separation** between raw data, processed data, and models
- ✅ **Easy to maintain** and scale
- ✅ **Version control friendly** with appropriate .gitignore
- ✅ **Structured documentation** for knowledge sharing
- ✅ **Reproducible research** with defined environment

This template follows the structure recommended by Cookiecutter Data Science and data science industry best practices.
