🚗 Traffic Object Detection using YOLOv8

This project uses YOLOv8, a powerful deep learning model, to detect traffic objects such as vehicles, pedestrians, traffic signs, and cyclists in images and videos.

🧠 What the project does

Trains a YOLOv8 model on a custom traffic dataset.

Detects and labels different traffic objects in images or videos.

Evaluates model performance using metrics like accuracy and mAP.

Visualizes results by showing bounding boxes around detected objects.

Saves predictions as annotated images or videos.

🗂️ How it works

Prepare the dataset (images + YOLO labels).

Train the YOLOv8 model using Python (Ultralytics library).

Test the model on unseen images or videos.

View the predictions — each object appears with a colored box and label.

🧰 Tools used

Python for coding

Ultralytics YOLOv8 for object detection

OpenCV for handling images and videos

Matplotlib & Pandas for visualization and analysis

🎥 Example

You can input a traffic video, and the program will show:

Cars 🚗

Pedestrians 🚶

Signs 🚸

Cyclists 🚴

Each detected object will be highlighted in real-time and saved as a new annotated video.
