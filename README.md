# Implementation-of-Erosion-and-Dilation

## Aim
To implement Erosion and Dilation using Python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV

## Algorithm:
#### Step1:
import the neccesary packages

#### Step2:
create the text using cv2.put Text

#### Step3:
create the structuting element

#### Step4:
Erodde the image

#### Step5:
Dilate the image
 
## Program:

```
NAME :HIBA NASREEN M
REG NO : 212224040117
```
```
import cv2
import numpy as np
import matplotlib.pyplot as plt
```
```
# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)
```
```
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'HIRUTHIK SUDHAKAR', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
```
```
# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')
```
```
# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)
```
```
# Apply erosion (shrinking effect)
eroded_image = cv2.erode(image, kernel, iterations=1)
```
```
# Display the eroded image
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Eroded Image")
plt.axis('off')
```
```
# Apply dilation (expanding effect)
dilated_image = cv2.dilate(image, kernel, iterations=1)
```
```
# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('off')
```
## Output:

### Display the input Image

<img width="489" height="514" alt="image" src="https://github.com/user-attachments/assets/13c4d907-d06a-434e-8cde-905244e80146" />

### Display the Eroded Image

<img width="482" height="507" alt="image" src="https://github.com/user-attachments/assets/a6dbebbe-ba3e-4169-983f-5d488c8e996f" />

### Display the Dilated Image

<img width="488" height="506" alt="image" src="https://github.com/user-attachments/assets/810971d5-a2b2-4e74-9611-de9ab9fe039d" />

## Result
Thus the generated text image is eroded and dilated using python and OpenCV.


