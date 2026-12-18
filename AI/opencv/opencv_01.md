# What is Opencv:
1. `Open Source Computer Vision Library ` yeah ek free aur open-source library hai. Isko C++ mein likha gaya hai, lekin aap isko Python mein bhi use kar sakte hain.
2. **Open Source**: Iska matlab hai yeh bilkul free hai, koi bhi isko use kar sakta hai aur iska code dekh sakta hai.
3. **Computer Vision**: Yeh computer science ki woh field hai jo computers ko insani aankhon ki tarah pictures aur videos ko analyze karna sikhati hai.

---

## OpenCV Purpose?

**Purpose** Insaan jab kisi cheez ko dekhta hai, to uska dimagh foran pehchan leta hai ke samne kya hai (jaise ke billi, gaari, ya kisi ka chehra). Lekin computer ke liye har picture sirf `numbers pixels` ka aik dher hoti hai. OpenCV ka maqsad computer ko aisi mathematical tools aur algorithms dena hai jis se woh un numbers ko samajh kar chehray, patterns, aur objects ko pehchan sakay.

---

## Where we use OpenCV:

* **Face Recognition:** Aapke phone ka Face Unlock feature ya Facebook par jab kisi ki picture par khud-ba-khud tag ka option aata hai, to peeche yeh tech chal rahi hoti hai.

* **Self-Driving Cars:** Tesla ya doosri autonomous (khud-kar) gaariyan road ki lanes, traffic lights, aur samne aane wale insano ko dekhne ke liye iska use karti hain.

* **CCTV Surveillance:** Security cameras mein jab koi achanak harkat (motion detection) hoti hai ya gaari ki number plate read karni hoti hai.

* **Medical Imaging:** X-rays, MRI scans, ya tumors wagera ko detect karne ke liye doctors aur software iska use karte hain.

* **Instagram/Snapchat Filters:** Jo filters aapke chehray par perfect set baithte hain (jaise dog ears ya glasses), woh OpenCV ke zariye chehray ke points ko track karke hi lagaye jaate hain.

---

## How to Work OpenCV:

OpenCV mein jab aap kisi image ko process karte hain, to uska aik bohot hi clear aur standard step-by-step tareeqay-kar (workflow) hota hai. Isay **Image Processing Pipeline** bhi kehte hain.

Aayein aasan Roman Urdu mein samajhte hain ke jab aap image processing karte hain, to sab se pehle kya hota hai, beech mein kya badlao aate hain, aur aakhir mein kya output milta hai.

---

## OpenCV Ka Overall Workflow:

1. **Image Ingestion / Input (Image Lena):** Step 1.
Sab se pehla kaam computer ko image dena hai. Aap `cv2.imread()` function ka use karke computer ki memory (hard drive ya direct camera feed) se image ko load karte hain. Is step par image apne asli rangon (BGR format) mein load hoti hai.


2. **Preprocessing (Image Ki Safai):** Step 2.
Asli image mein bohot zyada data hota hai jo computer ko slow kar sakta hai. Isliye hum image ko tayyar karte hain:

	- **Grayscale Conversion:** Rangon ko khatam karke image ko Black and White (Grayscale) kiya jata hai taake processing fast ho.
	- **Resizing:** Agar image bohot bari hai to uska size chota kiya jata hai.
	- **Blurring (Smoothing):** Image se faltu ka kachra ya "noise" (pixels ki kharabi) saaf karne ke liye use halka sa blur kiya jata hai.


3. **Segmentation & Detection (Ahem Hissay Alag Karna):** Step 3.
Ab computer image ke andar ahem cheezon ko dhoondta hai:

	- **Edge Detection:** Image mein maujood cheezon ke kinare (edges) dhoondna (jaise Canny Edge Detection).
	- **Thresholding:** Image ke background ko bilkul black aur kaam ki cheez ko bilkul white kar dena.
	- **Contours:** Shapes ki outer boundaries (boundaries) ko trace karna.


4. **Feature Extraction & Analysis (Data Nikalna):** Step 4.
Is step par computer faisla karta hai ya information nikalta hai. Maslan, agar aap chehra dhoond rahe hain, to computer dekhega ke chehre ke features (aankhein, naak) kahan hain. Agar aap koi shape dhoond rahe hain, to computer uske corners aur size ko calculate karega.


5. **Output & Visualization (Natija Dikhana):** Step 5.
Yeh aakhri step hai jahan aapko result milta hai:

	- **Drawing:** Aap dhoondi gayi cheez par rectangle ya circle draw karte hain (jaise `cv2.rectangle()`).
	- **Saving/Displaying:** `cv2.imshow()` se result screen par dikhaya jata hai ya `cv2.imwrite()` se nayi processed image ko save kar liya jata hai.

---

# Installation:

```bash
pip install opencv-python
```

## read Image:
```py
# OpenCV library ko import kiya
import cv2

# Image ko read kiya
image = cv2.imread('my_picture.jpg')

# Image ko screen par dikhaya
cv2.imshow('My Window', image)

# 3. Window ko tab tak khula rakha jab tak koi key press na ho
cv2.waitKey(0)
cv2.destroyAllWindows()
```

---

## Black and white Image:
1. computer ke liye colorful images ko samajhna mushkil hota hai.
2. Isliye hum image ko grayscale **Black** and **White** kar dete hain taake computer apna kaam jaldi kar sakay.

```py
import cv2

# Image laod
image = cv2.imread('test.jpg')

# cv2.cvtColor function ke zariye BGR (Color) ko GRAY (Black & White) mein badla
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Ab black & white image ko screen par dikhaya
cv2.imshow('Black and White Image', gray_image)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

---

## Threshold:
1. Threshold sirf **Roshni** (Intensity) par kaam karta hai, **Colors** par nahi. Threshold ka formula hota hai Agar pixel ki value **127** se zyada hai toh white karo, warna black karo.
2. image aik pixels ka hub hota hai jo numbers ki form mein hota hai.
3. her image mein numbers ki limit (0 - 255) tak hote hai isa zeyada nhe.
4. hum Threshold mein oin pixels ka numbers ko compare karte hai kue ka 
5. agar pixel ki value had se zyada hai -> uska color White - **255** kar do.
6. Agar pixel ki value had se kam ya barabar hai -> uska color Black - **0** kar do.

```py
import cv2

# Image read ki
img = cv2.imread('image1.png')

# phir COLORFULL image ko GRAY (Black & White) mein convert kiya - YE ZAROORI HAI!
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# gray -> actual gray image
# 127 -> jin pixels ki value 127 se greater hai oisa white kardu
# 255 -> ager koi pixel 127 se greater hai oisa white kardu
# cv2.THRESH_BINARY -> means yeah tu image black hoge yeah White iske ilawa nhe
	# - THRESH_BINARY
	# - THRESH_BINARY_INV
	# - THRESH_TRUNC
	# - THRESH_TOZERO
	# - THRESH_TOZERO_INV
ret, thresh_binary = cv2.threshold(gray, 127, 255, cv2.THRESH_BINARY)

# 4. Saari images dikhao: Original Color, Grayscale, aur Final Threshold wali
cv2.imshow('Original Color', img)
cv2.imshow('Grayscale (Black & White)', gray)
cv2.imshow('Final Threshold Result', thresh_binary)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

---

## Image ke Kinare (Edges) find karna:
1. Hum OpenCV ko bolte hain ke picture mein jahan jahan lines ya kinare (edges) hain, sirf unko highlight kare.
2. Iske liye hum **Canny Edge Detector** use karte hain.
3.  

```py
import cv2

image = cv2.imread('image1.png')
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# cv2.Canny algorithm ko image di. 100 aur 200 iski settings (thresholds) hain
edges = cv2.Canny(gray_image, 100, 200)

# Screen par sirf image ki lines (sketches) nazar aayein gi
cv2.imshow('Image Edges', edges)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

---

## Image Resize:
1. kisi image ko crop ya chota karna hain.

```py
import cv2
image = cv2.imread('image1.png')

# Humne computer ko kaha ke image ka size badal kar 300 width aur 200 height kar do
choti_image = cv2.resize(image, (300, 200))

cv2.imshow('Resize Image', choti_image)
cv2.waitKey(0)
```

---

## Image Blurring:

```py
import cv2

image = cv2.imread('image1.png')

# 0 -> means intensity of blue
# 11 , 11 -> how spread the blue
blue_image = cv2.GaussianBlur(image, (21, 21), 3)

cv2.imshow('Blur Image', blue_image)
cv2.waitKey(0)
```

---

## Write any text in Image:

```py
import cv2
image = cv2.imread('image1.png')

# image -> actual image
# 'Hello World!' -> text
# (50 , 100) -> x=50 , y=100
# cv2.FONT_HERSHEY_SIMPLEX -> Kis style (font) mein likhna hai
# # 1 -> font size iski value 0 se 2 tak hoti hai
# (0, 0, 255) -> Color
# 2 -> thickness
cv2.putText(image, 'Hello World!', (50, 100), cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 0, 255), 2)

cv2.imshow('Meme Text', image)
cv2.waitKey(0)
```

---

## Image Rotate:

```py
import cv2
image = cv2.imread('image1.png')

# cv2.ROTATE_90_CLOCKWISE
# cv2.ROTATE_180
# cv2.ROTATE_90_COUNTERCLOCKWISE
rorate_image = cv2.rotate(image, cv2.ROTATE_90_CLOCKWISE)

cv2.imshow('Rotated Image', rorate_image)
cv2.waitKey(0)
```

---

## **2. Image Flip (Image ko Ulta Karna)**
### **Types of Flip:**

1. **Horizontal Flip:** Image left se right reverse hoti hai.
2. **Vertical Flip:** Image upside down ho jati hai.
3. **Both:** Image horizontal aur vertical dono directions mein flip hoti hai.

### **Example:**

```py
import cv2

image = cv2.imread('image1.png')

# Horizontal Flip
horizontal = cv2.flip(image, 1)

# Vertical Flip
vertical = cv2.flip(image, 0)

# Both Horizontal and Vertical
both = cv2.flip(image, -1)

cv2.imshow('Original Image', image)
cv2.imshow('Horizontal Flip', horizontal)
cv2.imshow('Vertical Flip', vertical)
cv2.imshow('Both Flip', both)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

**Important Parameters:**

| Value | Meaning         |
| ----- | --------------- |
| `1`   | Horizontal Flip |
| `0`   | Vertical Flip   |
| `-1`  | Both directions |

## **3. Image Brightness**

### **Example:**

```py
import cv2

image = cv2.imread('image1.png')

# Brightness increase karne ke liye 50 add kiya
bright_image = cv2.convertScaleAbs(image, alpha=1, beta=50)

# Brightness decrease karne ke liye 50 subtract kiya
dark_image = cv2.convertScaleAbs(image, alpha=1, beta=-50)

cv2.imshow('Original Image', image)
cv2.imshow('Bright Image', bright_image)
cv2.imshow('Dark Image', dark_image)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

**Parameters:**

`cv2.convertScaleAbs(image, alpha, beta)`

- `image` = Original image.
- `alpha` = Contrast adjust karta hai.
- `beta` = Brightness adjust karta hai.

## **4. Image Contrast (Image ka Contrast Adjust Karna)**

### **Example:**

```py
import cv2

image = cv2.imread('image1.png')

# Contrast increase
high_contrast = cv2.convertScaleAbs(image, alpha=2, beta=0)

# Contrast decrease
low_contrast = cv2.convertScaleAbs(image, alpha=0.5, beta=0)

cv2.imshow('Original', image)
cv2.imshow('High Contrast', high_contrast)
cv2.imshow('Low Contrast', low_contrast)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

**Important:**

- `alpha = 1` means original contrast.
- `alpha > 1` means contrast increase.
- `0 < alpha < 1` means contrast decrease.

## **6. Image Color Channels (BGR, RGB)**

Yeh concept bohot important hai.

Computer ke andar color image 3 different channels se mil kar banti hai:

1. Blue
2. Green
3. Red

Iska matlab:

- Blue = First channel
- Green = Second channel
- Red = Third channel

### **Example:**

```py
import cv2

image = cv2.imread('image1.png')

# Blue channel extract kiya
blue = image[:, :, 0]

# Green channel extract kiya
green = image[:, :, 1]

# Red channel extract kiya
red = image[:, :, 2]

cv2.imshow('Original Image', image)
cv2.imshow('Blue Channel', blue)
cv2.imshow('Green Channel', green)
cv2.imshow('Red Channel', red)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

## **9. Contours (Object ki Boundary Find Karna)**

### **Example:**

```py
import cv2

image = cv2.imread('image1.png')

# Grayscale conversion
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Threshold apply kiya
ret, thresh = cv2.threshold(gray, 127, 255, cv2.THRESH_BINARY)

# Contours find kiye
contours, hierarchy = cv2.findContours(
    thresh,
    cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE
)

# Original image par contours draw kiye
cv2.drawContours(image, contours, -1, (0, 255, 0), 3)

cv2.imshow('Detected Contours', image)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

## **10. Image Masking (Image ka Specific Area Select Karna)**

Masking ka matlab image ke kisi specific area ko select karna aur baqi area ko ignore karna hai.

### **Example:**

```py
import cv2
import numpy as np

image = cv2.imread('image1.png')

# Black mask create kiya
mask = np.zeros(image.shape[:2], dtype=np.uint8)

# Mask mein aik white circle banaya
# Sirf circle wala area select hoga
cv2.circle(mask, (200, 200), 100, 255, -1)

# Original image par mask apply kiya
result = cv2.bitwise_and(image, image, mask=mask)

cv2.imshow('Original Image', image)
cv2.imshow('Mask', mask)
cv2.imshow('Masked Result', result)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

## **12. Image Morphological Operations**

### **Example:**

```py
import cv2
import numpy as np

image = cv2.imread('image1.png')

# Grayscale conversion
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Binary threshold
ret, thresh = cv2.threshold(gray, 127, 255, cv2.THRESH_BINARY)

# Kernel create kiya
kernel = np.ones((5, 5), np.uint8)

# Erosion
erosion = cv2.erode(thresh, kernel, iterations=1)

# Dilation
dilation = cv2.dilate(thresh, kernel, iterations=1)

# Opening
opening = cv2.morphologyEx(thresh, cv2.MORPH_OPEN, kernel)

# Closing
closing = cv2.morphologyEx(thresh, cv2.MORPH_CLOSE, kernel)

cv2.imshow('Original Threshold', thresh)
cv2.imshow('Erosion', erosion)
cv2.imshow('Dilation', dilation)
cv2.imshow('Opening', opening)
cv2.imshow('Closing', closing)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

## **13. Save Processed Image**

Jab hum image par processing karte hain toh aksar humein final result ko computer mein save karna hota hai.

Iske liye `cv2.imwrite()` use hota hai.

### **Example:**

```py
import cv2

image = cv2.imread('img1.png')

# Image grayscale ki
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Processed image save ki
cv2.imwrite('gray_image.png', gray)

print('Image successfully saved!')
```