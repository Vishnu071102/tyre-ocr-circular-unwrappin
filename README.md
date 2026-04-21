# 🔍 Tyre OCR using Circular Image Unwrapping

## 📌 Overview

This project focuses on extracting text from tyre sidewalls by transforming circular text into a readable linear format.

## 💡 Problem

Text on tyres is curved, making OCR difficult using traditional methods.

## 💡 Solution

Applied circular unwrapping transformation to convert curved text into straight format for accurate OCR.

## 🧠 Tech Stack

* Python
* OpenCV
* OCR (Tesseract / custom pipeline)

## ⚙️ Workflow

1. Capture tyre image
2. Detect circular region
3. Apply polar-to-cartesian transform
4. Perform OCR on unwrapped image

## 📊 Results

* Improved OCR accuracy
* Better readability of curved text


## 🚀 Future Improvements

* Deep learning OCR
* Real-time inspection system
* Industrial deployment

---
