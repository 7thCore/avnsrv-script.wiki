# Installation

You have 3 ways to install the script:

- [By using the repository](#Installation-by-repository)

- [By installing the package](#Installation-by-package)

- [By manually installing the script](#Manual-installation)

After that continue with [user login and configuration](#User-login-and-script-configuration)

-------------------------

# Installation by repository

By installing the repository you will also be able to update the script using the package manager when a new update is available.

**Arch based distro**

Edit `/etc/pacman.conf`and add the following line to the bottom of the file:

```
Include = /etc/pacman.d/seventhcore-scripts-repo
```

Then create a new file at `/etc/pacman.d/seventhcore-scripts-repo` and add the following content:

```
[seventhcore-scripts-repo]
SigLevel = Optional TrustAll
Server = https://raw.githubusercontent.com/7thCore/pkg-repo/pkg-arch
```

You can now install the script by running `pacman -Sy avnsrv-script`

**Debian based distro**

First you need to download and add the repository public key to your keyring. Now because apt-key is deprecated we will be using a diffrent command to get the key:

```
wget --quiet -O - https://raw.githubusercontent.com/7thCore/pkg-repo/pkg-debian/seventhcore-scripts-repo.key | gpg --dearmor | sudo tee "/usr/share/keyrings/seventhcore-scripts-repo.gpg" >/dev/null
```

Now create a new file at `/etc/apt/sources.list.d/seventhcore-scripts-repo.list` and add the following content:

```
deb [signed-by=/usr/share/keyrings/seventhcore-scripts-repo.gpg] https://raw.githubusercontent.com/7thCore/pkg-repo/pkg-debian stable main
```

You can now install the script by running `apt update` and after that `apt install avnsrv-script`

-------------------------

# Installation by package

Download the package and install it.

**Arch based distro:**

```
sudo pacman -U /path/to/avnsrv-script-1.0-1-x86_64.pkg.tar.zst
```

**Debian based distro:**

```
sudo apt install /path/to/avnsrv-server_1.0-1_amd64.deb
```

All the required packages are listed as dependacies in the script package and they will be installed automaticaly

-------------------------

# Download the script and install it
Log in to your server with ssh and execute:

```
git clone https://github.com/7thCore/avnsrv-script
```

Copy the avnsrv script to /usr/bin

```
cp ./avnsrv-script.bash /usr/bin/avnsrv-script
```

**User and folder structure creation**

Create the avnsrv user

```
useradd --system -g avnsrv -d /srv/avnsrv/ -s /bin/bash avnsrv
```

Create the folder structure for the server:

```
mkdir -p /srv/avnsrv/{config,updates,backups,logs,tmpfs}
mkdir -p /srv/avnsrv/.config/systemd/user
```

**Service and timer installation**

Copy all the .service and .timer files to the user directory

```
cp ./*.service /srv/avnsrv/.config/systemd/user/
cp ./*.timer /srv/avnsrv/.config/systemd/user/
```

**Bash profile installation and permissions configuration**

Copy the bash profile to the avnsrv directory

```
cp ./bash_profile /srv/avnsrv/.bash_profile
```

Give file permissions to the user

```
chown -R avnsrv:avnsrv /srv/avnsrv
```

**Configure user service**

Start the user service and enable linger

```
loginctl enable-linger avnsrv
systemctl start user@$(id -u avnsrv).service
```

-------------------------

# User login and script configuration

```
sudo -i -u avnsrv
avnsrv-script config_script
```

-------------------------
