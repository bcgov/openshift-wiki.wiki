Author: Leo Lou (DataBC)

# API Management Services.
 
## Current gateway status
* APIs already behind GW https://catalogue.data.gov.bc.ca/dataset?tags=API
* BCGOV API registry (API published under OpenAPI Specs) https://catalogue.data.gov.bc.ca/group/bc-government-api-registry
* enabled for wildcard TLS+SNI for ```*.api.gov.bc.ca```
* current Gateway backend - Kong (https://github.com/kong/kong) API gateway 
  * Used for common logic like rate-limit, app2app authentication like apiKeys, token, keycloak oidc.etc
  * Current Kong Cluster version=> kong-ce.0.14.1
* it's built as microservices architecture and all components are open sourced
here is the lists of all repos 
https://github.com/bcgov?utf8=%E2%9C%93&q=gwa&type=&language=

## Service overview
* https://github.com/bcgov/gwa/wiki/Developer-Guide
* https://catalogue.data.gov.bc.ca/dataset/api-gateway-administration

## OpenAPI specs 3+
Published https://github.com/bcgov/api-specs
 
## Samples
* DataBC demo, this site https://data.gov.bc.ca/ is entirely driven by API https://dbcfeeds.api.gov.bc.ca/ no db backend
* external client production API https://www.workbc.ca/api, WorkBC manage and host their own API but proxy via our gateway for common features like ratelimit, SSL,
 
## Hooks with OCP/OKD
* current Kong cluster is running parallel with OCP Kamloops cluster in Zone D plus RRDNS across from Kamloops/Calgary Datacenter
* backend API, you can host your API anywhere, e.g. OCP Kamloops cluster
* Kong Cluster Production is running on a mixed of RHEL VMs and Physical Servers across from Kamloops and Calgary datacenter.
 
## Roadmap and future development,
* [Development Status, Bugs Reports, New Feature Requests](https://github.com/bcgov/gwa#boards?repos=78794616,135350893,135510604,135498841) on Github ([ZenHub](https://chrome.google.com/webstore/detail/zenhub-for-github/ogcgkffhplmphkaahpmffcafajaocjbd) extension required for KANBAN) 
* IP Anonymous for API/Pods behind Gateway 
* PROXY_PROTOCOL support on OCP/OKD