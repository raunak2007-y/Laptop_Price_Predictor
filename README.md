# Laptop Price Predictor

A Streamlit app that estimates a laptop's price from its specifications, using a scikit-learn regression model.

## How to run (Windows)

You need Git and Python installed. Run these commands one at a time:

```powershell
git clone https://github.com/raunak2007-y/Laptop_Price_Predictor.git
cd Laptop_Price_Predictor
pip install uv
python -m uv venv -p 3.8 .venv
python -m uv pip install -p .venv scikit-learn==0.24.1 numpy==1.23.5 pandas==1.5.3 streamlit==1.40.1
.venv\Scripts\python -m streamlit run app.py
```

The app opens at `http://localhost:8501`. Press `Ctrl + C` to stop it.

# Output
<img width="438" height="622" alt="image" src="https://github.com/user-attachments/assets/716042cb-ebea-4679-a3a0-3352f24664fe" />
