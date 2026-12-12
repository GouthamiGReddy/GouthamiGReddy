# Hi, I'm Gouthami 👋

- 🎓 **B.Sc. Data Science (Honours)** undergraduate at CHRIST (Deemed to be) University, Pune – Lavasa
- 🔬 Interested in **Biostatistics, R&D Data Analytics, Biomedical Signal/Image Processing, and Geospatial Analytics**
- 💻 Building reproducible ML pipelines, diagnostic signal/image tools, and spatial routing applications

---

### 🛠️ Tech Stack

- **Languages:** Python, R, SQL (MySQL, SQL Server)
- **Data Science & ML:** Pandas, NumPy, SciPy, Scikit-Learn, PyTorch, Keras
- **Computer Vision & Signal Processing:** OpenCV (CIELAB/Otsu Segmentation, PCA, Morphological Filtering), STFT Spectral Subtraction, Wiener Filtering, 1D-DCAE
- **NLP:** FastText, TF-IDF
- **Geospatial Analytics:** QGIS, Google Earth Engine, GeoPandas, NetworkX, Folium
- **BI, Dashboards & Tools:** Streamlit, Tkinter, Matplotlib, Excel, Git, GitHub

---

### 📌 Featured Projects

#### 🫁 Comparative Evaluation of Lung Sound Denoising Methods
- Benchmarked four physiological audio denoising methods (**Butterworth Bandpass, STFT Spectral Subtraction, Wiener Filtering, and a PyTorch 1D-DCAE**) across normal, crackle, and wheezing respiratory recordings.
- Evaluated diagnostic signal quality using **SNR, SNR Gain, MSE, RMSE, LSD, and runtime metrics**.
- **Stack:** `Python` `SciPy` `PyTorch`

#### 🌿 Neem Leaf Disease Classification & Severity Quantification
- Built an automated computer vision pipeline on **885 leaf images** using **CIELAB/Otsu segmentation, PCA alignment, and IoU-matched healthy reference differencing**, achieving **99.44% test accuracy** across 4 classes with a Random Forest classifier.
- Engineered 20 colour, Laplacian texture, and lesion-geometry features to score infection severity (**Stages 0–4**) with an interactive **Tkinter/Matplotlib** diagnostic viewer.
- **Stack:** `Python` `OpenCV` `Scikit-Learn` `Tkinter`

#### 🧬 Clinical & Healthcare Text Classification Modelling
- Built a **Keras Sequential** neural network on the Breast Cancer Wisconsin dataset with `StandardScaler` preprocessing (**95.61% test accuracy**).
- Implemented **FastText** skip-gram embeddings (`vector_size=50`) and cosine similarity for extractive summarisation of AI-healthcare research abstracts.
- **Stack:** `Python` `Keras` `FastText`

#### 🧪 Enzyme Kinetics Analysis – Michaelis-Menten Model
- Modelled enzyme reaction rates using **Michaelis-Menten** equations across varying substrate concentrations to analyse kinetic parameters and rate-limiting behaviours.
- **Stack:** `Python` `NumPy` `Matplotlib`

#### 🗺️ Visakhapatnam Healthcare Accessibility & Evacuation Analysis (`Vizag SafeRoute`)
- Modelled multi-year cyclone flood impacts (2014–2021) across 1,048 km² using **QGIS, Google Earth Engine, and Copernicus DEM**.
- Built an interactive geospatial evacuation routing app using **NetworkX, Folium, and Streamlit** to identify vulnerable healthcare service zones.
- **Stack:** `Python` `QGIS` `Google Earth Engine` `GeoPandas` `NetworkX` `Streamlit`

#### 💳 Multimodal Transaction Auto-Categorizer
- Developed a desktop classification app combining **3-to-5 character n-gram TF-IDF** text features with `log1p`-transformed, `StandardScaler`-normalized transaction amounts across 875 records (**96.57% test accuracy** with a 55% confidence safeguard).
- **Stack:** `Python` `PyTorch` `Scikit-Learn` `Tkinter`
