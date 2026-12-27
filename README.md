# Wonden Gyatso | Portfolio

[Live website](https://wonden-gyatso.vercel.app/) · [Resume](https://wonden-gyatso.vercel.app/resume.pdf)

My personal portfolio, featuring my software engineering experience, projects, and the technologies I work with as a computer science student at NYU.

The site opens with a terminal-style sequence that responds to scrolling. Featured projects include interactive demos of prediction analysis, a voice agent, Tibetan language lessons, and heat shield tile inspection.

## Stack

- HTML, CSS, and vanilla JavaScript
- Static hosting on Vercel

The site has no framework, package dependencies, or build step. The styles, scripts, and embedded images are contained in `index.html`.

## Run locally

```sh
git clone https://github.com/wondeng/portfolio.git
cd portfolio
python3 -m http.server 8000
```

Open [localhost:8000](http://localhost:8000). An internet connection is needed for externally hosted fonts.

## Deployment

The `main` branch is connected to Vercel. Changes pushed to `main` are automatically deployed to the live site. Replace `resume.pdf` to update the downloadable resume.
