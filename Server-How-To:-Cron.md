## 1. Introduction To Cron
Cron is a software utility in Unix-like computer operating systems. More precisely t is a time based job-scheduler which runs a specified script periodically at fixed times, dates, or intervals.

Cron is driven by a so-called crontab or cron table file. This is a configuration file that specifies shell commands to run periodically on a given schedule. Each line of the crontab file represents a job and looks like this:

```command
┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ | minute (0 - 59)
│ ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ | hour (0 - 23)
│ │ ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ | day of month (1 - 31)
│ │ │ ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ | month (1 - 12)
│ │ │ │ ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ | day of week (0 - 6) (Sunday to Saturday) [7 is also Sunday on some systems]
│ │ │ │ │
X X X X X  [command to execute]
```

See also: https://github.bus.zalan.do/cm-email-tech/Projects/wiki/Server-workshop - 11. Cron

## 2. Cron Job Examples

```command
Snippet-Overview:
0 10-18 * * 1-5 php /home/cmay/html/snippet-overview/application/serialization/snippet_html_serialization.php

Template-Overview:
0 0 * * * mysqldump -uroot -XXX¹ template_overview > /var/www/html/template-overview/backup/backup_template-overview_$(date +\%Y\%m\%d-\%H\%M\%S).sql

¹ Password here
```

#### Snippet-Overview:

'php /home/may/html/snippet-overview/application/serialization/snippet_html_serialization.php' is the command to run the PHP script. This command is executed every full hour between 10 am and 6 pm from Monday to Friday (all statements included). The exact wording for '0 10-18 * * 1-5' would be "At minute 0 past every hour from 10 through 18 on every day-of-week from Monday through Friday.".
#### Template-Overview:

'mysqldump -uroot -p2bsPkQTWLFCuKS template_overview > /var/www/html/template-overview/backup/backup_template-overview_$(date +\%Y\%m\%d-\%H\%M\%S).sql' is the specific command in this case. This command is executed every day at 12 am. The exact wording for '0 0 * * *' would be "At 00:00.".

## 3. Add, Delete & Modify Cron Jobs

To add, delete or change cron jobs type in the following commands (as a first step you need to login to the server [https://email-tech.zalando.net/] via putty.exe):

```command
sudo crontab -e
```

The keyword **sudo** just means that you want to execute your command as an administrator. You have to verify with your password. When executing this command for the first time you will be asked which editor you want to use. I would recommend to use vi (**vi**sual editor; the default editor for UNIX based operating systems).

```command
[i]
```

To **i**nsert or edit the content of a file in vi or vim you need to press the **i** key.

```command
[Esc][:][w][q][Enter]
```

To close the file and save all changes you made you need to press the **Esc** key first and then type in **:wq** (: write quit) and confirm with **Enter**. If you just want to have a quick look into a file without changing anything you can open the file with the editor, navigate through it with the **[Arrow]** keys and close the file with **:q** and **Enter**. Use **:q!** **Enter** to discard any changes and quit the file.

## 4. Further Information & References:

**Snippet-Overview:** https://email-tech.zalando.net/snippet-overview/

**Template-Overview:** https://email-tech.zalando.net/template-overview/


https://crontab.guru/
<br>
https://crontab-generator.org/
<br>
https://en.wikipedia.org/wiki/Cron/
<br>
https://github.bus.zalan.do/cm-email-tech/Projects/wiki/Server-workshop/

For any further questions or remarks please contact E-Mail Tech: dm-email-tech@zalando.de