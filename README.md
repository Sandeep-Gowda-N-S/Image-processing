import cv2
import numpy as np

# Read the image
img = cv2.imread("example.jpg")   # replace with your image path
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)  # convert to grayscale

# Apply thresholding
# Pixels > 127 become white (255), others become black (0)
_, thresh = cv2.threshold(gray, 127, 255, cv2.THRESH_BINARY)

# Find contours (boundaries of objects)
contours, _ = cv2.findContours(thresh, cv2.RETR_TREE, cv2.CHAIN_APPROX_SIMPLE)

# Draw contours on the original image
result = img.copy()
cv2.drawContours(result, contours, -1, (0, 255, 0), 2)

# Show results
cv2.imshow("Original", img)
cv2.imshow("Thresholded", thresh)
cv2.imshow("Contours", result)

cv2.waitKey(0)
cv2.destroyAllWindows()
