# ফাস্ট মেসেজ (Firebase)

## ১. Firebase
1. console.firebase.google.com-এ প্রজেক্ট খুলুন (নতুন প্রজেক্ট ভালো, বাজার অ্যাপের ডেটার সাথে মিশবে না)।
2. Authentication > Sign-in method > Email/Password চালু করুন।
3. Realtime Database তৈরি করুন (locked mode)।
4. Realtime Database > Rules-এ `database.rules.json`-এর পুরো লেখা বসিয়ে Publish করুন।
5. Project settings > Your apps > Web (</>) থেকে config নিয়ে `firebase-config.js`-এ বসান।
   `databaseURL` না দেখালে Realtime Database পেজের উপরের লিংকটি বসান।

## ২. GitHub
নতুন রিপোজিটরি খুলে সব ফাইল আপলোড করুন (index.html রিপোর একদম উপরে থাকবে)।

## ৩. Render
New > Static Site > রিপো বাছুন।
Build Command: খালি। Publish Directory: `.`

service account key বা কোনো পাসওয়ার্ড রিপোতে রাখবেন না।
