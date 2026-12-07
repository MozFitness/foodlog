FOOD LOG - put it on your phone as an app

1. Create a free GitHub account (github.com) and a new PUBLIC repository, e.g. "foodlog".
   (Your food entries are never uploaded; they stay on your phone. Only these app files are public.)
2. Upload all files from this folder (index.html, manifest.json, sw.js, icon-192.png, icon-512.png).
3. In the repo go to Settings > Pages, set Source to "Deploy from a branch", branch "main", folder "/ (root)", Save.
4. After a minute your app is at https://YOURNAME.github.io/foodlog/
5. Open that link on your phone:
   - iPhone: Safari > Share > Add to Home Screen
   - Android: Chrome > menu > Install app / Add to Home screen
6. Open the app, tap "Label scanning setup", paste an Anthropic API key (console.anthropic.com), and Save.
   Set a spend limit on the key. The key stays on your phone only.

Notes
- Logging works offline. Scanning needs internet.
- Don't share a build with your key in it; the key is typed into the app, never saved in these files.
- Each browser/home-screen install keeps its own log.
