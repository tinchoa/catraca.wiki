# Basic installing

The installation process was done in an Ubuntu server 16.04 amd64:


##  Add Public Key Authentication
To generate a new key pair, enter the following command at the terminal of your local machine (ie. your computer):

`ssh-keygen`

Assuming your local user is called "localuser", you will see output that looks like the following:

    ssh-keygen output
    Generating public/private rsa key pair.
    Enter file in which to save the key (/Users/localuser/.ssh/id_rsa):
    Hit return to accept this file name and path (or enter a new name).

Next, you will be prompted for a passphrase to secure the key with. You may either enter a passphrase or leave the passphrase blank.

Note: If you leave the passphrase blank, you will be able to use the private key for authentication without entering a passphrase. If you enter a passphrase, you will need both the private key and the passphrase to log in. Securing your keys with passphrases is more secure, but both methods have their uses and are more secure than basic password authentication.

This generates a private key, id_rsa, and a public key, id_rsa.pub, in the .ssh directory of the localuser's home directory. 

`cat ~/.ssh/id_rsa.pub`

Copy the public key that appears in the screen, and copy it to your clipboard.

Add Public Key to New Remote User
To enable the use of SSH key to authenticate as the new remote user, you must add the public key to a special file in the user's home directory.

On the server, as the root user, enter the following command to switch to the new user (substitute your own user name):

su - demo
Now you will be in your new user's home directory.

Create a new directory called .ssh and restrict its permissions with the following commands:
    mkdir .ssh
    chmod 700 .ssh

Now open a file in .ssh called authorized_keys with a text editor. We will use nano to edit the file:

    nano .ssh/authorized_keys

Now insert your public key (which should be in your clipboard) by pasting it into the editor.

Hit CTRL-X to exit the file, then Y to save the changes that you made, then ENTER to confirm the file name.

Now restrict the permissions of the authorized_keys file with this command:

    chmod 600 .ssh/authorized_keys

Type this command once to return to the root user:

    exit

restart SSH:

   service ssh restart

## JAVA
Before installing each software is mandatory to install JAVA:

`sudo add-apt-repository -y ppa:webupd8team/java`

You should see the following output:

    gpg: keyring `/tmp/tmpkjrm4mnm/secring.gpg' created
    gpg: keyring `/tmp/tmpkjrm4mnm/pubring.gpg' created
    gpg: requesting key EEA14886 from hkp server keyserver.ubuntu.com
    gpg: /tmp/tmpkjrm4mnm/trustdb.gpg: trustdb created
    gpg: key EEA14886: public key "Launchpad VLC" imported
    gpg: no ultimately trusted keys found
    gpg: Total number processed: 1
    gpg:               imported: 1  (RSA: 1)
    OK

Next, update the metadata of the new repository by running the following command:

`sudo apt-get update`
Once you have finished, run the following command to install JDK 8:

`sudo apt-get install oracle-java8-installer -y`
You can also verify that JDK 8 is installed properly by running the following command:

`sudo java -version`
You should see the output something like this:

    java version "1.8.0_66"
    Java(TM) SE Runtime Environment (build 1.8.0_66-b17)
    Java HotSpot(TM) 64-Bit Server VM (build 25.66-b17, mixed mode)


In CATRACA, [Apache Kafka](https://kafka.apache.org) acts as a kind of universal pipeline for data. Kafka is a distributed messaging system, originally developed at LinkedIn.

``

In order to install:
* Apache Kafka, please follow this tutorial [Kafka Installation ](https://devops.profitbricks.com/tutorials/install-and-configure-apache-kafka-on-ubuntu-1604-1/)

* Apache Spark [Spark Installation](http://data-flair.training/blogs/install-apache-spark-multi-node-cluster/) 

* Hadoop [Hadoop Installation](http://pingax.com/install-apache-hadoop-ubuntu-cluster-setup/)

* ElasticStack (ElasticSearch, Logstash, Kibana) [ElasticStack Installation](https://www.digitalocean.com/community/tutorials/how-to-install-elasticsearch-logstash-and-kibana-elk-stack-on-ubuntu-14-04) 