
Things to do before releasing a new version of OWA SWMM 

1. Create a draft release branch
- Create a new branch from the branch we want to merge into master as a new release
For example, say we want to merge `develop` into master, you can use the following command to create `draft_release` from `develop`
```bash
git checkout -b draft_release develop
```
2. Create a PR from the draft release branch to master
3. Ensure CI is up and running on all platforms
4. Check that build logs are clean (no warning or errors)
5. Update and pin down dependencies (TODO: add specifics)
6. Update the `CONTRIBUTORS` file with names, roles, and contributions
7. Double check version numbering
8. Update documentation and check build documentation
9. Double check compiler warnings and errors
10. Make sure the downstream dependencies, swmm-python and pyswmm, are working with the draft release branch.
