
## Example 01 - `main.py`:

```py

import cv2
import numpy as np

from color_engine import ColorDetectionEngine


IMAGE_PATH = "image.png"

image = cv2.imread(IMAGE_PATH)

if image is None:
    raise FileNotFoundError(f"Image not found: {IMAGE_PATH}")


engine = ColorDetectionEngine(min_area=300)

CONTROL_WINDOW = "Color Controls"
RESULT_WINDOW = "Detection Result"


def nothing(value):
    pass


# Create windows
cv2.namedWindow(CONTROL_WINDOW)
cv2.namedWindow(RESULT_WINDOW)

# HSV controls
cv2.createTrackbar("Hue", CONTROL_WINDOW, 0, 179, nothing)
cv2.createTrackbar("Saturation", CONTROL_WINDOW, 200, 255, nothing)
cv2.createTrackbar("Brightness", CONTROL_WINDOW, 200, 255, nothing)

# Detection tolerance
cv2.createTrackbar("Hue Tolerance", CONTROL_WINDOW, 15, 90, nothing)
cv2.createTrackbar("Saturation Tolerance", CONTROL_WINDOW, 100, 255, nothing)
cv2.createTrackbar("Brightness Tolerance", CONTROL_WINDOW, 100, 255, nothing)


while True:

    # Read slider values
    h = cv2.getTrackbarPos("Hue", CONTROL_WINDOW)
    s = cv2.getTrackbarPos("Saturation", CONTROL_WINDOW)
    v = cv2.getTrackbarPos("Brightness", CONTROL_WINDOW)

    h_tol = cv2.getTrackbarPos("Hue Tolerance", CONTROL_WINDOW)
    s_tol = cv2.getTrackbarPos("Saturation Tolerance", CONTROL_WINDOW)
    v_tol = cv2.getTrackbarPos("Brightness Tolerance", CONTROL_WINDOW)

    # Selected color preview
    selected_hsv = np.uint8([[[h, s, v]]])
    selected_bgr = cv2.cvtColor(
        selected_hsv,
        cv2.COLOR_HSV2BGR
    )[0][0]

    preview = np.zeros((110, 420, 3), dtype=np.uint8)
    preview[:] = selected_bgr

    # Readable color information
    b, g, r = map(int, selected_bgr)

    hex_color = f"#{r:02X}{g:02X}{b:02X}"

    text_color = (
        (0, 0, 0) if (r * 299 + g * 587 + b * 114) / 1000 > 140
        else (255, 255, 255)
    )

    cv2.putText(
        preview,
        f"Selected Color: {hex_color}",
        (15, 45),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.7,
        text_color,
        2
    )

    cv2.putText(
        preview,
        f"RGB: {r}, {g}, {b}",
        (15, 80),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.6,
        text_color,
        2
    )

    # Run detection
    detection = engine.detect(
        image,
        h,
        s,
        v,
        h_tol,
        s_tol,
        v_tol
    )

    result = detection["result"].copy()

    cv2.putText(
        result,
        f"Detected Objects: {detection['count']}",
        (15, 35),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.9,
        (0, 255, 0),
        2
    )

    # Display
    cv2.imshow(CONTROL_WINDOW, preview)
    cv2.imshow(RESULT_WINDOW, result)

    key = cv2.waitKey(30) & 0xFF

    if key == 27 or key == ord("q"):
        break


cv2.destroyAllWindows()
```

---


## Example 01 - `color_engine.py`:
```py

import cv2
import numpy as np


class ColorDetectionEngine:

    def __init__(self, min_area=300):
        self.min_area = min_area

        self.kernel = cv2.getStructuringElement(
            cv2.MORPH_ELLIPSE,
            (5, 5)
        )

    def detect(
        self,
        image,
        target_h,
        target_s,
        target_v,
        h_tolerance=10,
        s_tolerance=60,
        v_tolerance=60
    ):

        if image is None:
            raise ValueError("Invalid input image.")

        hsv = cv2.cvtColor(image, cv2.COLOR_BGR2HSV)

        h, s, v = cv2.split(hsv)

        # Circular hue distance handles red at 0/179.
        hue_diff = np.abs(
            h.astype(np.int16) - int(target_h)
        )

        hue_diff = np.minimum(
            hue_diff,
            180 - hue_diff
        )

        saturation_diff = np.abs(
            s.astype(np.int16) - int(target_s)
        )

        brightness_diff = np.abs(
            v.astype(np.int16) - int(target_v)
        )

        # For low-saturation colors, hue is unreliable.
        if target_s < 35:
            hue_mask = np.ones_like(h, dtype=bool)
        else:
            hue_mask = (
                (hue_diff <= h_tolerance) &
                (s >= 25)
            )

        mask = (
            hue_mask &
            (saturation_diff <= s_tolerance) &
            (brightness_diff <= v_tolerance)
        ).astype(np.uint8) * 255

        # Remove small noise.
        mask = cv2.morphologyEx(
            mask,
            cv2.MORPH_OPEN,
            self.kernel
        )

        # Fill small gaps inside detected regions.
        mask = cv2.morphologyEx(
            mask,
            cv2.MORPH_CLOSE,
            self.kernel
        )

        contours, _ = cv2.findContours(
            mask,
            cv2.RETR_EXTERNAL,
            cv2.CHAIN_APPROX_SIMPLE
        )

        result = image.copy()
        detected_objects = []

        for contour in contours:

            area = cv2.contourArea(contour)

            if area < self.min_area:
                continue

            x, y, w, h = cv2.boundingRect(contour)

            cv2.rectangle(
                result,
                (x, y),
                (x + w, y + h),
                (0, 255, 0),
                2
            )

            detected_objects.append({
                "x": x,
                "y": y,
                "width": w,
                "height": h,
                "area": round(area, 2)
            })

        return {
            "result": result,
            "mask": mask,
            "count": len(detected_objects),
            "objects": detected_objects
        }
```