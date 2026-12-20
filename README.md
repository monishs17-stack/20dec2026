# Maverick Wolves — Business Command Centre

Ready-to-deploy static dashboard. All HTML, CSS and JavaScript are embedded in `public/index.html`. There are no npm dependencies, build steps, API keys, or environment variables.

## Deploy using GitHub and Vercel

1. Extract this ZIP.
2. Create a GitHub repository, then upload the extracted contents (including the entire `public` folder and `vercel.json`) at the root of that repository.
3. Sign in to Vercel, choose Add New → Project, and import the repository.
4. Confirm Framework Preset = Other, Root Directory = repository root, Output Directory = public, Build Command = empty, and Install Command = empty.
5. Click Deploy. Vercel will give you a deployment URL.

## Deploy using the Vercel CLI

Open a terminal in the extracted directory (the folder containing `vercel.json`), with Node.js installed:

```sh
npx vercel --prod
```

Sign in when prompted and follow the Vercel project setup prompts.

## Test locally

Open `public/index.html` directly in a browser, or serve the public directory with Python:

```sh
python -m http.server 8000 --directory public
```

Visit http://localhost:8000.

## Data and security

This package is the standalone HTML version of the dashboard. It contains fictional demo business records and a rules-based CEO insights assistant. Changes are saved in local browser storage, per browser and site origin; they are not synchronized across devices. Existing records from the offline file or hosted ChatGPT site do not automatically transfer. Export a backup before switching sites or clearing browser storage.

There is no server-side database, user authentication, access control, or live external integration. The deployed page may be publicly accessible unless Vercel deployment protection is configured. Do not place private business data or secrets in the static HTML.

Documentation:
https://vercel.com/docs/builds/configure-a-build
https://vercel.com/docs/cli/deploy
