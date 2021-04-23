# Apache Kafka in Hogarama
This page is intended to gather some information for Kafka in Hogarama. It is for internal use of the Learning Friday Kafka team.

## Connect to OpenShift Kafka from local host

See https://strimzi.io/blog/2019/04/30/accessing-kafka-part-3/ for explanation.
```
oc login XXXXXXX
oc project kafka
oc extract secret/gepardec-kafka-cluster-cluster-ca-cert --keys=ca.crt --to=- > ca.crt
kafka-console-consumer --bootstrap-server https://gepardec-kafka-cluster-kafka-bootstrap-kafka.apps.p.aws.ocp.gepardec.com:443 --topic habarama --consumer-property security.protocol=SSL --consumer-property ssl.truststore.password=password --consumer-property ssl.truststore.location=./truststore.jks --from-beginning
```
