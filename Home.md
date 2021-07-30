Welcome to the pubtrends configuration wiki!

# Domain configuration

* Domain pubtrends.net is issued by Godaddy registrar
* Сonfigured Godaddy with AWS by the [instructions](https://medium.com/quick-code/setting-up-godaddy-domain-and-aws-route-53-with-elastic-beanstalk-within-15-minutes-a0276ff4ea6e)
* HTTPS certificate is issued on pubtrends.net machine by [let’s encrypt](https://certbot.eff.org/lets-encrypt/ubuntubionic-other)
* AWS Load Balancer is configured to redirect HTTP:80 to HTTPS:443, and all the HTTPS traffic to internal target group, which contains single instance.
* Instance is running Gunicorn on port 443 with certificate created by let’s encrypt.
* Route P53 Hosting zone is configured NS, SPA and A for pubtrends.net, with redirecting all the traffic to load balancer.
* Godaddy is configured to use AWS route p53 name servers for domain resolving.

# Updating SSL certificate
* Remove or disable HTTP -> HTTPS forwarding in Load Balancer Listeners
* Add Listener for HTTP to http group forwarding
* Update let's encrypt certificates using certbot with launching server on port 80: `sudo certbot certonly --standalone`
* Copy files `/etc/letsencrypt/live/pubtrends.net/*` to `~/.pubtrends/ssl`
```
  sudo cp /etc/letsencrypt/live/pubtrends.net/cert.pem ~/.pubtrends/ssl/
  sudo cp /etc/letsencrypt/live/pubtrends.net/chain.pem ~/.pubtrends/ssl/
  sudo cp /etc/letsencrypt/live/pubtrends.net/fullchain.pem ~/.pubtrends/ssl/
  sudo cp /etc/letsencrypt/live/pubtrends.net/privkey.pem ~/.pubtrends/ssl/
```
* Add new certificate on AWS (ACM)
* Restore HTTP to HTTPS redirect
* Re-add HTTPS forwarding to https group using new certificate
* Launch the service with docker-compose

# Google search configuration
* Google Search console [requires](https://aws.amazon.com/premiumsupport/knowledge-center/spf-record-mail-provider/) SPF record to be added to Godaddy or route53
* Added `robots.txt` and `sitemap.xml` with Flask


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