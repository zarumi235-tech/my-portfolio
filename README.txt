ZELMIE B. CANETE — CREATIVE PORTFOLIO
=====================================

A responsive one-page portfolio built with semantic HTML5 and one external CSS file.
No frameworks, no build step, no JavaScript required.

Files
-----
index.html                  Main page and all content
styles.css                  All site styling, animation, and responsive layout
favicon.svg                 Small site icon
README.txt                  This file
assets/                     Images, video, and project media

Already filled in
-----------------
- Name: Zelmie B. Canete
- Program: BSEMC 2B
- School: State University of Northern Negros
- Location: Negros, Philippines
- Portfolio sections: Home, About, Skills & Tools, Projects, Creative Works, Contact
- Project entries based on the uploaded work:
  * Duday Episode 1 (2D animation video + poster)
  * BabyZoo (Figma mobile prototype)
  * What's Up? / Ga Ano Kamo? (six-panel storyboard)
  * Plate Stack (CSS illustration stands in for the coding exercise)
  * Walk Cycle (3D motion study)
- Creative works: Zen Bird typography, Ember character design, Cherry pastel study,
  and the Zelmie typography self-portrait

Edit before submitting
----------------------
1. OPEN index.html and search for "EDIT:".
   Replace:
   - your.email@example.com
   - https://github.com/yourusername
   - https://www.linkedin.com/in/yourusername
   - https://www.instagram.com/yourusername
   Also update the visible handles beside each social link.

   While they are unfilled, these values show up on the page in coral with a
   dashed underline, plus a dashed "DRAFT DETAILS" box at the top of the contact
   section. When you are done editing:
   - delete the <div class="placeholder-note"> ... </div> block;
   - remove every class="is-placeholder" attribute (four in total);
   - optionally delete the "Editable placeholders" block near the bottom of
     styles.css, which styles those markers.

2. Check the project descriptions. They are written from the uploaded work and are
   deliberately general. Make them more specific if you have final project titles,
   dates, class names, or process notes.

3. The Plate Stack card is drawn with CSS as a starter stand-in. If you have a real
   screenshot of your Plate Stack project, replace the <div class="project-media
   project-media-plates"> block in index.html with an <img> in the same position.
   Keep the 16:10 aspect ratio for the cleanest result.

4. The animation video is 7 MB. GitHub Pages can serve it as-is. If you want a faster
   load, compress it to a smaller MP4 and keep the same file name:
   assets/project-duday-episode-1.mp4
   A compressed version can use a poster image: assets/project-duday-poster.jpg

5. Optional: add a real portrait, replace the character art in the hero, or change
   the coloured gallery backgrounds to suit your final artwork.

6. Open all social/contact links in a browser and make sure they go to the right place.

Publish with GitHub Pages
-------------------------
1. Create a GitHub account if you do not have one.
2. Create a new public repository. You can name it anything, for example:
   zelmie-portfolio
3. Upload these items to the repository root:
   index.html, styles.css, favicon.svg, README.txt, and the assets folder.
   Keep the folder name "assets" and keep every file name lowercase.
4. In the repository, go to Settings > Pages.
5. Under "Build and deployment", choose:
   Source: Deploy from a branch
   Branch: main
   Folder: / (root)
6. Click Save and wait a minute or two.
7. Your site will appear at:
   https://YOUR-USERNAME.github.io/REPOSITORY-NAME/
   If the repository is named YOUR-USERNAME.github.io, the site is:
   https://YOUR-USERNAME.github.io/

Run locally
-----------
Open index.html directly in a browser. Everything works from the local file.
The Google Fonts are loaded from the internet; if you are offline, the site falls back
to system fonts and still works.

Notes
-----
- The original uploads are left untouched in the project folder. The website only
  uses the optimized copies inside assets/.
- The .fla file was not embedded because browsers cannot play Flash files directly.
  If you export it as an MP4, it can be added as another project.
- Built to be mobile-friendly and keyboard accessible.
- Motion is reduced automatically when the visitor has "reduce motion" enabled.
- The video uses native browser controls, so there are no custom video scripts.
- All paths are relative, which makes the folder ready for GitHub Pages.
- Replace the placeholder email and social URLs before sharing the site publicly.
