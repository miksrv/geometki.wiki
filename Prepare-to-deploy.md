#### 1. Connect to the server as the root user and install rsync:

```bash
$ ssh -p 22222 root@myserver.com
$ sudo apt update && sudo apt install rsync
```

This command connects you to the server using SSH and installs rsync, a utility for efficiently transferring and synchronizing files between systems.

#### 2. Create a new user:

```bash
$ sudo adduser deploy
$ sudo usermod -aG www-data deploy
```

Here, a new user named `deploy` is created. This user is added to the www-data group, which typically has permissions for web server directories.

#### 3. Configure the deployment directory:

```bash
$ cd /var/www
$ mkdir site.local
$ sudo usermod -aG www-data deploy
$ sudo chown deploy:www-data -R site.local/*
$ sudo find . -type d -exec chmod -R 775 {} \;
$ sudo find . -type f -exec chmod -R 664 {} \;
$ exit
```

In this step, a directory named site.local is created under /var/www. Permissions are set to allow the deploy user to write to this directory. Then, permissions for directories and files are configured to ensure proper access.

#### 4. Exit and log in as the new user:

```bash
$ ssh -p 22222 deploy@myserver.com
```

After setting up permissions, exit the server and log in again as the newly created `deploy` user.

#### 5. Create an SSH key on the remote VPS:

```bash
ssh-keygen -m PEM -t rsa -b 4096
```

Generate an SSH key pair on the VPS. Make sure to leave the passphrase empty as GitHub Actions does not support it. Name the key `github`.

#### 6. Add the public key to authorized_keys:

```bash
$ mkdir -p ~/.ssh
$ touch ~/.ssh/authorized_keys
$ nano ~/.ssh/authorized_keys
```

Create the `.ssh` directory if it doesn't exist, then open the `authorized_keys` file in a text editor. Paste the contents of `github.pub` into this file.

#### 7. Install NVM, Node.js, PM2:
```bash
$ curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash
$ source ~/.bashrc
$ nvm install 20.11.0
$ npm install pm2 -g
```

This step involves installing NVM (Node Version Manager) to manage Node.js versions, installing a specific version of Node.js (20.11.0) using NVM, and installing PM2 globally using npm so you can manage your Node.js applications.