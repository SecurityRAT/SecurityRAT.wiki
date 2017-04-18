# What is it all about
This page details how the release of a new version is done. Under deployment I therefore mean:
* packaging the application (while running the backend integration test in the process)
* creating a properly tagged release in the _github_ repository with the required compressed files
* pushing and properly tagging the docker images to the **docker.hub** repository

# How is it done
The deployment process is automated through _travis-ci_. Travis uses the configurations specified in the _traivs.yml_ to perform the packaging and the deployments of the application to the different repositories (github and dockerhub). Actually, the configurations are such that travis performs the actions on every push to the _master_ branch. That is, a `git push` to the master branch will trigger the process in travis. This travis job first installs the necessary packages such as npm, maven, java, etc. Afterwards, it packages the application using the `mvn -Pprod package`. After that, it creates the _.zip_ and _tarball_ files. These compressed files contains the following files:
```
├── config
│   ├── application.yml
│   ├── application-dev.yml
│   └── application-prod.yml
└── securityRAT-{version}.war
```
Next, a github release with these compressed files is deployed. Lastly, a script _afterDeploy.sh_ is run, which builds a docker image of the version and pushes the same image twice to the docker hub repository. The first push tags the image with the _{securityRAT-version}_ and the second push tags it with _latest_.

# Not so fast
Only running `git push` does everything but properly tagging the new release with the new version name. Creating the github release is a feature offered by travis and the travis jobs are specific to a commit. For the reasons and to keep continuous integration process automated and stable, travis uses information from the commit to give the name of the release it creates after packaging. This therefore means if the commit is not tagged, the release created is name in the form _Untagged-{SHA1 of the commit}_. Before pushing to the master branch, the commit must first be locally tagged and subsequently, the tag must be push to create this one in the remote repository.

# Let's recap
The process of creating a new version is simple and it is done as follows:
1. In the local _master_ branch, run a `git commit` to locally commit the changes. Or `git merge dev` to merge the branch with the _dev_ branch if every required changes had already been made in the _dev_ branch.
1. Create a tag in the local repository `git tag -a "v{securityRAT-version}" -m "{tag message}"`
1. Create the tag in the remote repository `git push origin v{securityRAT-version}`
1. Push commit to remote master branch `git push`

# Even simpler
