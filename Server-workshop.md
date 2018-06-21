## This is the digital handout for the server workshop.

Topics
1. General introduction to Linux (especially `Ubuntu` since this is what we have)
2. Login to server via SSH client (PuTTY) and sFTP (WinSCP or FileZilla)
3. Navigate through the servers folder structure
4. Copy/move/delete files/folders
5. Change access rights for files/folders
6. Change group privileges for files/folders
7. Read status/error logs
8. Services and how to start/stop/restart them
9. Save time on typing
10. Useful things
11. Cron
12. Let's try some exercises

***

### 1. General introduction to Linux (especially `Ubuntu` since this is what we have)

We have a virtual machine with Ubuntu 16.04.2 LTS called `Xenial Xerus` and it has a GNU/Linux 4.4.0-96-generic x86_64 kernel.

Ubuntu (/ʊˈbʊntuː/ uu-BUUN-too,[3] stylized as ubuntu) is an open source operating system for computers. It is one of the distribution systems of Linux, and is based on the Debian architecture. It is usually run on personal computers, and is also popular on network servers, usually running the Ubuntu Server variant, with enterprise-class features. Ubuntu runs on the most popular architectures, including Intel, AMD, and ARM-based machines. Ubuntu is also available for tablets and smartphones, with the Ubuntu Touch edition.

Ubuntu is published by Canonical Ltd, who offer commercial support. It is based on free software and named after the Southern African philosophy of ubuntu (literally, 'human-ness'), which Canonical Ltd. suggests can be loosely translated as "humanity to others" or "I am what I am because of who we all are".

Ubuntu is the most popular operating system running in hosted environments, so–called "clouds", as it is the most popular server Linux distribution.

The Ubuntu project is publicly committed to the principles of open-source software development; people are encouraged to use free software, study how it works, improve upon it, and distribute it.

More infos on https://en.wikipedia.org/wiki/Ubuntu_(operating_system)

### 2. Login to server via SSH client (PuTTY) and sFTP (WinSCP or FileZilla)

This should be prepared before the workshop. See the how-to for more details:<br/>
https://github.bus.zalan.do/cm-email-tech/Projects/wiki/How-to:-SSH-Keypairs-&-Clients

### 3. Navigate through the servers folder structure

- The **tilde (\~)** symbol stands for your home directory. If you are peter, then the tilde (\~) stands for /home/peter
- **pwd**: This command tells you your current location in the filestructure (`pwd` = print working directory)
- **ls**: You will see a `list` of files and folders in your current directory. There are certain options to append which will change the output of the list. **I recommend `ls -l` or `ls -al`** (`-a` = all - also hidden files/folders, `-l` = long version)
- **cd**: The cd command will allow you to change directories. Examples:<br/>
`cd /` will navigate into the root directory<br/>
`cd` or `cd \~` will navigate to your home directory<br/>
`cd ..` will navigate up one directory level<br/>
`cd -` will navigate to the previous directory (or back)<br/>
`cd /var/www` will navigate directly to the `/www` subdirectory of `/var/`<br/>
`cd ~/documents` will navigate to the `documents` subdirectory inside your `home` directory

### 4. Copy/move/delete files/folders

- **cp**: This command will make a **copy** of a file. Example: `cp source.txt destination.txt` will make an exact copy of `source.txt` and name it `destination.txt`. `source.txt` will remain untouched
- **cp -r**: This will **copy** a directory. Use `cp -r source_folder destination_folder` (`-r` = recursively)
- **mv**: This command will **move** a file to a different location or will rename a file. Examples: <br/>
`mv source.txt destination.txt` will rename the file `source.txt` to `destination.txt`<br/>
`mv file.txt ~/documents` will move the file `file.txt` to your `documents` directory - but it will not rename it
- **rm**: This command is to **remove or delete** a file in your directory
- **rmdir**: This will **delete an empty directory**. To delete a directory and all of its contents recursively, use `rm -r` instead (be careful whit this one :fire:)
- **mkdir**: This will allow you to create directories. Example: `mkdir src` will create a directory called `src` in your current folder location

> To save on typing, you can substitute `\~` in place of the home directory. Note that if you are using `mv` with `sudo` you can use the `\~` shortcut, because the terminal expands the `\~` to your home directory. However, when you open a root shell with `sudo -i` or `sudo -s`, `\~` will refer to the home directory or the root account, not your own.

### 5. Change access rights for files/folders

Linux permissions dictate 3 things you may do with a file: `read`, `write` and `execute`. They are referred to in Linux by a single letter each.

- **r** read - you may view the contents of the file
- **w** write - you may change the contents of the file
- **x** execute - you may execute or run the file if it is a program or script

For every file we define 3 sets of people for whom we may specify permissions.

- **owner** - a single person who owns the file. (typically the person who created the file but ownership may be granted to some one else by certain users)
- **group** - every file belongs to a single group
- **others** - everyone else who is not in the group or the owner

To change permissions on a file or directory we use a command called `chmod`. It stands for `change file mode` bits which is the permission indicator for each file or directory.

**`chmod [permissions] [path]`**

`chmod` has permission arguments that are made up of 3 components:

1. Who are we changing the permission for? `[ugoa]` - `user` (or owner), `group`, `others`, `all`
2. Are we granting or revoking the permission - indicated with either a plus ( `+` ) or minus ( `-` )
3. Which permission are we setting? - read ( `r` ), write ( `w` ) or execute ( `x` )
<br/>
<img src="https://email-tech.zalando.net/images/server-workshop/permissions.png" width="600"/>

**Numeric notation**

Another method for representing Linux permissions is an octal notation. This notation consists of at least three digits. Each of the three digits represents a different component of the permissions: `owner`, `group`, and `others`.

Each of these digits is the sum of its component bits in the binary numeral system:

``` javascript
Symbolic Notation     Octal Notation     English
============================================================
----------            0000               no permissions
---x--x--x            0111               execute
--w--w--w-            0222               write
--wx-wx-wx            0333               write & execute
-r--r--r--            0444               read
-r-xr-xr-x            0555               read & execute
-rw-rw-rw-            0666               read & write
-rwxrwxrwx            0777               read. write & execute
```

**755** for example

```
7 = rwx (read, write, execute) 
5 = r-x (read,      , execute)
5 = r-x (read,      , execute)
```

**644** for example

```
6 = rw- (read, write,        ) 
4 = r-- (read,      ,        )
4 = r-- (read,      ,        )
```


This means that the directory has the default permissions -rwxr-xr-x (represented in octal notation as 0755). The owner will `read, write and execute` in the directory. The group and others will only `read and execute` in the directory.

#### In short

1. Folders should have `755`
2. Files should have `644`

Use `chmod 755 folder_name` or `chmod 644 file_name`

### 6. Change group for files/folders

Sometimes an application needs for privilegs than a normal user in order to do certain things. The statistics tool for example is one of this case. If you run into this problem try this out:

`sudo chown -R www-data:www-data /var/www/html/your_folder`

It will `change owner` (chown) `recursively` (-R) and adds `user:group` (www-data:www-data) to the `absolute filepath of the folder` where you want the changes.


### 7. Read status/error logs

All log files are located in `/var/log`. In that directory, there are specific files for each type of logs. For example, system logs, such as kernel activities are logged in syslog file. We don't need all that so we focus on our webserver based logs which are:

- nginx: `sudo cat /var/log/nginx/error.log | less`
- php: `sudo cat /var/log/php7.0-fpm.log | less`

### 8. Services and how to start/stop/restart them

With `systemctl list-unit-files` you can see all services. You can filter the output with `| grep enabled` to only show the enabled ones: 
`systemctl list-unit-files | grep enabled`

One output will be for example:

``` javascript
nginx.service                              enabled
```

You can start/stop or restart this servive by removing the `.service` from the name and enter:

`sudo systemctl restart nginx`

This can be adapted for any other service on the virtual machine.

### 9. Save time on typing

- **Up arrow or Down arrow**: **Scrolls through the commands** you've entered previously
- **tab**: It **autocompletes any commands or filenames**, if there's only one option, or else gives you a list of options
- **Ctrl + R**: Searches for commands you've already entered. When you have entered a very long, complex command and need to repeat it, using this key combination and then typing a portion of the command will search through your command history. When you find it, simply press Enter
- **history**: The history command shows a very long list of commands that you have entered. Each command is displayed next to a number. You can type `!x` to execute a previously typed command from the list (replace the `x` with a number). If your history output is too long, then use `history | less` for a scrollable list. <br/>
**Example**: you ran `history` and found the command you need with number 1967. Simply enter `!1967` to use it

### 10. Useful things

**Paths**
- nginx: /etc/nginx
- ssl: /etc/nginx/ssl
- htdocs: /var/www/html
- php.ini: /etc/php/7.0/fpm/php.ini 
- mysql: /usr/bin/mysql

### 11. Cron

Cron is a system daemon used to execute desired tasks (in the background) at designated times. 

To see which cron tasks are in the root crontab:
`sudo crontab -l`

You will see (at least) our database backup cronjob (I XXX'ed the password :smiley_cat:)

``` javascript
0 0 * * * mysqldump -uroot -XXX template_overview > /var/www/html/template-overview/backup/backup_template-overview_$(date +\%Y\%m\%d-\%H\%M\%S).sql
```

I can recomment using https://crontab-generator.org/ in order to create a new cronjob if needed.

Do `sudo /etc/init.d/cron restart` afterwards and check if it is saved with `sudo crontab -l`

### 12. Let's try some exercises

1. Go to the webserver root and have a look over the directories. There is a workshop folder. 
2. Try to open it with the webbrowser. 
3. Ouh damn, I mistyped the workshop folder. Rename it to `server-workshop`. 
4. Change directory and have a look inside. 
5. If there is a file inside, make it visible through the webbrowser.
6. Check out what is written in nginx error-log.

Let's have some fun :smile:
1. Type `sl` in your terminal 
2. Type `cowsay "Hey E-Mail peopleeezz"` (`cowthink` also works)
3. Type `cowsay -l` and choose from the list to make a `cowsay -f XXX "Whazzup"` (where XXX is from the list)
4. `cmatrix` :sunglasses: