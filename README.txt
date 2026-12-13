MY CLOSET — SETUP GUIDE

WHAT'S INCLUDED
- index.html: app structure
- styles.css: Pinterest-inspired styling
- app.js: wardrobe, outfit suggestions, saved looks, planner, weather and backup logic
- manifest.webmanifest + sw.js + icon.svg: installable web app support

PUBLISH FOR FREE WITH GITHUB PAGES
1. Sign in at https://github.com and create a new PUBLIC repository named my-closet.
2. Choose Add file > Upload files.
3. Upload every file in this folder (not the ZIP itself).
4. Commit the files to the main branch.
5. Open repository Settings > Pages.
6. Under Build and deployment, choose Deploy from a branch.
7. Choose Branch: main and Folder: /(root), then Save.
8. Wait for the Pages deployment to finish. Your address will be:
   https://YOUR-GITHUB-USERNAME.github.io/my-closet/
9. Open that address in Safari on your iPhone.
10. Tap Share > Add to Home Screen > Add.

IMPORTANT IPHONE NOTES
- Open the published HTTPS website in Safari for installation and service-worker support.
- Add a few test items, then use the ↥ backup button regularly. Save the JSON backup somewhere safe (e.g. Files/iCloud Drive).
- Data and clothing photos are stored in this browser on this iPhone using IndexedDB. Clearing Safari website data can erase them. Backups are important.
- This starter version does not sync to other devices.
- The weather feature requests permission to use approximate device location and calls the free Open-Meteo forecast endpoint. It only runs when you request it from the Stylist screen (weather control can be added to the app).
- Outfit suggestions are rule-based and run locally; they are not ChatGPT-generated.
- The Look Preview is a collage of your actual item photos, not a photorealistic virtual try-on.
- No paid API keys are required.

HOW TO USE
1. Closet > Add piece > choose a photo and fill in the details.
2. Stylist > choose occasion and mood > Suggest outfits > Save a look.
3. Planner > choose a saved outfit for each day.
4. Saved > browse favourites and all saved outfits.
5. Look Preview > select wardrobe pieces to make a collage.
6. Tap the top-right backup icon to download a JSON backup.
