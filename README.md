# 🌱 Kisan AI — Offline-First Agriculture Chatbot (Flutter + FastAPI + DHT11 + OpenWeatherMap)

Is ZIP bundle mein aapko complete **Offline + Online Hybrid Agriculture Chatbot** project milta hai:

```text
kisan_ai_chatbot/
├── backend/                  # Python FastAPI Backend (DHT11 API, OpenWeatherMap, Math Weather, Chatbot, ML)
├── flutter_app/              # Complete Flutter App (Offline Chatbot + TFLite Scan + Live Sensor Dashboard + Cache)
├── esp32_dht11/              # ESP32 & NodeMCU ESP8266 DHT11 Firmware (Offline Hotspot + Online Sync)
├── ml_training/              # MobileNetV2 Crop Disease Training + Quantized TFLite (~5 MB) Export Script
└── README.md                 # Ye setup guide
```

---

## ✨ Key Features

1. **DHT11 Live Temperature & Humidity:**
   - **Offline Mode:** ESP32/NodeMCU apna Wi-Fi Hotspot (`KisanSensor_WiFi`) banata hai → Flutter seedha `http://192.168.4.1/data` se live reading padhta hai (bina internet!).
   - **Online Mode:** ESP32 har 15 second mein FastAPI backend (`/sensor-data`) par reading bhejta hai.
   - **Built-in Simulator:** Hardware lagane se pehle app ke **Settings (⚙️)** mein sliders se DHT11 values test kar sakte hain.
2. **100% Offline Mathematical Weather Formulas (`weather_math.dart` & `weather_math.py`):**
   - **Heat Index** (Feels Like Temp — NOAA Rothfusz equation)
   - **Dew Point** (Subah patton par os/kohra — Magnus-Tetens formula)
   - **VPD (Vapor Pressure Deficit)** — Fasal ke heat stress aur irrigation ke liye
   - **Fungal Disease Risk** (Low / Moderate / High) + **Pesticide Spray Safety Check**
3. **OpenWeatherMap + Offline 5-Day Forecast Cache:**
   - Jab bhi internet on ho, upar **🔄 Sync** dabane par OpenWeatherMap ka current weather + 5-day rain forecast phone mein save ho jata hai aur baad mein offline bhi chalta hai.
4. **Crop Disease Detection + Pesticide Database:**
   - 15+ major Indian crop diseases (Tomato, Potato, Rice, Wheat, Corn, Cotton, Chilli, Powdery Mildew) offline JSON DB mein included hain.
   - Offline `.tflite` ML inference ready hai (MobileNetV2 ~5 MB). Jab tak `.tflite` file add nahi karte, app automatic Demo Scan + Online Backend fallback par chalta hai.

---

## 🚀 Step 1: Python FastAPI Backend Run Karein

```bash
cd backend
python -m venv venv

# Windows:
venv\Scripts\activate
# Mac / Linux:
source venv/bin/activate

pip install -r requirements.txt
```

`.env.example` ko copy karke `.env` banayein aur apni **OpenWeatherMap API Key** dalen (free milti hai [openweathermap.org](https://openweathermap.org/api) par):

```env
OPENWEATHER_API_KEY=your_openweathermap_key
GEMINI_API_KEY=                # Optional (blank chhoda to bhi smart built-in engine chalega!)
DEFAULT_CITY=Pune
```

Server start karein:
```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Test karne ke liye browser mein kholein: `http://localhost:8000/docs`

---

## 📱 Step 2: Flutter App Run Karein

1. Naya Flutter project banayein (taaki Android/iOS build folders auto-generate ho jayein):
   ```bash
   flutter create kisan_ai_app
   cd kisan_ai_app
   ```
2. Is bundle ke `flutter_app/` folder se ye cheezein copy karke `kisan_ai_app/` mein replace kar dein:
   - `pubspec.yaml`
   - `lib/` (pura folder)
   - `assets/` (pura folder)
3. Permissions add karein:
   - `flutter_app/android_permissions_snippet.xml` ka code `android/app/src/main/AndroidManifest.xml` mein paste karein (`android:usesCleartextTraffic="true"` bhi `<application>` tag mein lagayein).
   - `flutter_app/ios_permissions_snippet.plist` ka code `ios/Runner/Info.plist` mein paste karein.
4. Packages install karke app run karein:
   ```bash
   flutter pub get
   flutter run
   ```
5. App khulne par upar **⚙️ Settings** mein:
   - Android Emulator ke liye Backend URL: `http://10.0.2.2:8000`
   - Real Phone (same Wi-Fi) ke liye Backend URL: `http://<APNE_PC_KA_LOCAL_IP>:8000`
   - Ya **Force Offline Mode** ON karke bina backend/internet ke bhi test karein!

---

## 🔌 Step 3: ESP32 / NodeMCU + DHT11 Setup

| DHT11 Pin | ESP32 Pin | NodeMCU (ESP8266) Pin |
| :--- | :--- | :--- |
| VCC (+) | 3.3V | 3V3 |
| GND (-) | GND | GND |
| DATA | GPIO 4 | D4 |

1. Arduino IDE mein **`DHT sensor library` (by Adafruit)** install karein.
2. `esp32_dht11/esp32_dht11_hybrid.ino` (ya `nodemcu_esp8266_dht11.ino`) open karein, apna Wi-Fi aur Backend IP update karein, aur board par upload karein.
3. **Offline khet mein use karne ke liye:** Phone ka Wi-Fi `KisanSensor_WiFi` (password: `12345678`) se connect karein → Flutter app seedha `http://192.168.4.1/data` se live DHT11 readings utha lega!

---

## 🧠 Step 4: Apna Real Crop Disease ML Model Add Karein (Optional)

- `ml_training/train_plant_disease_model.py` ko Google Colab par chalayein (instructions `ml_training/README_ML.md` mein hain).
- Generated `plant_disease_model.tflite` (~5 MB) ko `flutter_app/assets/models/` mein paste karein.
- Generated `plant_disease_model.h5` ko `backend/models/` mein paste karein.
- Total APK size: **~38–50 MB**.
