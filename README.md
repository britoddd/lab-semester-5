# Lab Binus Semester 5 - 2026/2027
This repository is **currently on progress**, containing all codes of Deep Learning  & Speech Recognition Laborartory classes at BINUS University @Kemanggisan (BA01). You can freely use this code for learning or as references for these specific subjects.  :)  

## Getting Started 
This repository is split into two different classes: Deep Learning & Speech Recognition. Each class has different dependencies, so you have to install both of them.

All codes are run with **Python 3.10.9**. Each class folder (`DeepLearning/`, `SpeechRecognition/`) has its own `environment.yml` (for conda) and `requirements.txt` (for pip).

### Option 1: Conda (Recommended)
Run this inside the class folder (`DeepLearning/` or `SpeechRecognition/`):  
`conda env create -f environment.yml`  
This creates the environment (`deep_learning` or `speech_recognition`) with Python 3.10.9 and installs everything from `requirements.txt`.

### Option 2: Pip
Install **Python 3.10.9** manually from:  
https://www.python.org/downloads/release/python-3109/  
Then run this inside the class folder (`DeepLearning/` or `SpeechRecognition/`):  
`pip install -r requirements.txt`

## Deep Learning Setup
It's highly recommended to create environment with the same version as listed below. If you used newer version of Python, the Tensorflow can't natively use the GPU Acceleration, which run slower because only be able to utilize CPU. Different version also can lead to error when compiling the program because some syntaxes are different between versions. All mandatory libraries has been listed below:
```
gymnasium==0.28.1
ipykernel==6.19.2
ipython==8.39.0
matplotlib==3.7.1
numpy==1.23.1
pandas==2.0.3
seaborn==0.12.2
scikit-learn==1.3.0
tensorflow==2.10.0
tensorflow-datasets==1.2.0
transformers==4.29.2
```

> **Extra note**: Tensorflow GPU acceleration only works on CUDA version 11.2, which is older version. This current setup doesn't work with newer version of NVIDIA GPU

## Speech Recognition Setup
All mandatory libraries has been listed below:
```
gtts==2.5.4
ipykernel==7.3.0
ipython==8.37.0
librosa==0.11.0
matplotlib==3.10.9
numpy==2.2.6
pydub==0.25.1
scikit-learn==1.7.2
scipy==1.15.2
soundfile==0.14.0
tensorflow==2.22.0
torch==2.13.0
torchaudio==2.11.0
transformers==4.57.6
```

> **Extra note**: `transformers` must stay below version 5, because `Wav2Vec2Tokenizer` (used in session 9) has been removed in version 5.

## Direct Clone This Repository
If you want to download all the codes into your own local devices, you can run git with this command inside your  machine:   
`git clone https://github.com/britoddd/lab-semester-5.git`

## Contributor
**@britoddd** (Brian Nicholas)