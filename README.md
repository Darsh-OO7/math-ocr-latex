# math-ocr-latex

Convert handwritten mathematical equations into LaTeX code using deep learning.

This project implements a machine learning pipeline that takes images or InkML traces of handwritten mathematical expressions and converts them into LaTeX code. It uses advanced image preprocessing, a convolutional neural network for symbol recognition, and rule-based assembly of expressions.

---

## 🚀 Features

✅ Converts handwritten mathematical equations to LaTeX  
✅ Works with InkML datasets from CROHME competitions  
✅ Handles symbol segmentation, superscripts, subscripts, fractions, and layout  
✅ Uses EfficientNet for symbol recognition   
✅ Computes Damerau-Levenshtein distance to evaluate predictions  
✅ Designed for future deployment in web applications  

---

## 🖼️ Demo

<p align="center">
  <img src="result.png" width="400" alt="Input Handwritten Equation">
  <br>
  <b>Handwritten Input → LaTeX Output</b>
</p>


---

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- OpenCV
- NumPy & Pandas
- Scikit-learn
- Jupyter Notebooks
- Git

---

## 🔧 Installation

Clone the repository:

```bash
git clone https://github.com/AbhijeetRathi12/math-ocr-latex.git
cd math-ocr-latex
```
Install dependencies


## 🏃‍♂️ Usage

### Training the Model

Prepare the InkML data, then run:

```bash
jupyter notebook
```
This will open a browser window showing a file explorer of the repository.

Find and click:
```bash
CNN.ipynb
```

Once the notebook is open and path to data is adjusted:
- Go to the top menu:
    ```bash
    Cell → Run All
    ```


### Predicting LaTeX from an Image

Take the reference from `equation_rendering.ipynb` to load the trained model and generate LaTeX code from a handwritten equation image.

---

## 📈 Results & Evaluation

Model accuracy is evaluated using the **Damerau-Levenshtein distance** between predicted LaTeX strings and ground truth, capturing insertions, deletions, substitutions, and transpositions.

Example:

```
Ground truth: \frac{x+2}{y-3} = \sqrt{z}
Prediction:   \frac{x+2}{y-3} = \sqrt{z}
DL Distance:  0 (Perfect match)
```

Training time for the model was approximately 35 hours, achieving strong symbol classification performance.

---

## 💡 Future Work

- Develop a user-friendly web interface for real-time handwritten equation recognition.
- Explore Transformer-based models for end-to-end LaTeX sequence generation.
- Improve generalization to diverse handwriting styles beyond CROHME datasets.
- Optimize the model for mobile or lightweight deployment.

---


## 🤝 Contributing

Pull requests and issues are welcome! If you'd like to contribute, please open an issue first to discuss proposed changes.

---

## 🙌 Acknowledgments

- CROHME competitions for providing the InkML datasets.
- Google’s EfficientNet architecture.
- All contributors to open-source machine learning tools.

---

