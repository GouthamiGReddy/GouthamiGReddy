# Hi, I'm Gouthami

- B.Sc. Data Science (Honours) undergraduate at **CHRIST (Deemed to be) University, Pune – Lavasa**
- Interested in **Biostatistics, R&D Data Analytics, Biomedical Signal/Image Processing, and Geospatial Analytics**
- Building reproducible ML pipelines, diagnostic signal/image tools, and spatial routing applications

---

## Tech Stack

- **Languages:** Python, R, Java, C++, SQL (MySQL, SQL Server)
- **Data Science & ML:** Pandas, NumPy, SciPy, Scikit-Learn, PyTorch, Keras
- **Computer Vision & Signal Processing:** OpenCV (CIELAB/Otsu Segmentation, PCA, Morphological Filtering), STFT Spectral Subtraction, Wiener Filtering, 1D-DCAE
- **NLP:** FastText, TF-IDF
- **Geospatial Analytics:** QGIS, Google Earth Engine, GeoPandas, NetworkX, Folium
- **BI, Dashboards & Tools:** Streamlit, Tkinter, Matplotlib, Seaborn, Excel, Git, GitHub

---

## Featured Projects

### [Comparative Evaluation of Lung Sound Denoising Methods](https://github.com/GouthamiGReddy/lung-sound-denoising-benchmark)
- Benchmarked four physiological audio denoising methods (**Butterworth Bandpass, STFT Spectral Subtraction, Wiener Filtering, and a PyTorch 1D-DCAE**) across normal, crackle, and wheezing respiratory recordings under 5 dB SNR noise.
- Evaluated diagnostic signal quality using **SNR, SNR Gain, MSE, RMSE, LSD, and inference runtime** metrics.
- **Stack:** Python, PyTorch, SciPy, Librosa, Matplotlib

### [Neem Leaf Disease Classification & Severity Quantification](https://github.com/GouthamiGReddy/neem-leaf-disease-cv-classifier)
- Built an automated computer vision pipeline on **885 leaf images** using **CIELAB/Otsu segmentation, PCA alignment, and IoU-matched healthy reference differencing**, achieving **99.44% test accuracy** across 4 classes with a Random Forest classifier.
- Engineered 29 colour, Laplacian texture, and lesion-geometry features to score infection severity (**Stages 0–4**) with an interactive **Tkinter/Matplotlib** diagnostic viewer.
- **Stack:** Python, OpenCV, Scikit-Learn, NumPy, Tkinter

### [Visakhapatnam Healthcare Accessibility & Evacuation Analysis (Vizag SafeRoute)](https://github.com/GouthamiGReddy/vizag-cyclone-healthcare-accessibility)
- Modeled multi-year cyclone flood impacts (**2014–2021**) across **1,048 km²** using **QGIS, Google Earth Engine, and Copernicus DEM**.
- Built an interactive geospatial evacuation routing app using **NetworkX, Folium, and Streamlit** to identify flood-free emergency hospital corridors.
- **Stack:** Python, QGIS, Google Earth Engine, GeoPandas, NetworkX, Streamlit

### [Multimodal UPI Expense Auto-Categorizer](https://github.com/GouthamiGReddy/upi-expense-autocategorizer)
- Developed a desktop classification app combining **3-to-5 character n-gram TF-IDF** text features with `log1p`-transformed, `StandardScaler`-normalized transaction amounts across 875 records (**96.57% test accuracy** with a 55% confidence safeguard).
- **Stack:** Python, PyTorch, Scikit-Learn, Pandas, Tkinter

### [Breast Cancer Wisconsin Diagnostic Classification (Keras MLP)](https://github.com/GouthamiGReddy/breast-cancer-mlp-classifier)
- Built a **Keras Sequential neural network** on the Breast Cancer Wisconsin diagnostic dataset with `StandardScaler` preprocessing, achieving **95.61% test accuracy** across malignant and benign classes.
- **Stack:** Python, TensorFlow / Keras, Scikit-Learn, NumPy

### [Diabetes & BMI Statistical Hypothesis Testing (CDC BRFSS)](https://github.com/GouthamiGReddy/diabetes-bmi-hypothesis-testing)
- Conducted parametric and non-parametric statistical inference (**Welch's two-sample t-test, Shapiro-Wilk normality diagnostics, and confidence intervals**) across **70,692 CDC BRFSS survey records**.
- **Stack:** Python, Pandas, NumPy, SciPy, Matplotlib, Seaborn

### [Michaelis–Menten Enzyme Kinetics Curve Analysis](https://github.com/GouthamiGReddy/michaelis-menten-enzyme-kinetics)
- Modelled enzyme reaction rates using **Michaelis–Menten kinetics equations** across varying substrate concentrations to analyse saturation thresholds, $K_m$ markers, and partial-derivative rate sensitivity.
- **Stack:** Python, NumPy, Matplotlib

### [TSP Branch & Bound Interactive Studio](https://github.com/GouthamiGReddy/tsp-branch-and-bound-visualizer) · [Live Demo](https://gouthamigreddy.github.io/tsp-branch-and-bound-visualizer/)
- Built a browser-based **Branch & Bound** visualizer for the Travelling Salesperson Problem featuring interactive matrix/graph editing, step-by-step cost reduction, and live SVG state-space tree rendering.
- **Stack:** HTML5, CSS3, Vanilla JavaScript, SVG

### [Video Game Sales Exploratory & Predictive Analysis](https://github.com/GouthamiGReddy/video-game-sales-ml-analysis)
- Performed multi-region market trend analysis, missing-value imputation, and supervised predictive modelling on historical global video game sales (`vgsales.csv`).
- **Stack:** Python, Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn
