The `master` branch is reserved for production ready code; all development should be done on the `dev` branch, and subsequent features and hotfixes should be branched off of `dev`. See the following chart for a detailed breakdown.

Branch | Purpose
--- | ---
`master` | Production source code
`dev` | Development source code
`feat/*` | Features, branched off of `dev`
`bug/*` | Bug fixes, branched off of `dev`

The basic workflow is as follows:

1. Create branch for new feature or big fix off of `dev`
2. Finish feature or bug fix
3. Test thoroughly 
4. Merge feature or bug fix into `dev`
5. Test thoroughly
6. Following release timeline, merge `dev` into `master`

# Creating a new branch

When creating a new branch to work on a feature or bug fix, **branch off of `dev`**.

Branch names are always **lowercase and use dashes to separate words**.

## Feature branch

```bash
$ git checkout -b feature/{feature-name} dev
```

## Bug-fix branch

```bash
$ git checkout -b bug/{bug-fix-name} dev
```

# Testing

While you're working on your branch, you can push the changes to GitHub. This will trigger a deployment on Netlify, which you will be able to use to test your configuration.