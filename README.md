# Auto_Annotation_Agent
auto annotate pictures of person car truck people
# Auto Annotation Agent

Auto Annotation Agent is a Python-based tool that automatically annotates images using YOLO object detection and exports the results in Label Studio JSON format.

## Features

* YOLOv8 object detection
* Batch image processing
* Automatic Label Studio JSON export
* XML configuration parsing
* Ready for Label Studio integration
* Supports JPG, JPEG, and PNG images

## Project Structure

```text
Auto_Annotation_Agent/
│
├── images/
├── output/
│   ├── annotations/
│   └── annotated_images/
│
├── detect.py
├── export_ls.py
├── batch_annotate.py
├── xml_parser.py
├── test.xml
├── yolov8n.pt
└── requirements.txt
```

## Installation

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment:

Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Place images inside:

```text
images/
```

Run batch annotation:

```bash
python batch_annotate.py
```

Generated files will be saved to:

```text
output/annotations/
```

## Example Workflow

```text
Images
   ↓
YOLO Detection
   ↓
Bounding Boxes
   ↓
Label Studio JSON
   ↓
Human Review
```

## Future Roadmap

* XML-aware auto annotation
* Segmentation polygons
* Streamlit web interface
* Hugging Face deployment
* Label Studio API integration
* Auto dataset generation

## Technologies Used

* Python
* YOLOv8
* OpenCV
* Label Studio
* PostgreSQL
* XML Parsing

## Author

Talha Khalid
Electronics Engineer | AI Annotation & Computer Vision Enthusiast
