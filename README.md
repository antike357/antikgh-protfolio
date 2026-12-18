# Antike Ghosh Portfolio

```
antike-portfolio/
├── index.html          Home
├── portfolio.html      Full portfolio (filters + preview modal)
├── css/style.css
├── js/projects.js      <-- ALL project data (shared by Home + Portfolio)
├── js/main.js          nav, social links (LINKS), animations, cards, filters, modal
└── assets/images/      antike-about.png
└── assets/images/projects/social-media/{mahalaya, english-poster, excel-poster, food-poster, sell-poster, product-poster}/
```

## Add a project (js/projects.js)
1. Put your image in `assets/images/projects/` (e.g. `my-work.jpg`).
2. Add an object to `PROJECTS`:
   `{id:11,title:"Your Title",category:"Banner Design",image:"assets/images/projects/my-work.jpg",description:"Short text",featured:false}`
3. `id` must be unique. `category` must match one of the names in `CATEGORIES` (same file).
4. `featured:true` shows it on the Home page - keep exactly 4 featured.
The Portfolio page, filters and preview modal update automatically. Missing images show their file path as a placeholder.
To add a new category, add its name to `CATEGORIES`.

## Links
Edit the `LINKS` object at the top of `js/main.js`.

## Run / publish
VS Code Live Server: right-click `index.html` > Open with Live Server.
GitHub Pages: push the folder, then Settings > Pages > Deploy from branch (main / root).

## Social Media folders
On the Portfolio page, "Social Media Design" (and "All Projects") show FOLDER cards first: Mahalaya, English Poster, Excel Poster, Food Poster, Sell Poster, Product Poster.
Clicking a folder opens its designs, with a "BACK TO FOLDERS" button. Folder names live in `SUBCATEGORIES` in `js/projects.js`.
To add a poster: put the image in `assets/images/projects/social-media/<folder>/` and add
`{id:16,title:"...",category:"Social Media Design",subcategory:"Food Poster",image:"assets/images/projects/social-media/food-poster/food-01.jpg",description:"...",featured:false}`.
New folder: add its name to `SUBCATEGORIES`, create the directory, and use the same name as `subcategory`.

## Other categories
Categories without folders keep their images in `assets/images/projects/<category>/` (e.g. `business-card/`, `youtube-thumbnail/`).
For wide or tall images add `ratio:"16/9"` (width/height) to the project so the card shows the whole design without cropping.
