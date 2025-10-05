# MkulimaGuard: On-Device Crop Pest Detection and Management App for West African Farmers.

## 🌍 Overview

Crop pests remain one of the biggest challenges facing small-scale farmers in West Africa, causing significant yield losses and threatening food security. Many farmers lack access to reliable pest identification tools or internet connectivity needed for online solutions.  

**MkulimaGuard** is an Android mobile app designed to assist farmers in detecting and managing crop pests directly from their smartphones. The app uses an **on-device fine-tuned MobileNet model** for image recognition, providing **localized pest control advice** — even in **offline environments**.  

### 🧰 Technologies Used
- **React Native / Kotlin** for mobile development  
- **TensorFlow Lite / MobileNet** for on-device image recognition  
- **Local LLM** for generating natural-language pest control advice  
- **SQLite / AsyncStorage** for local data management  

---

## 🚜 Features

- 📸 **Real-time pest detection** using the device camera  
- 🧠 **On-device MobileNet model** (no internet required)  
- 🌐 **Localized pest information** and control methods  
- 💬 **Multilingual support** — English, Hausa, Yoruba, French  
- ☀️ **Lightweight design** optimized for low-end Android devices  
- 🔋 **Low power and data usage** to suit rural connectivity conditions  

---

## 🧠 Model

The MobileNet model was **fine-tuned** on a curated pest image dataset to recognize common crop pests found across West Africa.

### 🔍 Dataset
- **Source:** [PlantVillage](https://plantvillage.psu.edu/) and locally collected pest datasets  
- **Classes:** Fall Armyworm, Aphids, Stem Borers, Whiteflies, and others  
- **Format:** 224×224 pixel RGB images  

### 📊 Performance
- Model size: ~14 MB (TensorFlow Lite)  
- Accuracy: 92% on validation set  
- Latency: < 300ms per inference on mid-range Android devices  

### 🧩 Conversion
The trained TensorFlow model was converted to **TensorFlow Lite (.tflite)** for mobile inference and integrated into the Android app for **offline pest detection**.

👉 See the full fine-tuning process in the [`Pest Detector — Fine‑tune MobileNetV3 on Your Pest Images`](https://colab.research.google.com/drive/1nTx7fzAN0EutR888SYQc_vFWS_J2sX-k) file.  


# Runing the Android App Locally 👋

This is an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

## Get started

1. Install dependencies

   ```bash
   npm install
   ```

2. Start the app

   ```bash
   npx expo start
   ```

In the output, you'll find options to open the app in a

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

You can start developing by editing the files inside the **app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).

## Get a fresh project

When you're ready, run:

```bash
npm run reset-project
```

This command will move the starter code to the **app-example** directory and create a blank **app** directory where you can start developing.

## Learn more

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.

## Join the community

Join our community of developers creating universal apps.

- [Expo on GitHub](https://github.com/expo/expo): View our open source platform and contribute.
- [Discord community](https://chat.expo.dev): Chat with Expo users and ask questions.
