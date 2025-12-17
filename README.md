# HW4 Object Detection - 112511188

This readme provides the code and steps to reproduce my HW4 object detection results.

Python 3.x is required. Install dependencies first:
```bash
pip install -r requirements.txt
```
Train and evaluate the model:

```bash
python train.py

python evaluate.py

```
For TA grading on the private test set, please specify the test image path if required by the environment, for example:
```bash
python evaluate.py --source /path/to/private_test_set/images
```
The evaluation script loads `112511188.pt` by default.

If `112511188.pt` is not found, the evaluation script will automatically fall back to the best trained model. 
