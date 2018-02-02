## REST-Test
We use [Jenkins](https://jenkins-hogarama-57-dev-tools.cloud.itandtel.at/) to daily test the REST-Service which gets the sensor names and the sensor data. Therefore, [bash scripts](https://github.com/Gepardec/Hogarama/tree/master/Jenkins/test/rest) are used.

# Jenkins Pipelines

The pipeline build config is available at:
https://github.com/Gepardec/Hogarama/blob/master/Templates/bc/pipelines/release-pipeline.yaml

For further information about pipeline builds please c.f.:
https://docs.openshift.com/container-platform/3.5/install_config/configuring_pipeline_execution.html