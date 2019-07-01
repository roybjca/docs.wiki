* git fetch - download objects and refs from repository - e.g. update new branches 

* Git global setup
	git config --global user.name "Roy Ben Yosef"
	git config --global user.email "royb@cyber-ark.co.il"

* Create a new repository

	git clone http://10.10.7.220/NEO/SecureAuditConsumerLib.git
	cd SecureAuditConsumerLib
	touch README.md
	git add README.md
	git commit -m "add README"
	git push -u origin master

* from Existing folder
	cd existing_folder
	git init
	git remote add origin http://10.10.7.220/NEO/SecureAuditConsumerLib.git
	git add .
	git commit -m "Initial commit"
	git push -u origin master

* Existing Git repository
	cd existing_repo
	git remote add origin http://10.10.7.220/NEO/SecureAuditConsumerLib.git
	git push -u origin --all
	git push -u origin --tags
	
* Diff, Merges
	git diff [file name] (show all diffs)
	git checkout .  <- undo/disacrd/drop all local changes
	
* Adding new files:
	git add --all : add new local files
	then commit: 
	git commit -m "comment"
	then git push
	
* update from remote repo:
	git pull origin master(or branch)
