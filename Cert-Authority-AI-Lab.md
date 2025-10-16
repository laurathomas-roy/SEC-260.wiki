# Cert Authority AI Lab

For this assignment, we configured our CA, creating keys between the webSrv and CASrv, signing/verifying signatures, and sending the appropriate documents. We were prompted to AI-generate the steps to do so, I have modified these steps to my own wording and understanding.

# Assignment Procedure

### User creation

- Create user and password

`sudo useradd -m Laura && sudo passwd Laura`

- Add user to wheel group

`sudo usermod -aG wheel Laura`

- Change root password

- Change system's hostname

`sudo hostnamectl set-hostname Thomas-RoyVM`

- exit!

### Generating Private Keys for Both Hosts

Starting on web server, generate an RSA private key for the web server

`openssl genrsa -out websrv.key 2048`

Do the same on the CA server:

`openssl genrsa -out ca.key 2048`

### Create the CA!

Generate the CA's self-signed root cert (valid for a year)

`openssl req -new -x509 -key ca.key -out cacert.pem -days 365`

Enter the information when prompted, marking the ON, OU, and CN as **Joyce310**.

### Generate Cert Request on the Web Server

Create a cert signing request (CSR)

`openssl req -new -key websrv.key -out websrv.csr`

> this will create a new cert request using the webserver's private key

Input the same information as put in the CA when prompted. (no need for a challenge PW)

### Securely Transfer CSR to CA

Going from the Web Server to the CA, use scp to securely copy the CSR file

`scp websrv.csr root@<CA_IP_ADDRESS>:/root/`

### Sign the Cert on CA

`openssl x509 -req -in websrv.csr -CA cacert.pem -CAkey ca.key -CAcreateserial -out websrv.crt -days 365`

### Transfer Signed Cert to Web Server

Copy the signed cert back to the web server securely.

`scp websrv.crt root@<WEBSERVER_IP_ADDRESS>:/root/`

### Verify Creation/Proper Configuration

Run cat cmds to verify (CA cert, WebSvr private key, WebSvr signed cert)

`cat cacert.pem`

`cat websrv.key`

`cat websrv.crt`

My PKI should look like this now:

Host 1 (Web Server):

websrv.key: Private key for web server
websrv.csr: Certificate signing request (temporary)
websrv.crt: Signed certificate from CA

Host 2 (Certificate Authority):

ca.key: CA private key
cacert.pem: CA root certificate
cacert.srl: CA serial number file (auto-created)
websrv.csr: Copy of web server's CSR
websrv.crt: Signed certificate (before transfer)

**This concludes my work!**

