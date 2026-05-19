# Prompt-Guided Object Material Editing using Intrinsic Decomposition, Segmentation, and Diffusion Refinement

A hybrid, physics-inspired computer vision pipeline that edits the material appearance of objects in images (e.g., converting plastic to metallic) while strictly preserving object geometry and scene structure.

This project explores the limitations of pure generative approaches (like Stable Diffusion + LoRA) for structural image editing tasks and solves them by blending classical physics-based image processing with modern generative refinement.

---

## 📄 Project Documentation

* 📖 **Read the Full Project Report:** **[Download / View PDF Report Here](https://drive.google.com/file/d/1ToG_fTg8DoeYjajmfHqv5d5MShj33aEs/view?usp=sharing)** *(Replace this placeholder with the URL to your hosted file, such as a Google Drive, GitHub Releases, or Overleaf shared link)*

---

## 📌 Project Overview & Motivation

### The Problem with Pure Diffusion

While generative models like Stable Diffusion excel at creating realistic textures, they fundamentally struggle with targeted material editing. Because geometry, lighting, and material properties are entangled in latent space, increasing the editing strength (`img2img` strength) introduces structural distortion, warped boundaries, and background artifacts.

### Our Solution

We implement a hybrid pipeline where a **physics-based intrinsic editing framework** handles the heavy lifting of material transformation (ensuring geometry is 100% preserved), while a fine-tuned **LoRA Diffusion adapter** is optionally utilized strictly for subtle visual and textural refinement.

---

## ⚙️ System Architecture

The pipeline processes images through the following modular stages:

1. 
**Automatic Object Segmentation:** A lightweight combination of frequency-based saliency detection and GrabCut refinement isolates the target foreground object.


2. 
**Intrinsic Image Decomposition:** Separates the image into physically meaningful layers: Albedo (reflectance), Shading (illumination), and Specular components.


3. 
**Frequency Band Extraction:** Isolates mid-frequency bands (governing soft plastic-like gradients) and high-frequency bands (governing sharp metallic highlights).


4. 
**Material Transformation:** Directly manipulates the mathematical properties of the intrinsic bands depending on the target material (Silver, Gold, Copper, Plastic).


5. 
**Image Reconstruction:** Recomposes the altered layers using the physical formulation: $I = A \times S + R$.


6. 
**Optional Diffusion Refinement:** Passes the reconstructed image through a custom LoRA fine-tuned Stable Diffusion 1.5 model via `img2img` to inject realistic surface micro-textures.



---

## 🛠️ Tech Stack & Dependencies

* 
**Interface:** Streamlit 


* 
**Core Computer Vision:** OpenCV, NumPy 


* 
**Deep Learning & Generative AI:** PyTorch, Hugging Face `diffusers`, `accelerate` 


* 
**Hardware Acceleration:** Apple Silicon MPS Backend optimized (M4 Mac Mini native) 



---

## 🚀 Getting Started & Running the Streamlit Interface

Follow these instructions to set up the environment and launch the interactive application.

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Prompt-Guided-Material-Editing.git
cd Prompt-Guided-Material-Editing

```

### 2. Set Up a Virtual Environment

It is highly recommended to use a clean virtual environment (Python 3.10+ recommended).

```bash
# Create environment
python3 -m venv venv

# Activate environment
# On macOS/Linux:
source venv/bin/activate
# On Windows:
.\venv\Scripts\activate

```

### 3. Install Dependencies

Install the required packages using `pip`:

```bash
pip install --upgrade pip
pip install streamlit opencv-python-headless numpy torch torchvision diffusers accelerate transformers

```

### 4. Download / Place Model Weights

The system uses **Stable Diffusion 1.5** along with your custom-trained **LoRA weights**.

* Ensure your LoRA weights file (e.g., `pytorch_lora_weights.safetensors`) is located in a `./weights/` directory, or configure the path inside your application script.

### 5. Launch the Streamlit App

Run the following command to boot up the interactive user interface:

```bash
streamlit run app.py

```

Once running, your local browser should automatically open `http://localhost:8501`.

---

## 🖥️ How to Use the Interface

1. 
**Upload an Image:** Drop any image containing a distinct foreground object (e.g., from the ECSSD dataset) into the file uploader.


2. 
**Review Segmentation:** The system will display the automatically generated mask boundaries.


3. 
**Select Target Material:** Use the sidebar dropdown to choose between **Metallic** or **Plastic** settings. Adjust specific presets like gold, silver, or copper.


4. 
**Physics Parameter Control:** Tweak individual parameters (e.g., specular amplification, shading sharpness) to manually customize the material properties.


5. 
**Enable LoRA Diffusion Refinement:** Toggle the checkbox to allow generative fine-tuning. Use the **Diffusion Contribution Slider** to dictate influence:


* 
**0%–20%:** Pure physics-based editing (Flawless geometry preservation).


* 
**20%–50%:** Optimal range (Introduces fine reflections and micro-textures).


* 
**>50%:** Generative distortion territory (Not recommended if geometry preservation is crucial).




6. 
**Download:** Export your final rendered image.



---

## 📊 Experimental Results Summary

* 
**Geometry Preservation:** Achieved pristine structure retention because changes are mathematically locked into isolated intrinsic reflectance layers instead of full-pixel hallucination.


* 
**Performance Speed:** The core physics-based pipeline runs almost instantaneously ($< 0.5$ seconds). Turning on diffusion adds an explicit inference overhead of $25 \text{ to } 40$ seconds depending on hardware parameters.



---

*Department of Computer Science and Engineering, Shiv Nadar University* 

**Course:** Computer Vision CSD454 | **Professor:** Dr. Sumit Shekhar 

---
