# 🛩️ PranDhara Aero Rakshyak

**Aircraft Engine Intelligence Platform: Safer Skies, Smarter Engines**

PranDhara Aero Rakshyak is an aircraft engine health monitoring and predictive maintenance dashboard built with Python and Streamlit. It reads engine sensor data, uses a trained Gradient Boosting model to predict each engine's **Remaining Useful Life (RUL)**, and presents health status, risk level, sensor trends and maintenance advice in a futuristic cockpit-style interface.

---

## ✨ Features

- **RUL prediction:** estimates how many operating cycles an engine can still run before maintenance is needed.
- **Health classification:** each engine is labelled *Healthy*, *Fair* or *Critical* with a matching risk level.
  - RUL below 30 cycles: Critical (High Risk)
  - RUL below 80 cycles: Fair (Moderate)
  - Otherwise: Healthy (Low Risk)
- **Four pages:**
  - 🏠 **Dashboard:** KPI cards, sensor trends, health gauge, category-wise sensor distribution, radar chart and AI recommendation.
  - 📈 **Engine Monitoring:** inspect a single sensor or compare several sensors together.
  - 🗄️ **Sensor Data:** raw readings, descriptive statistics and CSV download.
  - 🔧 **Maintenance:** RUL trend across cycles, alerts and AI-based recommendations.
- **Dataset and engine selection:** switch between FD001 to FD004 and pick any engine from the sidebar.
- **Aerospace interface:** glassmorphism panels, animated aircraft and clouds, a scrolling credit banner and the project emblem.
- **Dark / Bright mode:** switch the display mode from the sidebar.
- **Contact us:** a corner button where visitors enter their name and what they want to talk about, then open a ready-made email in Gmail or their email app.

---

## 🧰 Tech Stack

| Purpose | Library |
|---|---|
| Web dashboard | Streamlit |
| Data handling | pandas, NumPy |
| Charts | Plotly |
| Model loading | joblib |
| Machine learning model | scikit-learn (Gradient Boosting) |
| Logo image resizing (optional) | Pillow |

---

## 📁 Project Structure

```
your-project/
├── app.py                          # Streamlit dashboard
├── gradient_boosting_model.pkl     # Trained RUL model
├── scaler.pkl                      # Feature scaler
├── requirements.txt
├── data/                           # Optional FD001–FD004 dataset files
└── .streamlit/
    └── config.toml                 # Optional dark theme settings
```

If the `data` folder is missing, the app generates built-in demo data so it still runs. If the model files are missing, it shows a simple estimated RUL instead and says so on screen.

---

## 🚀 Getting Started

**1. Install the requirements**

```bash
pip install -r requirements.txt
```

`requirements.txt`:

```
streamlit
pandas
numpy
plotly
joblib
scikit-learn
Pillow
```

> Use the same scikit-learn version that was used to train the model. A different version can cause a warning or an error when loading it.

**2. Run the app**

```bash
streamlit run app.py
```

Then open the local address shown in the terminal (usually `http://localhost:8501`).

---

## ⚙️ How It Works

1. The selected dataset and engine are loaded from the `data` folder (or demo data if none is found).
2. The latest sensor readings of the engine are scaled with the saved scaler and passed to the Gradient Boosting model.
3. The predicted RUL decides the health level, risk status, alerts and recommendations shown on every page.
4. All charts are drawn with Plotly and update whenever a different engine or dataset is selected.

---

## 📬 Contact

For more details or inquiries, use the **💬 Contact us** button in the bottom-right corner of the dashboard, or write to **samersahoo269@gmail.com**.

The contact form prepares an email with the visitor's name and message. The visitor then presses *Send* in Gmail or their email app.

---

## 👨‍💻 Developed By

**Developed with ❤️ by Sameer Kumar Sahoo**
Sameer Experiment
