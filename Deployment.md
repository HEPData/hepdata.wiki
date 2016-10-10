Note: these are internal instructions for deployment on the CERN Openstack infrastructure. 
_Therefore, unless you're deploying HEPData.net, you may safely ignore this document._

```
# before ssh in to aiadm, then the hepdata-builder machine.
workon hepdata
cdvirtualenv scripts

fab update
fab build
fab -u <user_name> -I deploy
```