# Wonden Gyatso, portfolio

A portfolio that starts as a terminal. Scrolling types git commands, and the cursor grows until it becomes the next page.

## Files

* `index.html`: the whole site. The styles, scripts and headshots are all inside it.
* `resume.pdf`: the file every resume link opens. To update your resume, replace this file and keep the same name.

## See it on your computer

Double click `index.html`. You need to be online for the fonts to load.

## Put it on Vercel

1. Install Node.js if you don't have it.
2. Open a terminal in this folder and run `npx vercel`.
3. Sign in, accept the defaults, and open the preview link it prints.
4. When it looks right, run `npx vercel --prod`.

There is no build step and nothing to install.

## Where to edit

Open `index.html` and search for:

* `const kits`: the tech stack and where each tool was used
* `const G=`: the list of all projects
* `class="log"`: work history
* `id="about"`: the intro, fun fact and hobbies
