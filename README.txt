1. Create a Google Drive folder and share it with Anyone with the link (Viewer). Upload songs.json and all nine MP4 files directly into it. Verify downloads are allowed.
2. In Google Cloud Console enable Google Drive API and create an API key. Restrict the key to Google Drive API and HTTP referrers https://shadizebian.github.io/* (or your actual hosting origin). Never use an unrestricted key.
3. Copy the folder ID from its URL into config.js, and paste the restricted API key there.
4. Upload index.html and config.js to the root of the GitHub Pages repository. songs.json belongs in Drive, not GitHub. Open the published site, not a local file.
5. Test each song on your tablet. Drive quotas, permissions and unsupported codecs can still prevent playback. The API key is visible in browser code.
