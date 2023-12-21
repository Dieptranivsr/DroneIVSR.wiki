## Example
![image](https://github.com/Dieptranivsr/DroneIVSR/assets/69444682/d2d7bed6-40a2-4e08-957e-7cc9e8c333a9)


## Initializing a Git repository

If your locally-hosted code isn't tracked by any VCS, the first step is to initialize a Git repository. If your project is already tracked by Git, skip to "[Importing a Git repository with the command line](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github#importing-a-git-repository-with-the-command-line)."

1. Open Terminal.

2. Navigate to the root directory of your project.

3. Initialize the local directory as a Git repository. By default, the initial branch is called main.

If you’re using Git 2.28.0 or a later version, you can set the name of the default branch using -b.
```shell
git init -b main
```
If you’re using Git 2.27.1 or an earlier version, you can set the name of the default branch using git symbolic-ref.
```shell
git init && git symbolic-ref HEAD refs/heads/main
```
4. Add the files in your new local repository. This stages them for the first commit.
```shell
$ git add .
# Adds the files in the local repository and stages them for commit. To unstage a file, use 'git reset HEAD YOUR-FILE'.
```
5. Commit the files that you've staged in your local repository.
```shell
$ git commit -m "First commit"
# Commits the tracked changes and prepares them to be pushed to a remote repository. To remove this commit and modify the file, use 'git reset --soft HEAD~1' and commit and add the file again.
```

## Adding a local repository to GitHub using Git

Before you can add your local repository to GitHub using Git, you must authenticate to GitHub on the command line. For more information, see "[About authentication to GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github#authenticating-with-the-command-line)."

1. Create a new repository on GitHub.com. To avoid errors, do not initialize the new repository with README, license, or gitignore files. You can add these files after your project has been pushed to GitHub. For more information, see "[Creating a new repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository)."

2. At the top of your repository on GitHub.com's Quick Setup page, click  to copy the remote repository URL.
![image](https://github.com/Dieptranivsr/DroneIVSR/assets/69444682/8a40cb1c-e5d1-4ce7-ab0a-027b34eb8785)

3. Open Terminal.

4. Change the current working directory to your local project.

5. To add the URL for the remote repository where your local repository will be pushed, run the following command. Replace REMOTE-URL with the repository's full URL on GitHub.

```shell
git remote add origin REMOTE-URL
```
For more information, see "[Managing remote repositories](https://docs.github.com/en/get-started/getting-started-with-git/managing-remote-repositories)."

6. To verify that you set the remote URL correctly, run the following command.
```shell
git remote -v
```
7. To push the changes in your local repository to GitHub.com, run the following command.
```shell
git push origin main
```
If your default branch is not named "main," replace "main" with the name of your default branch. For more information, see "[About branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches#about-the-default-branch)."