# Photo to Google Drive: setup (about 20 minutes, free, no IT needed)

You take a photo, optionally read the handwriting into text, and tap one button. The photo and a Word note save to fixed folders in your Google Drive. Use a personal Google account.

## 1. Create a Google sign-in ID (once)
1. Go to https://console.cloud.google.com and sign in. Create a new project named Photo to Drive.
2. APIs & Services > Library > search "Google Drive API" > Enable.
3. APIs & Services > OAuth consent screen (also called Google Auth Platform):
   - User type: External. App name: Photo to Drive. Add your email as support and contact email.
   - Audience / Publishing status: leave it on **Testing**. Under Test users, **add your own Gmail address**.
   - Data access / Scopes: add `.../auth/drive.file` (the app can then only see files it creates).
4. Credentials > Create credentials > OAuth client ID > Application type **Web application**.
   - Authorized JavaScript origins: your hosted address with no path and no trailing slash, for example `https://yourname.github.io`.
   - You do not need a redirect URI.
5. Copy the **Client ID** and paste it into `config.js`.

## 2. Host the files over HTTPS (free)
GitHub Pages: create a free GitHub account and a new public repository, upload all the files in this folder, then Settings > Pages > Deploy from branch > main > Save. Your address will be `https://yourname.github.io/reponame/`. The origin you put in step 1.4 is only `https://yourname.github.io`.
If you did step 1 before knowing the address, go back to Credentials and add it.

## 3. Install on the phone
- iPhone: open the address in Safari > Share > Add to Home Screen.
- Android: open it in Chrome > menu > Install app.

## 4. First use
- Tap **Connect Google Drive**. Google shows "Google hasn't verified this app". That is normal for your own app: tap Advanced, then continue, and allow access.
- Tap **Take photo**, then **Save to Google Drive**. Folders are created in My Drive: "Camera Uploads" for photos and "Handwritten Notes" for Word notes. Change the names in `config.js`.

## Handwriting to Word (optional)
Get a free key at https://aistudio.google.com/apikey. Tap **Read handwriting**; the app asks for the key once and keeps it only on your phone (tap **Key** to change it). Fix any text, then save. Unclear words show as [?].

## Good to know
- The Google sign-in lasts about an hour. After that, tapping Save opens a short Google popup; tap through it.
- The app can only see folders and files it created itself, so it makes its own folders. It cannot save into a folder you made by hand. Move files afterwards inside Drive if you like.
- Photos are sent to Google's Gemini service for reading. Check your organisation's rules before using this for work material.
