# Portfolio site

One static page: `index.html` and the screenshots in `assets/`. No build step and nothing to install.

## Preview locally
Double-click `index.html`, or run:

    cd harsh_portfolio && python3 -m http.server 8000

then open http://localhost:8000

## Put it online for free (Vercel)
1. Create a GitHub repo (e.g. `portfolio`) and upload `index.html` and the `assets/` folder.
   Don't upload the resume PDF unless you want it public.
2. Go to vercel.com, sign in with GitHub, click "Add New → Project", and pick the repo.
3. Leave every setting as it is and click Deploy. You'll get a URL like `harsh-pathak.vercel.app`.
4. Every time you push a change to GitHub, the site updates by itself.

Netlify (drag the folder onto app.netlify.com/drop) or GitHub Pages work the same way.

## Things to edit by hand
- Contact details: search for `harshrajpathak10@gmail.com`, `918448943149`.
- Project numbers (clinics, patient records): in the OGA Care "numbers" block.
- Screenshots: replace `assets/ogacare.jpg` / `assets/viaoga.jpg` (keep the same names).
