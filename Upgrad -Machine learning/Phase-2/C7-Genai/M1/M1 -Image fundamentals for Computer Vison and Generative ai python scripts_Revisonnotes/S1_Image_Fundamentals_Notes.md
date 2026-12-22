# S1 – Image Fundamentals (Revision Notes)

Covers notebooks M1S1_1 to M1S1_7. Library stack: `opencv-python (cv2)`, `numpy`, `matplotlib`, `scipy`.

Legend: **[NB]** = taught in the notebook. **[Extra]** = my added background or observation, not stated in the notebook.

---

## 1. Working with Images (M1S1_1)

### Core idea
A computer sees an image as a **numeric array**. A pixel ("picture element") is one intensity value, so an image is a function `I(x, y)` returning intensity at each location.

### Shape of an image array
| Image type | Shape | Meaning |
|---|---|---|
| Colour | `(rows, cols, channels)` = `(H, W, 3)` | height, width, colour channels |
| Grayscale | `(H, W)` | one intensity per pixel, no channel axis |

- Outermost axis = rows (height), then columns (width), then channels.
- Colour pixel example: `[247, 247, 247]`.

### The BGR vs RGB trap (very common bug)
- OpenCV `cv2.imread` loads channels in **B, G, R** order.
- Matplotlib `plt.imshow` assumes **R, G, B** order **[Extra: precise wording; the notebook says imshow "displays BGR", but really it assumes RGB, so BGR data appears with red and blue swapped]**.
- Result if you skip conversion: the blue car shows up brown/orange.
- Fix: `plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))`.

### Key functions
| Function | Purpose |
|---|---|
| `cv2.imread(path)` | Load image as BGR `uint8` array. `cv2.imread(path, 0)` loads as grayscale |
| `cv2.cvtColor(img, cv2.COLOR_BGR2RGB)` | Convert colour order for display |
| `cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)` | RGB/BGR to grayscale (3 channels collapse to 1) |
| `img.shape`, `img.dtype`, `np.max(img)`, `np.min(img)` | Inspect the array |

### Data type: `uint8`
- Pixel values are **unsigned 8-bit integers: 0 to 255** (0 = black, 255 = white).
- **Wrap-around**: `255 + 1 = 0` and `0 - 1 = 255`. It does **not** saturate. This causes many bugs (see Chapter 2).

### Channels
- **Monochrome channel**: take one slice. In BGR: `img[:,:,0]` = Blue, `[:,:,1]` = Green, `[:,:,2]` = Red.
- **Swapping channels**: copy the array first (`img.copy()`), then swap slices through a temp variable. Swapping B and R yields a colour-shifted image.
- **Gotcha**: slicing in NumPy gives a *view*, not a copy. Without `.copy()` you modify the original image.

### Helper used throughout
```python
def show_image(img, fig_size=None):
    img = img.astype('uint8')
    plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
```

---

## 2. Mathematical Operations with Images (M1S1_2)

Topics: addition, averaging, multiplication, blending, differencing, masking, bitwise operations.

### 2.1 Arithmetic and the uint8 overflow problem
Three variants on `image1` + `image2` give three different results:

| Expression | What happens | Result |
|---|---|---|
| `image1 + image2` | Sum exceeds 255 and wraps (mod 256) | Garbled, dark/noisy patches |
| `image1//2 + image2//2` | Halve first (values <= 127), then add, so no overflow | Correct average |
| `(image1 + image2)//2` | Overflow happens *before* halving | Still wrong |

Mini-example from the notebook: `a=200, b=100` as `uint8`:
- `c = a/2 + b/2` gives `150.0`. Division converts to float first, so no overflow.
- `d = (a+b)/2` gives `22.0` in NumPy 2.x. `a+b = 300`, which wraps to `44`, and `44/2 = 22`.
- **Rule: order of operations matters when the dtype is `uint8`.** Divide or convert to float before adding.
- **[Extra]** I ran this on NumPy 2.5.1 and got 150.0 vs 22.0. Older NumPy 1.x treats 0-d arrays with value-based casting and may print equal values, so the effect can depend on NumPy version. With real image arrays it always wraps.
- **[Extra]** `cv2.add()` and `cv2.subtract()` **saturate** (clamp at 255 / 0). The NumPy `+` and `-` operators **wrap**.

### 2.2 Multiplication (brightness)
- Multiply pixel values by a factor > 1 to brighten (1.5 in the notebook).
- Convert to `float`, multiply, **then `np.clip(x, 0, 255)`**, then convert back to `uint8`.
- Without `clip`, values above 255 wrap when cast to `uint8`, so the image looks distorted.
- `normalize_image` helper: convert to float and divide by max to get a 0 to 1 range.

### 2.3 Image blending
Weighted combination of two images (same size, so `cv2.resize` both to e.g. 500x500 first):

```
blended = alpha * img1 + (1 - alpha) * img2
```
OpenCV equivalent: `cv2.addWeighted(src1, alpha, src2, beta, gamma)` computes `src1*alpha + src2*beta + gamma`.
- `alpha = 0.5` gives an equal mix. Increase alpha to favour image 1.
- `addWeighted` saturates automatically, so it is safer than manual maths.

### 2.4 Image differencing (change detection)
Goal: find what changed between two images (the notebook finds missing fruit).
```python
diff = cv2.subtract(new_img, orig_img)
gray = cv2.cvtColor(diff, cv2.COLOR_BGR2GRAY)
diff[gray > 5] = [0, 0, 255]     # paint differing pixels red
```
- Threshold (`> 5`) ignores tiny noise-level differences.
- Always work on `.copy()` of the images.
- **[Extra]** `cv2.subtract(a, b)` only keeps where `a > b` (negatives clamp to 0). For two-sided differences use `cv2.absdiff(a, b)`.

### 2.5 Masking
- A **mask** is a binary image (0/255) that selects pixels.
- Boolean indexing applies it: `new_img[gray > 5] = [0,0,255]` overlays red on the changed pixels, which localises the difference.

### 2.6 Bitwise operations
Work on the binary representation of pixel values.

| Op | Function | Effect on masks |
|---|---|---|
| NOT | `cv2.bitwise_not` | Inverts (black <-> white) |
| AND | `cv2.bitwise_and` | Keeps only pixels white in **both** (common area) |
| OR | `cv2.bitwise_or` | Keeps pixels white in **either** (union) |

- Mask creation: `_, mask = cv2.threshold(gray, 245, 255, cv2.THRESH_BINARY)`.
- Fun application: ANDing two images (`bit1`, `bit2`) reveals a hidden pattern. This is the idea behind simple image **steganography**.

> The intro lists "Sharpening and Darkening", but the notebook has no code cells for them. Darkening is just multiplication by a factor < 1.

---

## 3. Image Filters (M1S1_3)

### Concept
A **filter (kernel)** is a small matrix slid over the image. At every position, take the weighted sum of neighbouring pixels (**convolution/correlation**). Different kernels give different effects.

Generic call: `cv2.filter2D(img, -1, kernel)` (`-1` means output has the same depth as input).

### 3.1 Smoothing / blurring filters
| Filter | Call | How it works | Best for |
|---|---|---|---|
| **Average (box)** | `filter2D` with `np.ones((5,5))/25` | Every neighbour gets equal weight (1/25) | Uniform blur |
| **Gaussian** | `cv2.GaussianBlur(img,(5,5),0)` | Weights follow a bell curve; centre pixels count more | Natural-looking blur, pre-processing before edge detection |
| **Median** | `cv2.medianBlur(img, 5)` | Replaces the centre pixel with the **median** of the window | **Salt-and-pepper noise** |
| **Bilateral** | `cv2.bilateralFilter(img,5,50,50)` | Gaussian in *space* x Gaussian in *intensity difference* | Removing noise **while preserving edges** |

Notes:
- Gaussian kernel size must be **positive and odd** (3, 5, 7...). The last arg `0` lets OpenCV compute sigma from the kernel size.
- Average vs Gaussian: the visible difference is subtle.
- Box/Gaussian/median all tend to blur edges. Bilateral is the edge-preserving option.
- Median kernel size must also be odd (`3`, `5`).

### 3.2 Denoising demo (salt and pepper)
- Salt-and-pepper noise = random pixels forced to 0 (pepper) or 255 (salt).
- The custom `imnoise(img, dens)`: draw a random matrix; pixels with `x < dens/2` become 0, those with `dens/2 <= x < dens` become 255. `dens=0.15` means 15% of pixels are corrupted.
- `cv2.medianBlur(noisy, 3)` removes them. A mean filter would only smear the outliers, while the median discards them.

### 3.3 Edge detection
- **Edge** = sharp change in intensity between regions. Mathematically that is a high **derivative (gradient)** of the intensity function. All edge operators approximate this.
- **Always blur first** (`GaussianBlur`) so noise does not create broken or spurious edges.

| Operator | Idea | Call |
|---|---|---|
| **Sobel** | 1st derivative using two 3x3 kernels for horizontal (Gx) and vertical (Gy) gradients; directional | `cv2.Sobel(blur, cv2.CV_64F, 1, 0, ksize=5)` (x) / `(…, 0, 1, …)` (y) |
| **Laplacian** | **2nd** derivative, high-pass, direction-independent; noise-sensitive (so Gaussian first = "LoG") | `cv2.Laplacian(blur, cv2.CV_64F)` |
| **Canny** | Multi-stage, cleanest result | `cv2.Canny(blur, t1, t2)` |

Sobel details:
- `dx=1, dy=0` finds **vertical** edges (change along x). `dx=0, dy=1` finds **horizontal** edges.
- Use `cv2.CV_64F` so negative gradients (dark-to-light vs light-to-dark) aren't lost, then `cv2.convertScaleAbs()` to take absolute values and scale back to `uint8` for display. This is why the first Sobel output "looks strange".
- Combine x and y results, e.g. with `bitwise_or` on the absolute results.

Canny's 4 stages:
1. Gaussian blur (noise reduction)
2. Gradient calculation (Sobel)
3. **Non-maximum suppression** (thin edges to 1 pixel)
4. **Hysteresis (double) thresholding** (strong edges kept, weak edges kept only if connected to strong ones)

**[Extra]** In `cv2.Canny(img, threshold1, threshold2)`, the convention is `threshold1` = low and `threshold2` = high. The notebook passes `(60, 20)` (reversed); OpenCV swaps them internally, so it still works.

---

## 4. Image Transformations (M1S1_4)

Used for geometric manipulation, and heavily for **data augmentation** in deep learning (producing more training variety from the same images).

| Transform | Code | Notes |
|---|---|---|
| **Rotation** | `scipy.ndimage.rotate(img, 90)` | Positive = anticlockwise, negative = clockwise. For non-multiples of 90 the output size grows by default so the corners aren't cut off **[Extra]** |
| **Mirroring (flip)** | `np.flip(img, 1)` horizontal, `np.flip(img, 0)` vertical | Axis 1 = left-right, axis 0 = top-bottom |
| **Resizing** | `cv2.resize(img, (50, 50))` | Size is given as **(width, height)**, the opposite of the `shape` order **[Extra]**. Used to match a model's input size |
| **Translation** | `cv2.warpAffine(img, M, (cols, rows))` with `M = [[1,0,tx],[0,1,ty]]` | `tx` shifts right, `ty` shifts down. Output size is `(width, height)`. Useful for tracking, alignment, animation |

Translation matrix: the first row `[1, 0, tx]` shifts x, the second `[0, 1, ty]` shifts y. The notebook uses `tx=80, ty=30`.

---

## 5. Image Features (M1S1_5)

Classical (pre-deep-learning) feature extraction: colour, template, line and shape detection.

### 5.1 Colour detection
Goal: highlight only red apples and grey out everything else.
1. Define a colour range in BGR: `lower=[0,0,0]`, `upper=[100,80,255]` (Blue <= 100, Green <= 80, Red up to 255). The idea is that Red must dominate while allowing some lighting variation.
2. `mask = cv2.inRange(img, lower, upper)` gives a binary mask (255 where the pixel is in range).
3. `cv2.bitwise_or(img, img, mask=mask)` extracts only the red regions from the colour image.
4. `cv2.bitwise_or(gray_img, result)` overlays the red regions on a grayscale version of the picture.

**[Extra]** Because the lower bound for Red is 0, very dark pixels also pass this range. HSV colour space is usually more robust for colour thresholding.

### 5.2 Template matching
Find a small pattern (template) inside a larger image by sliding it over every position and scoring similarity (correlation). The best score marks the location.
- Notebook's method: `scipy.signal.correlate2d(img, template, mode='same')`, then `np.argmax` gives the peak, and `np.unravel_index` converts it to `(y, x)`. Subtract half the template size to get the top-left corner.
- **Subtract the mean** from both image and template first (`1.*img - np.mean(img)`). This stops bright regions from winning just because they are bright.
- Draw the result with `cv2.rectangle`.
- Limitation: not robust to **scale or rotation** changes.
- **[Extra]** OpenCV's built-in version is `cv2.matchTemplate` (e.g. `TM_CCOEFF_NORMED`), which is faster.

### 5.3 Line detection (Hough transform)
Pipeline: Gaussian blur -> `Canny(50,150)` -> `cv2.HoughLinesP`.
- **HoughLines** (standard) returns line parameters (rho, theta). **HoughLinesP** (probabilistic) returns segment **end points** `(x1,y1,x2,y2)` directly and is faster.
- Parameters used: `rho=1` px, `theta=pi/180` (1 degree), `threshold=15` (min votes), `minLineLength=50`, `maxLineGap=10` (max gap to join segments).
- Draw with `cv2.line`.

### 5.4 Circle detection (Hough circles)
- Convert to gray and apply `medianBlur(…, 5)`. Then `cv2.HoughCircles(blur, cv2.HOUGH_GRADIENT, dp=1, minDist, param1=50, param2=30, minRadius, maxRadius)`.
- `minDist` = minimum distance between detected centres. `minRadius`/`maxRadius` limit the search. `param1` is the Canny high threshold. `param2` is the accumulator threshold: **lower gives more (and more false) circles**.
- Draw with `cv2.circle`.

### 5.5 Square / rectangle / triangle detection (contours)
Shared pipeline:
1. Gray -> `cv2.threshold(gray, 230, 255, THRESH_BINARY)`
2. `cv2.findContours(…, RETR_TREE, CHAIN_APPROX_SIMPLE)` gives outlines
3. `cv2.approxPolyDP(cnt, 0.009 * arcLength, True)` simplifies each contour to a polygon. A smaller epsilon keeps more vertices.
4. Count vertices (`len(approx)`):
   - **3** gives a triangle.
   - **4** gives a quadrilateral. Then compute the bounding box aspect ratio `w/h`: **0.95 to 1.05 gives a square, otherwise a rectangle**.
5. Skip contours bigger than 80% of the image area (this removes the image border/background).
6. Annotate with `cv2.drawContours` and `cv2.putText`.

---

## 6. Region of Interest and Segmentation (M1S1_6)

### 6.1 ROI (Region of Interest)
- An ROI is a sub-region of the image you actually care about. It saves computation ("why scan the sky for pedestrians?").
- Cropping = **NumPy slicing, rows first**: `roi = img[y:y+h, x:x+w]`. `(x, y)` is the top-left corner, and `w, h` are the width and height.
- Draw a bounding box with four `cv2.line` calls (or `cv2.rectangle`).

### 6.2 Segmentation
Partition an image into regions that are disjoint and together cover the whole image. Pixels inside a region meet the same criterion. The result is not unique; it depends on the method and parameters.

**Thresholding**
- Convert to binary: `cv2.threshold(gray, 127, 255, THRESH_BINARY_INV)`.
- **[Extra]** With `THRESH_BINARY`, pixels above 127 become 255. With `THRESH_BINARY_INV` it is reversed: pixels above 127 become 0 and the rest become 255. The notebook's code comment describes the non-inverted version.

**Contours**
- Outlines of the white shapes in the binary image: `cv2.findContours(thresh, RETR_EXTERNAL, CHAIN_APPROX_SIMPLE)`, then `cv2.drawContours`.
- `RETR_EXTERNAL` = outermost contours only. `CHAIN_APPROX_SIMPLE` stores only the corner points (saves memory).

**Watershed algorithm**
- Fixes cases where thresholding fails because objects touch or overlap (e.g. a car and its shadow).
- Analogy: treat the grayscale image as a **topographic map**, "flood" it from markers, and build **dams (ridges)** where the floods from different basins meet.
- Steps in the notebook:
  1. Threshold, then **morphological opening** (`MORPH_OPEN`, 3x3, 2 iterations) to remove noise.
  2. **Sure background** = `dilate(opening)`.
  3. **Sure foreground** = threshold of the **distance transform** at 70% of its max (pixels far from any background).
  4. **Unknown region** = sure background minus sure foreground.
  5. Label the markers with `connectedComponents`, add 1 (so the background isn't 0), and set the unknown region to 0.
  6. `cv2.watershed(image, markers)`. Boundary pixels become `-1`; mark them red.
- Visualise segments by normalising `markers` to 0-255 and applying `cv2.applyColorMap(..., COLORMAP_JET)`. Each colour is a "catchment basin".
- **Gotcha**: the notebook modifies `image` in place when painting the boundaries (`image[markers == -1] = ...`). Copy the image first if you still need the original.

---

## 7. Image Distributions (M1S1_7)

### Histogram
- A histogram plots **how many pixels have each intensity (0 to 255)**. It shows brightness, contrast and overall composition:
  - Peaks on the left = dark image. Peaks on the right = bright image.
  - Narrow spread = low contrast. Wide spread = high contrast.
- Two ways to compute:
  - `plt.hist(gray.ravel(), 256, range=[0,256])` flattens with `ravel()` and bins.
  - `cv2.calcHist([img], [channel], mask, [256], [0,256])` is faster and OpenCV-native. Arguments: image list, channel index, optional mask, number of bins, value range.
- For colour images, plot one histogram per channel.
- **[Extra]** The notebook loops `('r','g','b')` with channel index `i = 0,1,2`. Because OpenCV is BGR, index 0 is actually **Blue**, so the colour labels in that plot are swapped. The single `calcHist(..., [0], ...)` example is likewise the Blue channel.

### Image statistics
`np.max`, `np.min`, `np.mean`, `np.median` over the pixels. Together with histograms these are the **EDA (exploratory data analysis) step for images**. The notebook says they'll matter later for **transfer learning** (matching your data to the pretraining data) and for **data drift detection** (comparing the intensity distribution of new images to the training set).

---

## Quick revision: cheat sheet

| Task | Go-to function |
|---|---|
| Load / convert | `cv2.imread`, `cv2.cvtColor` |
| Safe brightness change | float -> multiply -> `np.clip(0,255)` -> `uint8` |
| Blend two images | `cv2.addWeighted` |
| Compare two images | `cv2.subtract` / `cv2.absdiff` + threshold |
| Select pixels | `cv2.inRange`, `cv2.threshold`, bitwise ops with `mask=` |
| Blur | `GaussianBlur` (general), `medianBlur` (salt-pepper), `bilateralFilter` (keep edges) |
| Edges | `Sobel` (directional), `Laplacian` (2nd derivative), `Canny` (best) |
| Geometry | `ndimage.rotate`, `np.flip`, `cv2.resize`, `cv2.warpAffine` |
| Shapes | `findContours` + `approxPolyDP` (polygons), `HoughLinesP`, `HoughCircles` |
| Crop | `img[y:y+h, x:x+w]` |
| Separate touching objects | Watershed |
| Distribution | `cv2.calcHist`, `plt.hist` |

## Self-test questions
1. Why does `255 + 1 = 0` for an image array, and how do you avoid it?
2. Why does a blue car look brown in `plt.imshow` after `cv2.imread`?
3. Which blur is best for salt-and-pepper noise and why? Which preserves edges?
4. Why blur before edge detection?
5. Sobel vs Laplacian: what is the difference (1st vs 2nd derivative)?
6. List Canny's four stages.
7. How does `approxPolyDP` + vertex count identify shapes? How is square vs rectangle decided?
8. Why does Watershed succeed where simple thresholding fails?
9. What does an image histogram tell you, and why is it useful later (drift, transfer learning)?
