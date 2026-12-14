# GitOps applications

## sync-wave 0

## sync-wave 10

Need to manually create the CA root certificate once the namesapce has been created.

```bash
oc apply -f /home/crscott/Documents/prog/openshift/ocp-gitops/operators/cert-manager-operator/overlays/sno/cert-manager-ca-root-secret.yaml
```


catalogues.yaml - Catalogue IDMS and ITMS
cert-manager-operator.yaml
general-config.yaml (might move this to a later wave, if something else updates the console plugins)

## sync-wave 20

NFS provisioner

## sync-wave 30

cloudnative-pg.yaml - CNPG operator and Barman cloud plugin