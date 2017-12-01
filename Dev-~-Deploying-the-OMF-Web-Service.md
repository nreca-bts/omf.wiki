Please note that these instructions in this document might refer to omf.coop-specific directories, hosts, etc.

### Dev Deployment 

See the [Developer Documentation](https://github.com/dpinney/omf/wiki/Dev-~-Installation-Instructions).

### Production Quick Update

1. `ssh watt` to get to the machine.
2. sudo su to become root.
3. cd /omf/
4. ./cloudDeploy.sh

### Production Deployment

1. Bring up an Ubuntu machine.

2. First, complete the [developer installation](https://github.com/dpinney/omf/wiki/Dev-~-Installation-Instructions) production server.

3. Enable the service by copying /omf/omf.service to /lib/systemd/system.

4. Add the SSL certificates to /omf/omf/omfDevCert.pem and /omf/omf/omfDevKey.pem.

5. Add the emailCredentials.key to /omf/omf/ (ask David for it).

6. Start the service by running `systemctl start omf`

### SSL Certificate Regeneration

When a cert expires, it needs to be "regenerated" according to Gandi's terminology. This just means doing the certificate signing process again. To do this:

1. Create a key pair with `openssl genrsa -des3 -out sslCert_KEY.pem 4096`
2. CSR request creation with `openssl req -new -key .\sslCert_KEY.pem -out sslCert_CSR.pem`
3. Upload CSR text to gandi. Do their email verification. Download completed cert as sslCert_CERT.cert and chain of vertification as sslCert_CHAIN.pem.
4. Translate cert to pem format: `openssl x509 -in sslCert_CERT.crt -out sslCert_CERT.der -outform DER; openssl x509 -in sslCert_CERT.der -inform DER -out sslCert_CERT.pem -outform PEM`.
5. Put on AWS [via their web interface](http://docs.aws.amazon.com/ElasticLoadBalancing/latest/DeveloperGuide/elb-update-ssl-cert.html). By the way, you can also use their awscli tool to do CRUD tasks to the certs. There's no web interface for those.

Note that updates can now (as of June 2016) be done without regeneration. Just upload a new cert .pem (downloadable from GANDI) and include the private key .pem (David has it) to AWS EC2 Elastic Load Balancer and you're done.