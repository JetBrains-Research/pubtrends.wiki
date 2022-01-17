Welcome to the pubtrends configuration wiki!

# Domain configuration
* Сonfigured Godaddy with AWS by the [instructions](https://medium.com/quick-code/setting-up-godaddy-domain-and-aws-route-53-with-elastic-beanstalk-within-15-minutes-a0276ff4ea6e) (route53 hosted zone and Godaddy DNS)

# SSL certificate
* HTTPS certificate is issued for pubtrends.net by [let’s encrypt](https://certbot.eff.org/lets-encrypt/ubuntubionic-other)
* Nginx is [configured](https://www.nginx.com/blog/using-free-ssltls-certificates-from-lets-encrypt-with-nginx/) with certbot to serve https traffic 
* Use crontab to renew certificates automatically
* Configure nginx to proxy traffic to port 8888




# Google search configuration
* Google Search console [requires](https://aws.amazon.com/premiumsupport/knowledge-center/spf-record-mail-provider/) SPF record to be added to Godaddy or route53
* Added `robots.txt` and `sitemap.xml`


# Migration Postgresql database between instances
1. Dump DB to file locally on the source machine
    ```
    pg_dump -h localhost -p 5432 -U biolabs -f pubtrendsdb -Z 9 -F d -j 4 pubtrends
    ```
2. Sync file between servers
    ```
    rsync -aivz --progress -e "ssh -i ssh_key.pem -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" \
         user@host:/home/user/pubtrendsdb <local_path>
    ```

3. On the target machine restore DB from file
    ```
    pg_restore -h localhost -p 5432  -U biolabs -C -d pubtrends -F d <local_path>
    ```