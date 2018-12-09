Setting up the server
* https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-18-04

```
Set up couchdb user: https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04
```

```
mkdir /etc/couchdb/cert
cd /etc/couchdb/cert
openssl genrsa > privkey.pem
openssl req -new -x509 -key privkey.pem -out couchdb.pem -days 1095
chmod 600 privkey.pem couchdb.pem
chown couchdb privkey.pem couchdb.pem

```

```
// Installing Docker
// https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce-1
sudo apt-get update
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
sudo apt-get update
sudo apt-get install docker-ce
sudo docker run hello-world

// Installing couchdb docker
// http://docs.couchdb.org/en/2.2.0/install/docker.html
// https://hub.docker.com/_/couchdb/
docker pull couchdb
docker run -p 5984:5984 -p 6984:6984 -d --name forestcover couchdb


```

Then

* Go to http://DATABASEURL:5984/_utils/#setup
* Create admin user/pass

* --> Config
* --> CORS
* --> Enable CORS

* --> Main config
   * --> couch_peruser 
      * --> enable : true
   * --> daemons
       * httpd: {couch_httpd, start_link, [https]}
   * ssl (https://wiki.apache.org/couchdb/How_to_enable_SSL; http://docs.couchdb.org/en/stable/config/http.html)
       * enable : true
       * cert_file = /full/path/to/server_cert.pem
       * key_file = /full/path/to/server_key.pem
   
Also set up CORS - allowable domains (?)
