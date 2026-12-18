A Game for Sudhanshu & Riya — Created by Sudhanshu Kunwar
=========================================================

How to enable Direct YouTube Video Search (Free, 2 minutes):
1. Go to https://console.cloud.google.com/ -> Create a project -> "APIs & Services" -> "Library" -> enable "YouTube Data API v3".
2. Go to "APIs & Services" -> "Credentials" -> "+ CREATE CREDENTIALS" -> "API key".
3. Click the key -> under "Website restrictions", add: https://fungamexandzero.netlify.app/*
4. Either:
   - Paste the key inside the game by tapping "⚙️ YT API Key" in the music box, OR
   - Paste it into `const DEFAULT_YT_API_KEY = 'YOUR_KEY_HERE';` in index.html so it works automatically for both you and Riya!

How to publish on GitHub + Netlify:
1. Extract BOTH index.html AND _headers into your x-and-zero-sudhanshu-riya folder.
2. Run:
   git add .
   git commit -m "Add direct YouTube video search"
   git push
