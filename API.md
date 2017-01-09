# DSpay API definitions

These are all possible requests to the DSpay API and their returned data. 
 
In all request the  
\<web_domain> is `dspay.scheppersmechelen.be`  
\<api_domain> is `api.dspay.scheppersmechelen.be`  

And for testing purposes:  
\<web_domain> is `dspay.ubipo.net`  
\<api_domain> is `api.dspay.ubipo.net`  

## Getting an api key
To request a new api key for your app send a POST request with:

Url: `web_domain/api/key[?silent=<silent>]`  
Data in JSON:
```
{
    "appname": <appname>,
    ["icon": <icon_url>,]
    ["callback_url": <callback_url>]
}
```
Were:  
\<silent>: `boolean` If yes the server returns just the api key and expects an already logged-in user.  
\<appname>: `string` Name of the app requesting an api key.  
\<icon_url>: `string` Url to the icon for the app requesting an api key.
\<callback_url>: `string` Url to If null, the page will change 

Returns:
Login page
Data:
{
    "api_key": <api_key>,
}

## Requesting a payment

Get request:

Url: <api_domain>/payment
Data:
{
    "api_key": <api_key>,
    "value": "<value>",
    “description”: “<description>”
}

Returns:
Data:

{
    "status": <return_status>,
}
