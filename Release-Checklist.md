
Things to do before releasing a new version of OWA SWMM 

1. **Create a draft release branch**

Please create a new branch from the branch we want to merge into master as a new release. For example, say we want to merge `develop` into master, you can use the following command to create `draft_release` from `develop.`
```bash
git checkout -b draft_release develop
```

2. **Create a Pull Request from the draft release branch to master**

Please ensure that at least one of the maintainers is tagged as a reviewer on this PR. 

3. **Ensure that unit tests in Github Actions are running on all operating systems and passing**

Refer to the Github Actions and check on the status of the tests. 
<img width="974" alt="Screen Shot 2022-04-20 at 11 29 21 PM" src="https://user-images.githubusercontent.com/14915561/164366299-4c5a3539-53da-4a9a-91ef-f2838798c784.png">

4. Check that build logs are clean (no warning or errors)
5. Update and pin down dependencies (TODO: add specifics)

6. **Confirm that the `CONTRIBUTORS` file is updated with names, roles, and contributions**

7. **Confirm version number**
CMake handles the version number. It is in https://github.com/OpenWaterAnalytics/Stormwater-Management-Model/blob/develop/CMakeLists.txt. 

8. Update documentation and check build documentation
9. Double check compiler warnings and errors
10. Make sure the downstream dependencies, swmm-python, and pyswmm, are working with the draft release branch.
