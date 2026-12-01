# XAU Journal: apna khud ka app

## Raasta 1: Apni website par host karo (sabse aasan, free)
1. `www` folder ko Netlify Drop (app.netlify.com/drop) par drag-drop karo, ya GitHub Pages / Vercel par daalo.
2. Tumhe apna link mil jayega. Phone Chrome me kholo, ⋮ > Install app.
3. Ye link tumhara apna hai, kisi aur account par depend nahi.

## Raasta 2: Asli APK (Android Studio se)
Computer me Node.js aur Android Studio install hona chahiye.
```
npm install
npx cap add android
npx cap sync
npx cap open android
```
Android Studio khulne par: Build > Build APK(s). APK phone me bhejke install karo.
Icon badalna ho to `www/icon-512.png` replace karo.

## Data
Trades phone ke andar (IndexedDB) save hote hain. App ke andar Export backup se JSON backup lete raho.
