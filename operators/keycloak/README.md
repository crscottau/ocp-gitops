# Keycloak

## Links

[https://docs.redhat.com/en/documentation/red_hat_build_of_keycloak/24.0/html/operator_guide/basic-deployment-#basic-deployment-performing-a-basic-red-hat-build-of-keycloak-deployment]

[https://cloudnative-pg.io/docs/1.28/bootstrap#bootstrap-an-empty-cluster-initdb]

## Database

Requires the Cloudnative PG Operator to be installed

The `keycloak-cnpg.yaml` manifest creates the CNPG database cluster

A secret (named `<keycloak-cluster>-app`) containing the details of the connection including the host name, username and password is automatically created and can be passed into the Keycloak manifest.

## Install the operator 

Currently the keycloak operator needs to be installed in the namespace where the Keycloak instance is to be created. Only one instance of the operator and hence instance can be installed in a cluster.

## Keycloak instance

Create the instance referencing the DB details from the CNPG created secret.

The `hostname` field can be left out to create a default route.

The initial admin username and password wil lbe in a secret named similarly to: `keycloak-initial-admin`.

## Advanced

### Creating the database from a backup


