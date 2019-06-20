## Push to GitHub
### Clone a Remote Repo
1. On GitHub, navigate to the main page of the repository.
2. Note: If the repository is empty, you can manually copy the repository page's URL from your browser and skip to step four.
3. Under the repository name, click Clone or download.
4. Clone or download button
5. In the Clone with HTTPs section, click  to copy the clone URL for the repository.
7. Open Terminal.
8. Change the current working directory to the location where you want the cloned directory to be made.
9. Type git clone, and then paste the URL you copied in Step 2.
$ git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY
### Push a new local branch to a remote Git repository and track it too
1. Create a new branch: git checkout -b feature_branch_name.
2. Edit, add and commit your files.
3. Push your branch to the remote repository: git push -u origin feature_branch_name.