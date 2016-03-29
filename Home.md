Welcome to the wp-higherpolicing wiki!

## Java 8 JRE
```
add-apt-repository ppa:webupd8team/java
apt-get update
apt-get install oracle-java8-installer
```

## Beats
```
curl https://packages.elasticsearch.org/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb https://packages.elastic.co/beats/apt stable main" |  sudo tee -a /etc/apt/sources.list.d/beats.list
sudo apt-get update && sudo apt-get install filebeat
sudo update-rc.d filebeat defaults 95 10
```

## LogStash
```
wget -qO - https://packages.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb http://packages.elastic.co/logstash/2.2/debian stable main" | sudo tee -a /etc/apt/sources.list
apt-get update && sudo apt-get install logstash
```