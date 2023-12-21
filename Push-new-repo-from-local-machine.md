
[Adding a local repository to GitHub using Git](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github#adding-a-local-repository-to-github-using-git)
Before you can add your local repository to GitHub using Git, you must authenticate to GitHub on the command line. For more information, see "[About authentication to GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github#authenticating-with-the-command-line)."

Create a new repository on GitHub.com. To avoid errors, do not initialize the new repository with README, license, or gitignore files. You can add these files after your project has been pushed to GitHub. For more information, see "[Creating a new repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository)."

At the top of your repository on GitHub.com's Quick Setup page, click  to copy the remote repository URL.

Screenshot of the "Quick Setup" header in a repository. Next to the remote URL, an icon of two overlapping squares is highlighted with an orange outline.

Open Terminal.

Change the current working directory to your local project.

To add the URL for the remote repository where your local repository will be pushed, run the following command. Replace REMOTE-URL with the repository's full URL on GitHub.

```shell
git remote add origin REMOTE-URL
```
For more information, see "[Managing remote repositories](https://docs.github.com/en/get-started/getting-started-with-git/managing-remote-repositories)."

To verify that you set the remote URL correctly, run the following command.
```shell
git remote -v
```
To push the changes in your local repository to GitHub.com, run the following command.
```shell
git push origin main
```