# Shree Ram Paper Plates & Glasses

सादा वेबसाइट (index.html) जो GitHub Pages पर चलती है। फोटो और वीडियो `media/` फोल्डर में रहते हैं और सूची `media.json` में।

## GitHub Pages पर डालना
1. github.com पर नई **Public** रिपॉजिटरी बनाएँ (जैसे `shreeram`)।
2. इस ज़िप की सारी फाइलें (`index.html`, `media.json`, `media/`, `.nojekyll`, `README.md`) रिपॉजिटरी में अपलोड करें (Add file → Upload files → Commit changes)।
3. Settings → Pages → Source: **Deploy from a branch** → Branch: **main** और folder **/ (root)** → Save।
4. 1–2 मिनट बाद साइट `https://USERNAME.github.io/REPO/` पर खुलेगी।

## फोटो / वीडियो जोड़ना (बिना कोड)
1. **Token बनाएँ (एक बार):** GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token। Repository access: **Only select repositories** → अपनी रिपॉजिटरी। Permissions → Repository permissions → **Contents: Read and write**। Token कॉपी कर लें।
2. साइट खोलें: `https://USERNAME.github.io/REPO/#admin`
3. नीचे "➕ फोटो / वीडियो जोड़ें" दबाएँ, token और repo (`username/repo`) भरें, नाम लिखें, फाइल चुनें, "जोड़ें" दबाएँ।
4. फाइल सीधे रिपॉजिटरी में commit होती है। GitHub Pages को 1–2 मिनट लगते हैं, फिर पेज रिफ्रेश करें।

## ज़रूरी बातें
- Token किसी को न दें और कोड या रिपॉजिटरी में कभी न लिखें। "याद रखें" सिर्फ अपने फोन/कंप्यूटर पर टिक करें।
- `#admin` वाला पेज ग्राहक को नहीं दिखता, और बिना token के कोई कुछ बदल नहीं सकता।
- वीडियो MP4 (H.264) में और 25 MB तक रखें। फोटो अपने आप 1600 px तक छोटी हो जाती है।
- रिपॉजिटरी Public है, तो डाली गई हर फोटो/वीडियो सबको दिख सकती है।
- ऑर्डर और ग्रुप बटन सीधे WhatsApp खोलते हैं। नंबर, पता या टेक्स्ट बदलना हो तो `index.html` खोलकर बदलें।
