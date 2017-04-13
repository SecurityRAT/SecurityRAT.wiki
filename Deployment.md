# What is it all about
This page details how the release of a new version is done. Under deployment I therefore mean:
* packaging the application (while running the backend integration test in the process)
* creating a properly tagged release in the **github** repository with the required compressed files
* pushing and properly tagging the docker images to the **docker.hub** repository

# How is it done
The deployment process is automated through **travis-ci**. Travis uses the configurations specified in the **traivs.yml** to perform the packaging and the deployments of the application to the different repositories. Actually, the configurations are such that travis performs the actions on every push to the **master** branch. That is, a `git push` to the master branch will trigger the process in travis.

# Not so fast
Only running `git push` does everything but properly tagging the new release with the new version name. Creating the github release and a feature offered by travis and the travis jobs are specific to a commit. For the reasons and to keep continuous integration process automated and stable, travis uses information from the commit to give the name of the release it will create after the packaging. This therefore means if the commit is not tagged, the release created is name in the form _Untagged-{SHA1 of the commit}_.