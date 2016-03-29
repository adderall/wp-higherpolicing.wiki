Welcome to the wp-higherpolicing wiki!

## Java 8 JRE
```
add-apt-repository ppa:webupd8team/java
apt-get update
apt-get install oracle-java8-installer
```

## ElasticSearch
```
curl -L -O https://download.elastic.co/elasticsearch/elasticsearch/elasticsearch-2.2.0.deb
dpkg -i elasticsearch-2.2.0.deb
/etc/init.d/elasticsearch start
```

## LogStash
```
wget -qO - https://packages.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb http://packages.elastic.co/logstash/2.2/debian stable main" | sudo tee -a /etc/apt/sources.list
apt-get update && sudo apt-get install logstash
```