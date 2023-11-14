```javascript
1 // Import the functions you need from the SDKs you need
2 import { initializeApp } from "firebase/app";
3 import { getFirestore } from "firebase/firestore";
4
5 // Your web app's Firebase configuration
6 const firebaseConfig = {
7  apiKey: "AIzaSyB4NPJVCCgY4TfLmp4jhFTDuw0H6N1xHPQ",
8  authDomain: "react-recipe-5777d.firebaseapp.com",
9  projectId: "react-recipe-5777d",
10  storageBucket: "react-recipe-5777d.appspot.com",
11  messagingSenderId: "540463412018",
12  appId: "1:540463412018:web:9270ab18aeccbf62815d2b"
13 };
14
15 // Initialize Firebase
16 const app = initializeApp(firebaseConfig);
17
18 const db = getFirestore(app)
19
20 export { db }
```