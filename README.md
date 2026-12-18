# Student Exam & Study Dataset - Dimensionality Reduction (PCA and LDA)

     Overview
This project demonstrates dimensionality reduction on a synthetic dataset of 150 students. Each student has 4 scores (`Quiz`, `Assignment`, `Mid_exam`, `Final_exam`) and belongs to one of 3 performance levels (`Low`, `Medium`, `High`). The 4 scores are reduced to 2 components using:

  1. PCA (Principal Component Analysis)** — unsupervised; does not use performance level labels.
  2. LDA (Linear Discriminant Analysis)** — supervised; uses performance level labels.

     Files
1. pca_lda_new.py — generates the dataset, runs PCA and LDA, and saves the plot.
2. student_pca_vs_lda.png` — side-by-side 2D scatter plot comparing PCA and LDA.
3. requirements.txt — required Python packages (numpy, pandas, scikit-learn, matplotlib).
4. GITHUB_SUBMISSION.md` — submission checklist and Git workflow notes.
5. gitignore — excludes __pycache__/, *.pyc, .venv/, and venv/.

## How to Run
    bash
pip install -r requirements.txt
python pca_lda_new.py
