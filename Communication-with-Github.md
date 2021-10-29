### Remove Folder on your local repository.
The steps for doing this are:

* In the command-line, navigate to your local repository.
* Ensure you are in the default branch:
```shell
 $ git checkout master
```
* The rm -r command will recursively remove your folder:
```
 $ git rm -r folder-name
```
* Commit the change:
```
 $ git commit -m "Remove duplicated directory"
```
* Push the change to your remote repository:
```
 $ git push origin master
```

### Update your local branch "master"
```shell
 $ git pull origin master
```