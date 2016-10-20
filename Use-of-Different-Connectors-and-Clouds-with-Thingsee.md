This page points to instructions and examples for "How to configure Thingsee One to use different cloud backends".

Current Thingsee SDK contains support for following clouds:
 * Thingsee; Thingsee Dashboard at "[https://app.thingsee.com/](https://app.thingsee.com/)".
 * Kii; Thingsee Tracker with Kii Cloud at "[https://github.com/jkivilin/thingsee-tracker-on-kii-cloud-demo](https://github.com/jkivilin/thingsee-tracker-on-kii-cloud-demo)".
 * Initial State Cloud; Instructions for connecting your Thingsee to Initial State at "[https://thingsee.com/initialstate-dashboard](https://thingsee.com/initialstate-dashboard)" and "[https://thingsee.zendesk.com/hc/en-us/articles/207655059](https://thingsee.zendesk.com/hc/en-us/articles/207655059)".
 * Meshblu

Selection of Cloud Connector is controlled with CLOUD.JSN file on SDcard, using "connectorName" identifier in "connectors" array. List of supported connectorNames:
 * "Thingsee Cloud" - "[https://app.thingsee.com/](https://app.thingsee.com/)".
 * "Kii Cloud" - "[https://kii.com/](https://kii.com/)".
 * "Initial State Cloud" - "[https://initialstate.com/](https://initialstate.com/)".
 * "Meshblu Cloud" - "[https://octoblu.com/](https://octoblu.com/)".