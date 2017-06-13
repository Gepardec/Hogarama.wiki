## REST-Test
We use [Jenkins](https://jenkins-hogarama-57-dev-tools.cloud.itandtel.at/) to daily test the REST-Service which gets the sensor names and the sensor data. Therefore, [bash scripts](https://github.com/Gepardec/Hogarama/tree/master/Jenkins/test/rest) are used.

## Q&A

(Q) Herbert: Why using bash scripts? We can create JUnit tests. Even the generation of the "test client" should be possible.