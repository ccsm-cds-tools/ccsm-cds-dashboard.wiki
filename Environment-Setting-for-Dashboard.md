ccsm-cds-dashboard relies on some environment variables. Those environment variables can be set in different ways, for example, in a `.env` file, in system environment settings, or in a Docker config file.

Here is a list of environment variables used by the dashboard:

variable | possible value | description
--- | --- | ---
HTTPS | true / false | Starts the client using http or https
REACT_APP_DEBUG_FHIR | "true" / "false" | Start the client as debug mode or regular client mode. Notice: the value is a string value "true"/"false" not boolean true/false
REACT_APP_CLIENT_ID | | The client ID issued by EHR OAuth Registration. This value is used during SMART App Launch
REACT_APP_REDIRECT_URI | | The redirect URL registered in EHR OAuth Registration. This value is used during SMART App Launch
REACT_APP_SMART_SCOPE | | The scopes requested by dashboard for this launch. The requested scopes shall not be broader than the scopes registered in EHR OAuth Registration. This value is used during SMART App Launch
REACT_APP_CCSM_EPISODEOFCARE_TYPES | | This is the search value for EpisodeOfCare type search. The value shall be in a string of `[system]\|[code]`. If the environment value is not set, the default value `urn:oid:1.2.840.114350.1.13.284.2.7.4.726668.130\|2` will be used.
REACT_APP_CCSM_OBSERVATION_CATEGORIES | | This is the search value for Observation category search. The value shall be a string of semicolon seperated category codes. If the environment value is not set, the default value `laboratory;obstetrics-gynecology;smartdata` will be used.
REACT_APP_DEBUG_FHIR | "true" / "false" | Start the client as debug mode or regular client mode. Notice: the value is a string value 
REACT_APP_LOGGER_ENABLED | "true" / "false" | Activate the logging module in the Dashboard Application. The logging service should be  separately running to receive the requests.
REACT_APP_LOGGER_HOST | URL | Server address of the logging service 
REACT_APP_LOGGER_PORT | Number | Port number of the logging service

Attached is a sample `.env` file. 
[sample_env.txt](https://github.com/ccsm-cds-tools/ccsm-cds-dashboard/files/11971247/sample_env.txt)



