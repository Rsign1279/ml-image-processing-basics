# Image processing basics

OpenCV image loading, thresholding and filtering notebooks.

## Setup

Requires Python 3.10 or newer.

```bash
git clone https://github.com/Rsign1279/ml-image-processing-basics.git
cd ml-image-processing-basics
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Run

```bash
jupyter notebook WorkingWithImages.ipynb
jupyter notebook cv2test.ipynb
```

## Notes

- `WorkingWithImages.ipynb` reads `DogImage.jpg`, which is in the `ml-facial-recognition` repo under `Images/`. Copy it next to the notebook.
- `cv2test.ipynb` expects the sample images next to it; update the file names if one is missing. Sample images belong to their respective owners.

## Files

- `WorkingWithImages.ipynb`
- `cv2test.ipynb`
- `haarcascade_eye.xml`
- `haarcascade_frontalface_default.xml`
- `haarcascade_russian_plate_number.xml`
- `high-contrast-lady-bug-image-941x1024.png.webp`
- `internal_external.png`
- `istockphoto-177045005-1024x1024.jpg`
- `soccer-silhouette.jpg`
