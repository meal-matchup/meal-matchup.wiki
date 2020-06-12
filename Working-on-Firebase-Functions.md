Firebase Functions allow us to have some extended functionality using Firebase beyond the browser.

We use Functions for three main tasks:

* `backups`: Backup our Firestore database every 24 hours
* `notifications`: Email users about upcoming requests
* `logged-out-entries`: Enable the "logged-out entry" functionality

While these are explained more in depth below, please take a moment to familiarize yourself with how Functions are used in this project.

## Environment Variables

Our functions, specifically `backups` and `notifications` utilize some sensitive data, such as private API keys. These keys **should not** be committed to the git repository as that would expose the sensitive keys and allow anyone to access our services.

Instead, we use Functions' built-in "config" to save these as environment variables. Ready to get started?

### Install `firebase-cli`

If you can't run `firebase init` on your computer, you must first install the `firebase-cli` and then `cd` into the project directory.

```bash
$ npm install -g firebase-cli
$ firebase login
$ firebase use default
```

This should get you up and running.

### Add the environment variables

1. Download `sk.json` and `.test-runtimeconfig.json` from our Google Drive and place them in the `functions` folder of this project
2. In your terminal, `cd` into the `functions` folder
3. Run `firebase functions:config:set sk="$(cat sk.json)"` (note: this works on macOS and Linux; not tested on Windows)

If you don't receive an error, that should have worked. Test it out!

4. Run `firebase functions:config:get > .runtimeconfig.json`

Now, compare the `.runtimeconfig.json` file to `.test-runtimeconfig.json`. Right now, they should each have a key called `sk` with matching data (the test file will have more data that we will add next).

If everything looks right, we can add the last remaining variables. For the following functions, replace `XXX` with the data from `.test-runtimeconfig.json` inside the double-quotes.

5. Run `firebase functions:config:set gcp.bucket="XXX"`
6. Run `firebase functions:config:set mailgun.key="XXX"`
7. Run `firebase functions:config:get > .runtimeconfig.json`

Now compare the two `runtimeconfig` files. They should have the same data. This means you've successfully added your env variables and can start working!
