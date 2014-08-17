open62541 is a plain makefile based c-project that can be maintained perfectly from the command line. If you prefer to work with an IDE, then Eclipse/CDT is the perfect choice for coding and contributing to open62541. The following tutorial assumes that you are familiar with the basic concepts of Eclipse/CDT.

##  plugin requirements
Make sure that the following plugins are installed:
* EGit - for staging, committing, pushing and pulling from github
* autoconftool - to run the autoconf

If you use Kepler, these plugins should already be part of your Eclipse/CDT-Environment.

REMINDER: The dependencies that are also necessary, can be found here: https://github.com/acplt/open62541/blob/master/README.md

## Getting started
### Import project from github
1. Open import dialog via `File -> Import...`
2. Select `Git / Projects from Git`, then `Next>`
3. Select `Clone URI`, then `Next>` ( Do not press Finish here, you need to clone first)
4. Enter *https://github.com/acplt/open62541.git* as _URI_ (_Host_ and _Repository Path_ will be auto-filled), your _User_ and your _Password_, then `Next>`

	![](ImportProjectFromGit.png)
5. Select the branch `master`, then `Next`
6. Perhaps change the _Local Directory_ but remember the location, you will need it in step 9 and to setup the makefiles. Proceed with `Next>`
7. Select the radio button `Use the New Project wizard`, then `Finish`
8. Select `C/C++ / Makefile Project with Existing Code`, then `Next>`
(NOTE: probably outdated since we use cmake)
9. Provide a Project Name, e.g. open62541 and enter the _Existing Code Location_ which was the _Local Directory_ in step 6. Select `GNU Autotools Toolchain`. Press `Finish`

### Setup the makefiles (outside Eclipse)
Before inspecting files or building the project you should run the autotools. Open a terminal window and go to your local copy (see step 6 of previous activity)
```bash
$ ./autogen.sh
$ ./configure --enable-debug=yes
```
You might want to repeat this everytime when you or others changed essential pieces of the autotool files, that is Makefile.am or configure.ac.

### Build the project
1. Refresh the project by pressing F5 or selecting `Refresh` in the context menu of the project root in the Project Explorer
2. Build the project by pressing Ctrl+B or selecting `Project->Build All`. You should see a dialog that tells you that the command "make all" has been invoked and see a lot of output in the Console view. 
3. Refresh again (F5) and rebuild the C/C++ Index (`project context menu->Index->Rebuild`)

### Run the unit tests
1. Add target check by `project context menu->Make Targets->Create`. Take care to have the project root activated and enter *check* for _Target Name_.
2. `Shift+F9` or `project context menu->Make Targets->Build...` will run the tests, you will see the results in the console. Once you've built a target, the last target build can be repeated by simply pressing `F9`.

## Cooperating in a distributed team 
Git is a great repository for distributed teams and automates a lot of merging tasks. Working on an fast and ever moving agile open source project sometimes sucks, therefore sticking to some basic rules makes the cooperation much more easier.

### Working on the main repository

1. *Pull before coding* - that is get, the latest changes via `project context menu->Team->Pull` before you start your own work. Most often the dialog will tell you "Nothing to update".

2. *Create a temporary branch* - as changes tend to become more and more complex it makes perfect sense to create a branch even for smaller work items. `Project context menu->Team->Switch to->New Branch...` is the menu navigation path to create a new branch. The name of the branch must not have spaces. If you like to work on more than one issue simultaneously you might want to maintain more than one branch, no problem for eclipse. `Project context menu->Team->Switch to-` allows you to easily switch between the branches.
  
3. *Commit often* - this is easy enough, use `project context menu->Team->Commit` or Ctrl-#. Commits stay local until you push, so nobody else will be effected but you can easily go back or compare with your previous changes. `project context menu->Team->Show in history` provides a great view on the project history. 

4. *Stay in touch* - others are working as well. To make the integration of your work into the main thread much more easier it is highly recommended to regularly merge in the changes in the master branch. A sequence of `project context menu->Team->Fetch from upstream...` and `project context menu->Team->Merge` is your friend. Select `Remote Tracking/origin/master` in the dialog, the merge option `commit` and the fast forward options `only update` work quite well for me.

5. *Resolve conflicts* - sometimes merging in the work from others will result in conflicts.

	a. resolve conflicts manually
	b. once resolved and buildable, add the resolved file to index (this will clear the conflict)
	c. commit & push your branch

5. *Do not break the build* - Once your contribution is ready, that is _make all_ or build compiles everything nicely and _make check_ does not fail any more, you might want to push your branch back into the remote repository on github. Because others might have been faster proceed as follows

	a. Fetch (`project context menu->Team->Fetch from Upstream`) before you push. 
	b. Resolve any conflicts, commit, make check, fetch, make check
	c. TODO: Describe how to rebase (see https://github.com/acplt/open62541/issues/66) 
	d. Eventually push the branch (`project context menu->Team->Push Branch`)

### Working on a fork
In case of large or risky work packages it makes perfect sense to work with a fork. To make the reintegration of your fork as smooth as possible you might want to continuously merge in the developments in the main repository.
 
#### command line
First let's have a view on managing this via the command line:
 
1. Create your fork:
	
	This is best done via the fork-button on the website
		
2. clone the fork 
	```bash
	$ git clone https://github.com/uleon/open62541.git
	```
	
3. configure remotes
	```bash
	$ cd open62541
	$ git remote add upstream https://github.com/uleon/open62541.git
	$ git fetch upstream
	```

4. push commits to the fork
	```bash
	$ git push origin master
	```

5. fetch in upstream changes
	```bash
	git fetch upstream
	git merge upstream/master
	```

6. pull request
	this will be done online in your fork, in our example uleon/62541. There is a green compare & review button. 

#### Eclipse eGit-Plugin

In Eclipse this is quite simple: 

1. Get the project from the fork just as we did it before (see section _import project from github)_

2. Add the master repository to the remotes, that is open the _Git Repositories_ view via `project context menu->Team->Show in Repositories View`

	a. Add a remote via `Remotes context menu->Create Remote`. Enter e.g. *upstream* for remote name. Check _Configure Fetch_.
	
	b. Then configure the push-path

3. Afterwards you can simply update from upstream via the _Git Repository_ view.  Simply select `fetch` from the context-menu of `Remotes \ upstream` 
 ![](EclipseFetchUpstream.png)

