# Face detection and recognition with MTCNN

A notebook-based computer-vision project built around MTCNN face detection and an LFW-derived image collection. The current public tree contains `question_one/face_detection.ipynb` and a large image dataset under `question_two/`; it does not include a packaged application, requirements file, or published benchmark table.

## What is currently verifiable

- MTCNN is imported by the notebook for face detection.
- OpenCV, NumPy, and Matplotlib are used for image processing and inspection.
- The bundled images are derived from the Labeled Faces in the Wild (LFW) dataset. Review the upstream dataset terms before redistribution.
- No reproducible accuracy, precision, recall, F1, or recognition-model checkpoint is committed yet. This README deliberately does not claim a result that the repository cannot reproduce.

## Run the notebook

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook question_one/face_detection.ipynb
```

The notebook is an exploratory artifact. Before treating this as a recognition system, add a clear train/test protocol, identity-disjoint evaluation, model checkpoints, and a results table.

## License

The project code is MIT licensed. Dataset images retain the terms of their upstream source; see `DATASET_NOTICE.md`.
