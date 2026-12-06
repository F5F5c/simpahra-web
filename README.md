# SimPahra वेब पेज (चरण 2ग + 3क)

अपने खाते से लॉगिन करके फ़ोन की आख़िरी सेव की गई लोकेशन देखने का सादा पेज।

## फ़ाइलें
- `index.html`: पूरा पेज (लॉगिन, सूची, नक्शा)
- `firebase-config.js`: Firebase वेब ऐप की जानकारी (गुप्त पासवर्ड नहीं; सुरक्षा Firestore नियमों और लॉगिन से है)

## चालू करना
1. Firebase → Project settings → Add app → Web → config कॉपी करके `firebase-config.js` में भरें।
2. Firebase → Authentication → Settings → Authorized domains → अपनी साइट का पता जोड़ें (जैसे `f5f5c.github.io`)।
3. इन फ़ाइलों को GitHub के अलग **public** repo `simpahra-web` में डालें और Settings → Pages से चालू करें।

## नोट
- पेज सिर्फ़ `users/{आपका uid}/devices` और `events` पढ़ता है। नियम किसी और का डेटा पढ़ने नहीं देते।
- कोई विज्ञापन, ट्रैकिंग या analytics नहीं।
- नक्शा OpenStreetMap से दिखता है और "Google Maps में खोलें" बटन अलग टैब में खुलता है।
