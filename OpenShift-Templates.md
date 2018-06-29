# OpenShift Templates

## How to create templates from an existing project (per component):

Save the deployment config:

    oc export dc/name_of_the_deployment_config --as-template=name_of_the_deployment_config > name_of_the_deployment_config_template.yaml # ---> Deployment configuration template

Save the service config:

    oc export svc/name_of_the_service_config --as-template=name_of_the_service_config > name_of_the_service_config_template.yaml # ---> Service configuration template

Save the persistent volume claim:

    oc export pvc/name_of_the_persistent_volume_claim --as-template=name_of_the_persistent_volume_claim > name_of_the_persistent_volume_claim_template.yaml # --> Persistent volume claim template

You should delete the annotation tag and the volumname (It will be generated)

Save the routes:

    oc export route/name_of_the_route--as-template=name_of_the_route > name_of_the_route_template.yaml # --> Route template

You should delete the host (It will be generated)

Save the secrets:

    oc export secret --as-template=name_of_the_secret > name_of_the_secret_template.yaml

Save the buildconfigs:
    oc export bc/name_of_the_bc --as-template=name_of_the_bc > name_of_the_bc_template.yaml

Save the imagestreams:
    oc export is/name_of_the_is --as-template=name_of_the_is > name_of_the_is_temaplte.yaml

## How to create a full-template from an existing project: (You should change the project!)

    oc export svc,dc,pvc,secret,route,is --as-template=name_of_the_template > name_of_the_template.yaml

How can you create a project from a template:

    oc create -f name_of_the_template_file.yaml -n name_of_the_project

## How to create a new hogarama instance from a template:

Create a new project

`OPENSHIFT_TOKEN=$(oc whoami -t)`

`oc process -f ${HOGARAMA_HOME}/template/hogarama_template_with_routes.yaml STAGE=your-instance-name OPENSHIFT_AUTH_TOKEN=$OPENSHIFT_TOKEN | oc create -f -`

## Credentials

Credentials (e.g. AMQ username and passwd) will be generated when you deploy a template.
You can look them up in environment variables (deployment config).
