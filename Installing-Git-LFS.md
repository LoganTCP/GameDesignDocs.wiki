# Installing Git LFS for higher file sizes
## Why would you want Git LFS?
* By default, GitHub only allows a single file's size to be 100mb or lower. To get around this restriction, we use Git LFS. This uses a track file to only download these large files when you checkout a branch, instead of downloading it when you clone or fetch the repository. For Unity, this is pretty much a necessity!
## How do you install it?
1. Get and install the [GitHub Desktop app](https://desktop.github.com/). (Some users will see Microsoft Store when installing, a teacher will need to sign in with admin and copy files over to the user profile; see this)
![GitHub Desktop Website Image](image.png)
2. Install Git CLI with WinGet
* Run ```winget install --id Git.Git -e --source winget``` in a PowerShell window.
3. Reboot! YOU NEED TO!!!
4. Download and install [Git LFS](https://git-lfs.com/)
![Git LFS Website Image](image-1.png)
* When running the setup, you may see a message stating that GIT is in an unexpected location. Click Yes on this prompt. After that its just Next, Next, Finished.
5. Install Git LFS to your GitHub account.
* Open PowerShell and run ```git lfs install```
* You should now see "Git LFS initialized."
6. If you have already created a repository for your Unity Game, create the LFS track file.
* Navigate to your project in PowerShell (```cd path\to\dir```) and run ```git lfs track "*.psd"``` (Note: this will need to be run for every project/repository individually!)
7. Last step!
* Open your GitHub repository on your web browser
* Click Settings at the top
![A GitHub Repository](image-4.png)
* Scroll down to the "Archives" section and make sure ```Include Git LFS objects in archives``` is selected.
![Archives Section in GitHub](image-3.png)

You're done! You should now be able to include large files in your GitHub repositories!