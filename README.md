# Computer-vision-lab-7
Face Detection 
Computer Vision Tasks in Colab
This notebook contains three computer vision tasks using OpenCV:

1. Face Detection in Images
Description: This script allows you to upload an image and detect human faces within it, drawing bounding boxes around each detected face.

Prerequisites:

opencv-python-headless library installed.
An image file (JPG, PNG) containing at least one human face.
Usage:

Run the code cell associated with this task.
You will be prompted to upload an image file.
After uploading, the script will process the image and display it with detected faces highlighted.
2. Face Detection in Videos
Description: This script processes a short video, detecting human faces in its frames. It displays periodic frames (every 20th frame, up to 100 frames) with bounding boxes around detected faces.

Prerequisites:

opencv-python-headless library installed.
A video file (MP4, AVI, etc.) containing at least one human face.
Usage:

Run the code cell associated with this task.
You will be prompted to upload a video file.
The script will then read the video, detect faces in frames, and display selected frames with detected faces.
3. Face Recognition
Description: This script trains a face recognition model (LBPHFaceRecognizer) on a provided dataset and then uses the trained model to recognize faces in a test image.

Prerequisites:

opencv-python-headless and numpy libraries installed.
A dataset for training: A face_recognition_dataset.zip file, which should unzip into /content/face_recognition_dataset/Faces.
Inside the Faces directory, create subdirectories for each person (e.g., /content/face_recognition_dataset/Faces/PersonA, /content/face_recognition_dataset/Faces/PersonB), with images of that person in their respective subdirectory.
A test image file (JPG, PNG) for recognition.
Usage:

Crucially: Upload face_recognition_dataset.zip to your Colab environment and unzip it into the /content/ directory. Ensure the structure content/face_recognition_dataset/Faces is created.
Example command to unzip (if needed after upload): !unzip -q /content/face_recognition_dataset.zip -d /content/
Run the code cell associated with this task.
If the dataset is found, the script will train the model.
You will then be prompted to upload a test image.
The script will process the test image, attempt to recognize faces, and display the image with recognized names and confidence scores.
