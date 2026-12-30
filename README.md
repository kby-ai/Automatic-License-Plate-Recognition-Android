<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# Automatic License Plate Recognition (ALPR/ANPR) SDK for Android

This repository contains a demo app for the KBY-AI automatic license plate recognition (ALPR/ANPR) SDK for Android. The SDK uses deep learning to detect license plates and read the plate numbers in real time.

Use it to add license plate recognition (LPR) to parking, access control, and vehicle management apps on Android.

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/u/kbyai)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

### License Plate Recognition SDK Repositories

  | No.      | Repository | SDK Details | Status |
  |------------------|------------------|------------------|------------------|
  | 1        | [LPR - Linux](https://github.com/kby-ai/Automatic-License-Plate-Recognition-Docker)    | License Plate Recognition Linux SDK | Available |
  | 2        | [LPR - Docker](https://hub.docker.com/r/kbyai/license-plate-recognition)    | License Plate Recognition Docker Image | Available |
  | 3        | [LPR - Flutter](https://github.com/kby-ai/Automatic-License-Plate-Recognition-Flutter)    | License Plate Recognition Flutter SDK | Available |
  | 4        | [LPR - C#](https://github.com/kby-ai/Automatic-License-Plate-Recognition-CSharp-.NET)    | License Plate Recognition C# SDK | Available |
  | ➡️        | <b>[LPR - Android](https://github.com/kby-ai/Automatic-License-Plate-Recognition-Android)</b>    | <b>License Plate Recognition Android SDK</b> | <b>Available</b> |
  | 6        | [LPR - iOS](https://github.com/kby-ai/Automatic-License-Plate-Recognition-iOS)    | License Plate Recognition iOS SDK | Available |

> Explore more KBY-AI SDKs in the [KBY-AI product catalog](https://github.com/kby-ai/Product).

### Google Play

<a href="https://play.google.com/store/apps/details?id=com.kbyai.alpr_flutter" target="_blank">
  <img alt="Get it on Google Play" src="https://user-images.githubusercontent.com/125717930/230804673-17c99e7d-6a21-4a64-8b9e-a465142da148.png" height=80/>
</a>

## Screenshots

<p float="left">
  <img alt="Android license plate recognition screenshot 1" src="https://github.com/user-attachments/assets/d19998a8-9b94-47dd-86f5-a206e430d4cf" width=200/>
  <img alt="Android license plate recognition screenshot 2" src="https://github.com/user-attachments/assets/34be1181-fe83-4be0-b955-7c174961410b" width=200/>
  <img alt="Android license plate recognition screenshot 3" src="https://github.com/user-attachments/assets/4d17e31e-d1e0-492a-98bd-c34ed68c3a6a" width=200/>
</p>

<p float="left">
  <img alt="Android license plate recognition screenshot 4" src="https://github.com/user-attachments/assets/dc819a46-cdc7-4459-aca1-f94da8e1a14e" width=200/>
  <img alt="Android license plate recognition screenshot 5" src="https://github.com/user-attachments/assets/84f89d18-9c34-465e-a855-8c2b4467ce69" width=200/>
  <img alt="Android license plate recognition screenshot 6" src="https://github.com/user-attachments/assets/23645cc7-2f79-4deb-becd-2d88cb32c983" width=200/>
</p>

## Performance Video

Watch the [demo video on YouTube](https://www.youtube.com/watch?v=sLBYxgMdXlA) to see it in action.

[![Android license plate recognition demo video](https://img.youtube.com/vi/sLBYxgMdXlA/0.jpg)](https://www.youtube.com/watch?v=sLBYxgMdXlA)

## SDK License

This code shows how to activate the SDK with your license key:

https://github.com/kby-ai/Automatic-License-Plate-Recognition-Android/blob/059b471d20d3392880ace352770f2fd4d43ff515/app/src/main/java/com/kbyai/alpr/MainActivity.kt#L42-L49

To request a license, contact the KBY-AI team:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## About SDK

### 1. Setup

#### 1.1 Setting Up ALPR SDK

  > Android
  - Copy the SDK (`libttvalpr` folder) to the root folder of your Android project.
  - Add the SDK to your project in `settings.gradle`.
  ```bash
  include ':libttvalpr'
  ```

#### 1.2 Add the Dependency to `build.gradle`

  ```bash
    implementation project(path: ':libttvalpr')
  ```

### 2. API Usage

  - Activate the SDK by calling the `setActivation` method:
  ```kotlin
    var ret = AlprSdk.setActivation("xxx...")
  ```
  - Extract plates using the `extractPlates` method:
  ```kotlin
   val alprResult: AlprResult = AlprSdk.process(
        SDK_IMAGE_TYPE.ULTALPR_SDK_IMAGE_TYPE_RGBA32,
        nativeBuffer, width.toLong(), height.toLong()
   )
   val plates = AlprUtils.extractPlates(alprResult);
  ```
