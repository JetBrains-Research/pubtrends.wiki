Welcome to the pubtrends wiki!

# Configure domain

* Domain pubtrends.net is issued by Goddy registrar
* Сonfigured Godaddy with AWS: https://medium.com/quick-code/setting-up-godaddy-domain-and-aws-route-53-with-elastic-beanstalk-within-15-minutes-a0276ff4ea6e
* HTTPS certificate is issued on pubtrends.net machine by let’s encrypt: https://certbot.eff.org/lets-encrypt/ubuntubionic-other
* AWS Load Balancer is configured to redirect HTTP:80 to HTTPS:443, and all the HTTPS traffic to internal target group, which contains single instance.
* Instance is running Gunicorn on port 443 with sertificate created by let’s encrypt.
* Route P53 Hosting zone is configured NS, SPA and A for pubtrends.net, with redirecting all the traffic to load balancer.
* Godaddy is configured to use AWS route p53 name servers for domain resolving.

# Update certificate action

* Change Load Balancer HTTP listener to forwarding to the group http (disable HTTP -> HTTPS forwarding)
* Update let's encrypt certificates using certbot with launching server on port 80
* Update certificate on AWS: `sudo certbot certonly --standalone`

# Configure Google search

* Google Search console requires SPF record to be added to go daddy or route53 in this case: https://aws.amazon.com/premiumsupport/knowledge-center/spf-record-mail-provider/
* Added robots.txt and sitemap.xml with Flask


# Migrate Postgresql database between instances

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
