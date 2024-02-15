1. Get the GitHub Desktop app. (Some users will see Microsoft Store when installing, a teacher will need to sign in with admin and copy files over to the user profile; see this)
2. Install Git CLI with WinGet
* Run ```winget install --id Git.Git -e --source winget``` in a PowerShell window.
3. Download and install [Git LFS](https://git-lfs.com/)
4. Install Git LFS to your GitHub account.
* Open PowerShell and run ```git lfs install```
5. If you have already created a repository for your Unity Game, create the LFS track file.
* Navigate to your project in PowerShell (```cd path\to\dir```) and run ```git lfs track "*.psd"``` (Note: this will need to be run for every project/repository individually!)