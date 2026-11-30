# My Assistant — Universal Android Starter

यह Android Studio/Cloud Build के लिए शुरुआती प्रोजेक्ट है।

## अभी क्या काम करता है
- Android ऐप UI
- हिन्दी (`hi-IN`) और Indian English (`en-IN`) voice recognition
- माइक्रोफ़ोन permission माँगना
- बटन दबाकर सुनना, partial/final speech result दिखाना
- Android की installed Speech Recognition service का उपयोग

## अभी क्या शामिल नहीं है
- “Hey My Assistant” हमेशा सुनने वाला wake word
- स्क्रीन बंद होने पर background listening
- Cloud AI backend
- Offline speech recognition की गारंटी
- कॉल/SMS/अन्य ऐप या सिस्टम सेटिंग्स का नियंत्रण

ये सुविधाएँ अलग-अलग चरणों में, Android permissions और Play Store policies के अनुसार जोड़ी जाएँगी।

## फोन से APK कैसे बनाएँ (GitHub Actions)
1. ZIP को extract करें।
2. GitHub पर नया खाली repository बनाएँ।
3. इस ZIP के अंदर की सभी files repository में upload करें (root में `settings.gradle.kts` दिखना चाहिए)।
4. GitHub repository में **Actions** खोलें।
5. `Build My Assistant APK` workflow चुनकर **Run workflow** दबाएँ। Push करने पर भी build अपने-आप चलेगा।
6. Build पूरा होने पर workflow run खोलें, नीचे **Artifacts** में `MyAssistant-debug-apk` डाउनलोड करें।
7. ZIP artifact खोलें; उसमें `app-debug.apk` मिलेगा। अपने फोन पर install करने के लिए Android की अनुमति माँगी जा सकती है।

## तकनीकी सेटअप
- Minimum Android: API 23 (Android 6.0)
- Compile/Target SDK: 35
- JDK 17, Gradle 8.11.1
- Debug APK केवल testing के लिए है। Play Store release के लिए signed release build, privacy policy, testing और policy review जरूरी हैं।

## जरूरी
Speech recognition उपलब्धता और offline भाषा पैक फोन, Android version और installed recognition provider पर निर्भर करते हैं। यह प्रोजेक्ट अभी tap-to-talk है, always-on assistant नहीं।
