# RxHandBD-ML: Handwritten Prescription Image Preprocessing

## 1. Overview

This project focuses on preprocessing handwritten medical prescription images from the **RxHandBD-ML** dataset to improve image quality and prepare them for Optical Character Recognition (OCR) and Handwritten Text Recognition (HTR) tasks.

The preprocessing pipeline applies several image processing techniques, including image inversion, grayscale conversion, noise removal, morphological erosion, text cropping, morphological dilation, and final image inversion.

The primary objective is to investigate how different image preprocessing techniques influence handwritten medical text recognition.

## 2. Dataset Description

RxHandBD is a handwritten medical prescription dataset designed to support research and development in OCR and HTR systems within the healthcare domain.

It provides handwritten medical words extracted from physical prescriptions, including generic medicine names, pharmaceutical brands, dosage forms, and clinical instructions.

### Dataset Versions

Two versions of the dataset are available:

1. **RxHandBD-Raw:** Original raw prescription data.
2. **RxHandBD-ML:** Machine-learning-compatible dataset with standardized images and predefined training and testing splits.

This project uses the **RxHandBD-ML** version.

### Dataset Statistics

| Attribute | Description |
|---|---|
| Total Images | 5,578 |
| Image Format | JPG |
| Image Resolution | 512 × 512 pixels |
| Unique Text Entries | 1,559 |
| Training Images | 4,463 (80%) |
| Testing Images | 1,115 (20%) |
| Dataset Type | Handwritten Medical Words |

### Dataset Structure

```text
RxHandBD-ML/
│
├── Train_Set/
│   ├── P1116.jpg
│   ├── P1117.jpg
│   └── ...
│
├── Test_Set/
│   ├── P0001.jpg
│   ├── P0002.jpg
│   └── ...
│
├── Train_Label.csv
└── Test_Label.csv
```

### Dataset Components

| Component | Description |
|---|---|
| Train_Set | Training prescription images |
| Test_Set | Testing prescription images |
| Train_Label.csv | Ground-truth labels for training |
| Test_Label.csv | Ground-truth labels for testing |

## 3. Preprocessing Pipeline

The following preprocessing operations are applied sequentially to the training images.

### 3.1 Image Inversion

**Technique:** PIL ImageOps.invert()

- Converts dark pixels into light pixels and vice versa.
- Changes the original image representation into an inverted format.
- Preserves the original image filenames.

**Output:** `Inverted_Train_Set/`

### 3.2 Grayscale Conversion

**Technique:** OpenCV cvtColor()

- Converts RGB images into single-channel grayscale images.
- Removes unnecessary color information.
- Simplifies subsequent image processing operations.

**Output:** `Grayscale_train_set/`

### 3.3 Noise Removal

**Technique:** Median Blur

- Applies median filtering to reduce image noise.
- Uses a 7 × 7 kernel.
- Helps suppress small noise while preserving some handwriting boundaries.

**Parameters:**
- Filter: Median Blur
- Kernel Size: 7 × 7

**Output:** `Denoised_Train_Set/`

### 3.4 Morphological Erosion

**Technique:** Morphological Erosion

- Applies erosion to grayscale images.
- Uses a rectangular structuring element.
- Modifies foreground regions according to pixel intensity and kernel characteristics.

**Parameters:**
- Kernel: 6 × 6
- Iterations: 1

**Output:** `Eroded_Train_Set/`

### 3.5 Text Cropping

**Technique:** Otsu Thresholding + Bounding Rectangle

- Applies Otsu thresholding to identify text regions.
- Detects the bounding rectangle around the foreground content.
- Removes unnecessary surrounding areas.
- Preserves configurable margins around the detected text.

**Cropping Parameters:**

| Margin | Pixels |
|---|---:|
| Top | 10 |
| Bottom | 0 |
| Left | 30 |
| Right | 30 |

**Output:** `Cropped_Train_Set/`

### 3.6 Morphological Dilation

**Technique:** Morphological Dilation

- Applies dilation to expand image regions.
- Uses a rectangular structuring element.
- Modifies handwriting stroke thickness depending on image polarity.

**Parameters:**
- Kernel: 8 × 8
- Iterations: 1

**Output:** `Dilated_Train_Set/`

### 3.7 Final Image Inversion

**Technique:** OpenCV bitwise_not()

- Inverts the pixel intensities of the dilated grayscale images.
- Produces the final inverted image representation.
- Preserves original image filenames.

**Output:** `Inverted_Dilated_Train_Set/`

## 4. Complete Preprocessing Workflow

```text
Original Training Images
          |
          v
     Image Inversion
          |
          v
   Grayscale Conversion
          |
          v
      Noise Removal
       (Median Blur)
          |
          v
   Morphological Erosion
          |
          v
      Text Cropping
    (Otsu Thresholding)
          |
          v
  Morphological Dilation
          |
          v
    Final Inversion
          |
          v
 Inverted_Dilated_Train_Set
```

## 5. Output Directory Structure

```text
/kaggle/working/
│
├── Inverted_Train_Set/
├── Grayscale_train_set/
├── Denoised_Train_Set/
├── Eroded_Train_Set/
├── Cropped_Train_Set/
├── Dilated_Train_Set/
└── Inverted_Dilated_Train_Set/
```

Intermediate directories are generated during the preprocessing pipeline.

## 6. Technologies and Libraries

The project uses the following technologies and Python libraries:

- Python
- OpenCV (cv2)
- Pillow (PIL)
- NumPy
- Matplotlib
- tqdm
- OS

## 7. Important Notes

1. All preprocessing operations preserve the original image filenames.
2. The original dataset remains unchanged because processed images are saved in separate directories.
3. The current implementation processes only the training images.
4. The testing images have not yet been processed using this pipeline.
5. Morphological operations are sensitive to foreground-background polarity. Image polarity should therefore be verified before applying erosion and dilation.
6. Kernel sizes and cropping margins are configurable and may require experimentation to avoid losing important handwriting details.
7. The original CSV label files should be retained to maintain image-label correspondence.

## 8. Potential Use Cases

The dataset and preprocessing pipeline can support research in:

- Handwritten Medical Prescription Recognition
- Optical Character Recognition (OCR)
- Handwritten Text Recognition (HTR)
- Medical Document Digitization
- Deep Learning-based Text Recognition
- Automated Pharmaceutical Text Extraction
- Healthcare Document Processing

The processed images can subsequently be used to train and evaluate OCR/HTR architectures such as CRNN, CNN-BiLSTM-CTC, and Vision Transformers.

## 9. Project Objective

The objective of this project is to investigate the effects of different image enhancement and morphological operations on handwritten medical prescription recognition.

By applying multiple preprocessing techniques, this project aims to prepare handwritten prescription images for subsequent OCR/HTR model development and evaluation.

## 10. Dataset Acknowledgment

The RxHandBD-ML dataset is the source of the handwritten prescription images used in this project.

Dataset statistics and descriptions are based on the supplied dataset documentation.

**Note:** Please refer to the original dataset publication or repository for the appropriate dataset citation and usage permissions.
