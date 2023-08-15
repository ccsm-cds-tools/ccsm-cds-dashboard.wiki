ccsm-cds-dashboard relies on some environment variables. Those environment variables can be set in different ways, for example, in a `.env` file, in system environment settings, or in a Docker config file.

Here is a list of environment variables used by the dashboard:

variable | possible value | description
--- | --- | ---
HTTPS | true / false | Starts the client using http or https
REACT_APP_DEBUG_FHIR | "true" / "false" | Start the client as debug mode or regular client mode. Notice: the value is a string value "true"/"false" not boolean true/false
REACT_APP_CLIENT_ID | | The client ID issued by EHR OAuth Registration. This value is used during SMART App Launch
REACT_APP_REDIRECT_URI | | The redirect URL registered in EHR OAuth Registration. This value is used during SMART App Launch
REACT_APP_SMART_SCOPE | | The scopes requested by dashboard for this launch. The requested scopes shall not be broader than the scopes registered in EHR OAuth Registration. This value is used during SMART App Launch

Attached is a sample `.env` file. 
[sample_env.txt](https://github.com/ccsm-cds-tools/ccsm-cds-dashboard/files/11971247/sample_env.txt)



