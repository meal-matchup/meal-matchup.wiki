## Read up on Gatsby and Firebase

This projects makes heavy use of both Gatsby and Firebase. Please read up on these! I also highly recommend you make your own test projects to play around with and get familiar with these.

Reading up on Gatsby is especially important as it explains how all of the folders work and how routes and components are used.

Just to quickly share (since people do skim), files in `src/pages` will be turned into routes. This means, if you create `src/pages/mypage.tsx`, you can visit `localhost:8000/mypage` and the content of your file will be rendered. This works for nested pages as well. For example, `src/pages/app/entry.tsx` is visible at `localhost:8000/app/entry`.

**All components should be placed in the `src/components` folder!** Components for the app should be in the `src/components/App` folder and components for the site should be in the `src/components/Site` folder.

* Gatsby: https://www.gatsbyjs.org/
* Firebase: https://firebase.google.com/docs/reference/js

## Understand how we name functions and files

* **All components are named in `PascalCase`**. So, a header component will be called `Header.tsx` and a new page component will be called `NewPage.tsx`
* **Component classes and functions are named in PascalCase** and they should be the same as the file name. So, a file named `**Header**.tsx` will also have `class **Header** extends React.Component {` in there declaring the class.
* **Everything else is named in `kebab-case`** meaning words are lowercase separated by a dash. E.g., `my-page.tsx` or `gatsby-config.js`

## Set up your development environment

Pull the entire repository to your local machine. This is as easy as running the following code in your preferred location.

```bash
$ git clone https://github.com/meal-matchup/meal-matchup.git
```

Make sure you are on the `dev` branch and pull the latest commit.

```bash
$ git fetch origin dev
$ git checkout dev
$ git pull
```

Finally, download `sk.json`, `.test-runtimeconfig.json`, `.env.development`, and `.env.production` from our Google Drive. Place these files in the project folder like this:

* `/.env.development`
* `/.env.production`
* `/functions/.test-runtimeconfig.json`
* `/functions/sk.json`

Make sure to then checkout to the branch you will be working on. See the workflow for a more detailed explanation.

**To get started, I would recommend starting a branch to play around with:**

```bash
$ git checkout -b junk/{myname} dev
```

Then, make sure to add your environment variables. This enables Firebase to work. You will need to create two files: `.env.development` and `.env.production`. Despite their names, **use the sandbox configuration variables for both files**. You can find the values for these variables on Firebase and in our team Google Drive.

```
PROD_FIREBASE_API_KEY=
PROD_FIREBASE_AUTH_DOMAIN=
PROD_FIREBASE_DATABASE_URL=
PROD_FIREBASE_PROJECT_ID=
PROD_FIREBASE_STORAGE_BUCKET=
PROD_FIREBASE_MESSAGING_SENDER_ID=
PROD_FIREBASE_APP_ID=

DEV_FIREBASE_API_KEY=
DEV_FIREBASE_AUTH_DOMAIN=
DEV_FIREBASE_DATABASE_URL=
DEV_FIREBASE_PROJECT_ID=
DEV_FIREBASE_STORAGE_BUCKET=
DEV_FIREBASE_MESSAGING_SENDER_ID=
DEV_FIREBASE_APP_ID=
```

Finally, you can run the app on your machine!

```bash
$ npm install
$ npm run develop
```

You should be able to view the app by visiting http://localhost:8000, and changes will reflect in your browser in real-time.