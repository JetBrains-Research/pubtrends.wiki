Welcome to the pubtrends wiki!

# Configure https://pubtrends.net

* Domain pubtrends.net is issued by Goddy registrar
* Сonfigured Godaddy with AWS: https://medium.com/quick-code/setting-up-godaddy-domain-and-aws-route-53-with-elastic-beanstalk-within-15-minutes-a0276ff4ea6e
* HTTPS certificate is issued on pubtrends.net machine by let’s encrypt: https://certbot.eff.org/lets-encrypt/ubuntubionic-other
* AWS Load Balancer is configured to redirect HTTP:80 to HTTPS:443, and all the HTTPS traffic to internal target group, which contains single instance.
* Instance is running Gunicorn on port 443 with sertificate created by let’s encrypt.
* Route P53 Hosting zone is configured NS, SPA and A for pubtrends.net, with redirecting all the traffic to load balancer.
* Godaddy is configured to use AWS route p53 name servers for domain resolving.

# Update certificate action https://pubtrends.net

* Change Load Balancer HTTP listener to forwarding to the group http (disable HTTP -> HTTPS forwarding)
* Update let's encrypt certificates using certbot with launching server on port 80
* Update certificate on AWS

# Configure Google search

* Google Search console requires SPF record to be added to go daddy or route53 in this case: https://aws.amazon.com/premiumsupport/knowledge-center/spf-record-mail-provider/
* Added robots.txt and sitemap.xml with Flask
