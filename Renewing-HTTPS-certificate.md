(Directions from https://groups.google.com/d/msg/ccm-admins/_9_mS3jEmXA/VrR-TbKLAAAJ)

```
~/gitting$ sudo nginx -s stop
~/gitting$ ./certbot-auto certonly -d live.cubing.net
...
IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at
   /etc/letsencrypt/live/live.cubing.net/fullchain.pem. Your cert will
   expire on 2016-09-23. To obtain a new or tweaked version of this
   certificate in the future, simply run certbot-auto again. To
   non-interactively renew *all* of your certificates, run
   "certbot-auto renew"
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
   Donating to EFF:                    https://eff.org/donate-le
~/gitting$ sudo nginx

```