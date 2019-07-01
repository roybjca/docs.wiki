* git fetch - download objects and refs from repository - e.g. update new branches 

* Git global setup
	git config --global user.name "user"
	git config --global user.email "email"

* Create a new repository

	git clone <repo>
	cd SecureAuditConsumerLib
	touch README.md
	git add README.md
	git commit -m "add README"
	git push -u origin master

* from Existing folder
	cd existing_folder
	git init
	git remote add origin <repo>
	git add .
	git commit -m "Initial commit"
	git push -u origin master

* Existing Git repository
	cd existing_repo
	git remote add origin <repo>
	git push -u origin --all
	git push -u origin --tags
	
* Diff, Merges
	git diff [file name] (show all diffs)

* undo/disacrd/drop all local changes: git checkout
	
* Adding new files:
	git add --all : add new local files
	then commit: 
	git commit -m "comment"
	then git push
	
* update from remote repo:
	git pull origin master(or branch)
