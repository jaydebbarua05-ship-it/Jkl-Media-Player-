LT MEDIA PLAYER - पूरा Android प्रोजेक्ट

इस ZIP में Android प्रोजेक्ट, आपका index.html, ऐप आइकन और GitHub Actions workflow शामिल हैं।

GitHub में अपलोड:
1. ZIP को Extract करें।
2. Extract हुए LT-Media-Player फोल्डर के अंदर की सभी फाइलें/फोल्डर अपने GitHub repository के root में अपलोड करें।
3. सुनिश्चित करें कि .github/workflows/main.yml भी अपलोड हो।
4. app/src/main/assets/index.html में आपका HTML मौजूद है।
5. GitHub के Actions टैब में "LT Media Player APK" workflow खोलें।
6. Run workflow दबाएँ या main branch पर push करें।
7. सफल build के बाद LT-Media-Player-APK artifact डाउनलोड करें।

ऐप विवरण:
- App name: LT Media Player
- Package: com.lt.mediaplayer
- Minimum Android: 6.0 (API 23)
- Build: Debug APK

नोट:
- यह प्रोजेक्ट ऑनलाइन GitHub Actions पर Android SDK और Gradle सेट करके APK बनाता है।
- ऐप का फाइल चुनने वाला बटन Android file picker खोलता है।
- वीडियो fullscreen/landscape के लिए Native WebChromeClient और JavaScript bridge जोड़ा गया है।
