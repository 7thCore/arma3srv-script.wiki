# Download the script and install it
Log in to your server with ssh and execute:

```
git clone https://github.com/7thCore/arma3srv-script
```

Copy the two arma3srv scripts to /usr/bin

```
cp ./arma3srv-script.bash /usr/bin/arma3srv-script
```

# User and folder structure creation

Create the arma3srv user

```
useradd --system -g arma3srv -d /srv/arma3srv/ -s /bin/bash arma3srv
```

Create the folder structure for the server:

```
mkdir -p /srv/arma3srv/{server,config,updates,backups,logs,tmpfs}
mkdir -p /srv/arma3srv/.config/systemd/user
```

# Service and timer installation

Copy all the .service and .timer files to the user directory

```
cp ./*.service /srv/arma3srv/.config/systemd/user/
cp ./*.timer /srv/arma3srv/.config/systemd/user/
```

# Bash profile installation and permissions configuration

Copy the bash profile to the arma3srv directory

```
cp ./bash_profile /srv/arma3srv/.bash_profile
```

Give file permissions to the user

```
chown -R arma3srv:arma3srv /srv/arma3srv
```

# Configure user service

Start the user service and enable linger

```
loginctl enable-linger arma3srv
systemctl start user@$(id -u arma3srv).service
```

# User login and script configuration

```
sudo -i -u arma3srv
arma3srv-script config_script
```

-------------------------
