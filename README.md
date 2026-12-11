# QR Menu app (customer menu + owner dashboard)

Files:
- index.html: customer page (QR scan karke khulta hai: index.html?table=5)
- owner.html: owner login, orders, menu edit, QR banana
- firebase-config.js: apna Firebase config yahan paste karo
- firestore.rules: database ke security rules
- style.css: design

## Setup (free, ~20 minute)

1. https://console.firebase.google.com pe jao, "Add project" karo.
2. Build > Firestore Database > Create database (production mode).
3. Build > Authentication > Get started > Email/Password on karo. Phir Users tab mein
   "Add user" se owner ka email + password banao.
4. Project settings > "Your apps" > Web (</>) app add karo. Jo config dikhe, usse
   firebase-config.js mein paste karo. RESTAURANT_NAME bhi badlo.
5. firestore.rules kholo, "owner@example.com" ki jagah apna owner email likho.
   Firestore > Rules tab mein poora paste karo aur Publish karo.

## Local test

Seedha file kholne se kaam nahi karega (modules). Folder mein ye chalao:

    python3 -m http.server 8000

Phir browser mein http://localhost:8000/owner.html kholo.

## Website pe daalna (hosting)

Sabse aasan (koi code nahi):
- Netlify Drop: https://app.netlify.com/drop pe poora qr-menu folder drag-drop karo. Link mil jayega.
- Ya Cloudflare Pages / GitHub Pages (free).

Firebase Hosting bhi chalega (npm i -g firebase-tools, firebase init hosting, firebase deploy).

Hosting ke baad ZARURI: Firebase Console > Authentication > Settings > Authorized domains mein
apni website ka domain add karo (jaise yourname.netlify.app). Nahi karoge to owner login nahi chalega.

## Use kaise karein

1. owner.html pe login karo.
2. Menu tab mein items add karo.
3. QR codes tab mein table count daalo, QR banao, print karke table pe chipka do.
4. Orders tab mein "Alert on karo" dabao aur ye tab khula rakho. Naya order aate hi awaaz + notification.

## Dhyan do

- Alert tabhi aayega jab owner.html wali tab khuli ho (laptop ya phone pe). Tab band hone pe push
  notification ke liye Firebase Cloud Messaging alag se lagana padega.
- Koi bhi QR page khol ke fake order bhej sakta hai. Chhote restaurant ke liye theek hai; baad mein
  Firebase App Check ya table-wise code add kar sakte ho.
- Payment is app mein nahi hai. Order bhejne ke baad payment counter pe hoti hai.
