Workflow
--------

1. Select a story from the GitHub projects board.
2. Pull the latest version of the ``master`` branch
3. Create a branch from there called ``feature/{insert general name of story}-#{story number}``
4. Put the story into ``In Progress`` on the GitHub projects board
5. Repeatedly during development:
  
   * Develop code/write tests
   * Ensure all tests pass
   * Run linter and fix issues
   * Commit
   * (optionally) push to ``origin``

6. Merge ``origin/master`` into your feature branch.
7. Run unit tests
8. Check impact on coverage
9. Run system tests
10. Push to ``origin``
11. Make a pull request
12. Put the story into ``Review`` on the GitHub projects board
13. Get the pull request reviewed
14. Wait for the automated build on Travis
15. Once a pull request is approved then it can be merged back into ``origin/master``
16. Move the story to ``Review complete``
17. Wait for the merge build to complete on Travis
18. Move the story to ``Done``

Pull Request Procedure
----------------------

When a branch is ready to be merged back in then you should create a pull request in GitHub. The description should contain:

- A general description of the changes in the pull request
- A link for GitHub projects bard to connect the PR to the issue (``connect to #{issue number}``)
- A method for testing the changes, particularly if they are visual in nature (e.g. describe which StoryBook story to look at or which url to visit). You may also want to consider adding a screenshot of the changes.

**If this is your first time reviewing then you will need a development environment set up first, see** [Setting up a Development Environment](https://github.com/ukaea/ditto/wiki/DevEnvSetUp)

Before approving, a reviewer should:

- review the code
- ensure the build passes
- assess the impact on code coverage
- run the method for testing as described by the developer as assess the visual impact of the changes


Branching Strategy
------------------

When working on a feature, a branch should be created from master and development carried out on the branch. Branch names should be constructed to be informative of the development on the branch by using the construct ``feature/{insert general name of story}-#{story number}``. Each branch should focus on a small singular feature and not contain changes to more files than is necessary for the development of the feature.  Any updates to the master branch should be merged into your branch before requesting a pull request. Once development on the branch has been completed, a pull request should be submitted to merge the branch back into the master. Each pull request must receive at least one review and any conflicts resolved before a merge will be allowed.  


Code Development and Testing
----------------------------

Development of code should be done using best practices and resulting code should follow [PEP-8](https://www.python.org/dev/peps/pep-0008/) guidelines. Unit-tests should be developed wherever possible with high coverage across the scripts. There is a segment [Checking code quality](https://github.com/ukaea/ditto/wiki/DevEnvSetUp#checking-code-quality) in the [setting up a development environment](https://github.com/ukaea/ditto/wiki/DevEnvSetUp) page with instructions on how to check the quality of the code and the coverage of tests. 