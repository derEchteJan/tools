### Static Web Page contents

These files live on the proxy directly so they are always available
and contain a landing page overview of the other services.

Create a local pangolin resource for the redirect

Make sure port doesnt conflict with traefik / pangolin -> change to 8088+

Install an apache2 webserver instance on the proxy

copy these files to the server web root -> scp * root@domain:/var/www/html
