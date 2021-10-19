# 1.configure apache to use ssl certificates.
   * open /etc/apache2/ssl-global.conf
   * change patch to certificates

   ````apache
        #   Server Certificate:
        #   Point SSLCertificateFile at a PEM encoded certificate.  If
        #   the certificate is encrypted, then you will be prompted for a
        #   pass phrase.  Note that a kill -HUP will prompt again.  Keep
        #   in mind that if you have both an RSA and a DSA certificate you
        #   can configure both in parallel (to also allow the use of DSA
        #   ciphers, etc.)

        SSLCertificateFile /path/to/your/cert.pem

        #   Server Private Key:
        #   If the key is not combined with the certificate, use this
        #   directive to point at the key file.  Keep in mind that if
        #   you've both a RSA and a DSA private key you can configure
        #   both in parallel (to also allow the use of DSA ciphers, etc.)
        SSLCertificateKeyFile /path/to/your/privkey.pem


        #   Server Certificate Chain:
        #   Point SSLCertificateChainFile at a file containing the
        #   concatenation of PEM encoded intermediate CA
        #   certificates which form the certificate chain for the
        #   server certificate. Alternatively the referenced file
        #   can be the same as SSLCertificateFile when the CA
        #   certificates are directly appended to the server
        #   certificate for convinience.
        SSLCertificateChainFile /path/to/your/fullchain.pem


   ````

# 2. Force all connections to be secure
   * open /etc/apache2/default-server.conf
   * add following
   ```apache
   <VirtualHost *:80>
      ServerName <your domain name like example.com>
      DocumentRoot /srv/www/htdocs
      Redirect permanent / https://<your domain name like example.com>/
   </VirtualHost>
   DocumentRoot "/srv/www/htdocs"
   <VirtualHost _default_:443>
      ServerName <your domain name like example.com>
      DocumentRoot "/srv/www/htdocs"
      SSLEngine On
    </VirtualHost>

   ```
 # 3. Restart apache
   ````bash
   systemctl restart apache2
   ````