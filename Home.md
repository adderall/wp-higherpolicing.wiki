Welcome to the wp-higherpolicing wiki!

## Java 8 JRE
```
add-apt-repository ppa:webupd8team/java
apt-get update
apt-get install oracle-java8-installer
```

## LogStash
```
wget -qO - https://packages.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb http://packages.elastic.co/logstash/2.2/debian stable main" | sudo tee -a /etc/apt/sources.list
apt-get update && sudo apt-get install logstash
```