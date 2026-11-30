# Backup databses

Using this you can backup your databases and copy them to a remote host

+ put it in `crontab -e`
```sh
0 1 * * * /usr/bin/python3 /home/hojat/rigan/backup/backup_daily_cityname.py >> /var/project_backups/cron.log 2>&1
```

+ Copy backups to remote host using rsync
```sh
rsync -az --inplace --partial --append-verify -e "ssh -T -c aes128-ctr -o Compression=no -x" src/ user@192.168.1.X:/path/
```

## Scope and operational considerations

This directory contains backup-related notes and examples. The procedure above illustrates scheduling a Python backup script with cron and transferring backup files to a remote host with rsync.

Before adapting the example:

- Confirm that the backup script completes successfully and that its exit status is monitored.
- Protect backup files and SSH credentials, and restrict access on both source and destination systems.
- Test restoration periodically; a successful copy alone does not prove that a backup is recoverable.
- Review retention, encryption, permissions, and available destination capacity for your environment.

The original commands and paths are retained as written; replace environment-specific values only when applying the procedure to your own systems.
