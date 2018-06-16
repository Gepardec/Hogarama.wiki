 # Local development

## Configure JBoss
### JBoss-Cli
 `/system-property="mongo.host":add(value="localhost")`

## Connect to database
Bash:

`MONGODB = $(oc get pods -o=custom-columns=NAME:.metadata.name -l name=mongodb --no-headers=true)`
`oc port-forward $MONGODB 27017`

PowerShell:

`$MONGODB = oc get pods -o=custom-columns=NAME:.metadata.name -l name=mongodb --no-headers=true`
`oc port-forward $MONGODB 27017`