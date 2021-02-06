Docker Config:

Add and remove user from docker group (note: Admits an exploit for gaining root access, not recommended outside of sandbox environments.)
sudo usermod -aG docker username
sudo usermod -d docker username

# Install docker machine
docker machine version

# Install docker compose

* Check github for latest releases (of compose and machine) as documentation may be out of date (for compose and machine edge releases, only?)

* Download Bret Fischer's docker repo

* Visual Studio Code is great

* Extensions: Install docker extension

* Customizing your bash shell
  - Autocompletion
  - Zsh, other stylistic options, etc (checkout bretfisher.com/shell)
1. Install Docker, Docker Machine, Docker Compose

---

Creating and Using Containers:
* Docker CLI and Enginee
* Creating Nginx (web server) container
* Learn common container management commands
* Learn Docker networking basics
** Requirements: Have latest Docker installed
