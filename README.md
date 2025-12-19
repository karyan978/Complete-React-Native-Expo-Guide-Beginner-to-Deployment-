🚀 REACT-NATIVE COMPLETE GUIDE (COMMAND + USE)
🧱 PART 1: SYSTEM SETUP (1 BAAR)
1️⃣ Node.js install

👉 https://nodejs.org

🧠 Use: React-Native chalane ke liye base engine

Check:

node -v
npm -v

🟢 PART 2: EXPO PROJECT (EASY WAY)
2️⃣ Expo CLI install
npm install -g expo-cli


🧠 Use:

Fast development

Android / iOS bina Android Studio ke

Check:

expo --version

📁 PART 3: PROJECT CREATE (TEMPLATE KE SAATH)
3️⃣ New project banana
npx create-expo-app myApp
cd myApp

📦 EXPO TEMPLATES (YAAD RAKHNE WALA)
🔹 Blank template
npx create-expo-app myApp --template blank


🧠 Use: Empty project (production ke liye best)

🔹 Blank (TypeScript)
npx create-expo-app myApp --template blank-typescript


🧠 Use: Large project, job/interview friendly

🔹 Tabs navigation
npx create-expo-app myApp --template tabs


🧠 Use: Bottom tab app (Home, Profile, Settings)

🔹 Drawer navigation
npx create-expo-app myApp --template drawer


🧠 Use: Side menu app

▶️ PART 4: PROJECT RUN
npx expo start


Options:

a → Android

w → Web

QR scan → Mobile

Clear cache:

npx expo start -c

🧭 PART 5: NAVIGATION (SCREEN CHANGE)
Install navigation
npx expo install @react-navigation/native
npx expo install react-native-screens react-native-safe-area-context
npx expo install @react-navigation/native-stack


🧠 Use:

Screen change

Login → Home → Profile

📱 PART 6: RESPONSIVE DESIGN (VERY IMPORTANT)
✅ METHOD 1: Dimensions (Basic)
import { Dimensions } from 'react-native';

const width = Dimensions.get('window').width;


🧠 Use: Simple projects

✅ METHOD 2: responsive-screen (BEST)
npm install react-native-responsive-screen

import { widthPercentageToDP as wp } from 'react-native-responsive-screen';

width: wp('80%')


🧠 Use: Har mobile me perfect UI

✅ METHOD 3: responsive-fontsize
npm install react-native-responsive-fontsize

import { RFValue } from 'react-native-responsive-fontsize';

fontSize: RFValue(16)


🧠 Use: Font har screen me same

✅ METHOD 4: Flexbox (DEFAULT)
flex: 1
justifyContent: 'center'


🧠 Use: Layout control

🔐 PART 7: BACKEND USE (ALAG-ALAG)
🔥 BACKEND 1: FIREBASE
Install Firebase
npm install firebase
npx expo install react-native-get-random-values


🧠 Use:

Login / Signup

Database

Fast & free

Add (top of firebase config):

import 'react-native-get-random-values';

🍃 BACKEND 2: MONGODB (API BASED)
npm install axios


🧠 Use:

MongoDB directly nahi

Node.js / Express API se connect

Example:

axios.get('https://api.example.com/users')

🐘 BACKEND 3: LARAVEL (API)
npm install axios


🧠 Use:

Laravel API + React-Native frontend

Token based login

🧪 PART 8: COMMON USE PACKAGES
npm install axios
npm install moment
npm install react-native-vector-icons


🧠 Use: API, Date, Icons

🏗️ PART 9: BUILD (APK / AAB)
Login Expo
npx expo login

Build Android
npx expo prebuild
npx expo run:android

OR EAS BUILD (RECOMMENDED)
npm install -g eas-cli
eas login
eas build -p android


🧠 Use: Play Store ke liye

🚀 PART 10: DEPLOY KE TAREEKE
🔹 1. Expo Go (Testing)
npx expo start

🔹 2. APK file
eas build -p android --profile preview

🔹 3. Play Store
eas build -p android --profile production

🔹 4. Web Deploy
npx expo export:web


Upload → Netlify / Vercel

📂 PART 11: GITHUB README STYLE (COPY PASTE)
# React Native Expo App

## Install
npm install

## Start App
npx expo start -c

## Navigation
npx expo install @react-navigation/native
npx expo install react-native-screens react-native-safe-area-context
npx expo install @react-navigation/native-stack

## Responsive
npm install react-native-responsive-screen
npm install react-native-responsive-fontsize

## Firebase
npm install firebase
npx expo install react-native-get-random-values

## Build APK
eas build -p android
