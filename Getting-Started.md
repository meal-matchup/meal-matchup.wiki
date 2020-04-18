# Set Up Your Development Environment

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

Make sure to then checkout to the branch you will be working on. See the workflow for a more detailed explanation.

**To get started, I would recommend starting a branch to play around with:**

```bash
$ git checkout -b junk/{myname} dev
```

Then, make sure to add your environment variables. This enables Firebase to work. You will need to create two files: `.env.development` and `.env.production`. Despite their names, **use the sandbox configuration variables for both files**. You can find the values for these variables on Firebase.

```
GATSBY_FIREBASE_API_KEY=
GATSBY_FIREBASE_AUTH_DOMAIN=
GATSBY_FIREBASE_DATABASE_URL=
GATSBY_FIREBASE_PROJECT_ID=
GATSBY_FIREBASE_STORAGE_BUCKET=
GATSBY_FIREBASE_MESSAGING_SENDER_ID=
GATSBY_FIREBASE_APP_ID=
```

Finally, you can run the app on your machine!

```bash
$ npm install
$ npm run develop
```

You should be able to view the app by visiting http://localhost:8000, and changes will reflect in your browser in real-time.