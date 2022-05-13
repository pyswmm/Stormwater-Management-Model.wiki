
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

4. **Check that the build logs are clean**
Confirm the build logs in Github Actions don't have errors and they are all working as intended

5. **Confirm that the `CONTRIBUTORS` file is updated with names, roles, and contributions**
The contributors list is in https://github.com/OpenWaterAnalytics/Stormwater-Management-Model/blob/develop/CONTRIBUTORS

6. **Confirm version number**
CMake handles the version number. It is in https://github.com/OpenWaterAnalytics/Stormwater-Management-Model/blob/develop/CMakeLists.txt. 

7. **Confirm documentation build**

8. Make sure the downstream dependencies, swmm-python, and pyswmm, are working with the draft release branch.
