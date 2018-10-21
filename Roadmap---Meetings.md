# Roadmapping Meetings 
## 2018-02-06

## Background

This meeting was the kickoff meeting where the dev team discussed some of the following topics:

- The vision of releasing software
- Development Workflow
- Review process for Technical Contributions
- Regression and Unit Testing, Code Coverage
- Documentation, QAQC Plan
- Packaging and Release Schedules
- Meeting Schedules

### Attendees 

- [@bemcdonnell](https://github.com/bemcdonnell), 
- [@michaeltryby](https://github.com/michaeltryby), 
- [@samhatchett](https://github.com/samhatchett), 
- [@goanpeca](https://github.com/goanpeca), 
- [@lrntct](https://github.com/lrntct), 
- [@aerispaha](https://github.com/aerispaha), 
- [@fmyers](https://github.com/fmyers), 
- [@abhiramm7](https://github.com/abhiramm7), 
- [@rkertesz](https://github.com/rkertesz)

## Visions

That was a great first discussion of many to come!  Thanks for being part of a magnificently magnetic community of
developers!  This project looks forward to working with you all to support a strong future of SWMM, PySWMM and EPANET.  The conversation was packed full of valuable perspective and experience.  It’s more than just lines of code… it’s the community, it’s the process, it’s the motivation, it’s the value, it’s the enriching feeling that your code helps others… and what is code without users?

The general flow of our discussion entailed talking through the process of adding code and all the steps it would take to provide a clean distribution package for the users.  There is opportunity here to automate a QAQC workflow to provide assurance that the code is performing as well as the benchmarks.

#### How to make this project Friendly for new contributors

- [x] Rate All issues (Easy/Hard)
- [x] Add Documentation
- [ ] Example of how to fix a basic issue step by step
- [ ] Add clear build instructions and YouTube Videos if someone wants to take this on

## Development Workflow

This process is generally very common across all dev projects. It generally follows this workflow:

1. Raise an issue and give some ideas.  Maybe it is a bug fix, maybe it is a new feature.  Let's discuss it before going deep into coding
2. Fork to your repo, Branch, and start coding!
3. Commit your work to your Fork.  As unit testing comes online it will be appreciated if you provide new unit tests for your code.  This is more API focused at the moment.  
4. Submit a pull request.  In the comments, reference the issue you are closing (`Closes #x`). If you broke SWMM, the CI Servers tests will tell you.  Ideally all lights should be green when your work is ready to merge. ;-) There are exceptions to this rule
5. The community might provide feedback or accept as-is
6. Agree to the the Contributors License Agreement (CLAHUB)
7. After approval, merge the code!
8. Update Documentation. It is best to checkout the `gh-pages` branch into a git work tree (in the SWMM folder run `git worktree add -f ./gh-pages gh-pages`).  This step requires Doxygen.  The `docs/Doxyfile` is setup to build the SWMM docs and place them in the `./gh-pages` folder. 
9. Repeat!

## Review Process for Technical Contributions

This discussion was surrounding the latest work by @lrntct. These are Hydraulic Network to 2-d coupling functions.  For these types of projects, maybe longer discussions will take place in the Issues page.  Some journal article references will also be valuable. As new code comes into the project, there is opportunity to setup unit tests on the new functionality.  In cases, it may be beneficial to have other established members of the stormwater community provide feedback.  

## Regression and Unit Testing, Code Coverage

SWMM (and EPANET) have been configured with a large batch of regression tests.  These tests iterate over the Binary Output and Text Report files, item-by-item and line-by-line, respectively.  As of today, SWMM is not Unit testable since the data model is not conducive to it. The API, however, will be have unit tests as this project works toward selecting a technology and unit testing goal.  The project seems to be heading down the path of using boost and ctest (with CMAKE).

Code Coverage was also discussed.  This will reveal to what extent the various functions are called during the tests.  

## Documentation and QAQC Plan

In order for this project to catch on well, good documentation is a great thing to have.  As of writing these meeting notes, the docs are now available for the current API [SWMM-Docs](http://wateranalytics.org/Stormwater-Management-Model/index.html).  We should raise some issues for people to add some examples. We need to document the API, new features, and new fundamental equations.  We discussed converting the reference manuals to a digital living format.  Could be a great task if some would want to take this on! 

The project will benefit from a continued good relationship with USEPA.  It will be nice when we can replicate the entire workflow from code to packaging to make it easier for USEPA to accept new community contributions.  Automated QAQC documentation with each new release will bring confidence in the toolchain.  When we reach this process, we can discuss means and methods.  

## Future Meetings

- Going to setup recurrent meetings
- We are considering recording the meetings and making them available to the general public