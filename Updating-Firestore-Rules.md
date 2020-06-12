Firestore Rules allow us to strictly control our database and the interactions users have with it. For example, we can prevent people from signing up as an admin by editing the page code in the browser. This is accomplished by the following rule:

```
match /users/{userId} {
  allow read: if request.auth.uid == userId;
  allow create: if request.auth.uid == userId &&
    request.resource.data.keys.hasOnly(["agency", "umbrella"]) &&
    exists(/databases/$(database)/documents/agencies/$(request.resource.data.agency)) &&
    exists(/databases/$(database)/documents/umbrellas/$(request.resource.data.umbrella));
```

Let's break this down, starting with the read rule.

```
allow read: if request.auth.uid == userId;
```

If the request is authenticated and the logged-in user's UID matches the UID of the resource, we will allow the read. This means a user can only read the data related to their UID.

Looking at the create rule, it is a bit more complex.

```
allow create: if request.auth.uid == userId &&
  request.resource.data.keys.hasOnly(["agency", "umbrella"]) &&
  exists(/databases/$(database)/documents/umbrellas/$(request.resource.data.umbrella)) &&
  exists(/databases/$(database)/documents/agencies/$(request.resource.data.agency)) &&
  get(/databases/$(database)/documents/agencies/$(request.resource.data.agency)).data.umbrella == request.resource.data.umbrella;
```

First we check if the UID matches as before. Then, we check that they are only adding an agency and an umbrella. Next, we check that the IDs they are setting for the agency and umbrella correspond to an existing umbrella and agency. Finally, we check that the agency's umbrella is the same as the user. This prevents mixing of agencies and umbrellas, and will also not allow the write if the user tries to change any other info (such as setting admin to `true`).

## Deploying the rules

Once you've written the rules, test them out in Firebase. You can save them there, or your can run the following:

```
$ firebase use default
$ firebase deploy --only database
```