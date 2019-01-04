# REST API for the NEXYBIT Platform

# Getting Started

### API-KEY API
* API KEY
  * [Login](https://github.com/nexybit/openapi/wiki/OpenAPI-API-KEY#login)
  * [Api Key List](https://github.com/nexybit/openapi/wiki/OpenAPI-API-KEY#api-key-list)
  * [Api Key Create](https://github.com/nexybit/openapi/wiki/OpenAPI-API-KEY#api-key-create)
  * [Api Key Update](https://github.com/nexybit/openapi/wiki/OpenAPI-API-KEY#api-key-update)
  * [Api Key Delete](https://github.com/nexybit/openapi/wiki/OpenAPI-API-KEY#api-key-delete)

# API Endpoints

## Login

### Request
**URL**
* POST https://backend.nexybit.com/auth/authenticate

**HEADER**

**BODY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
username | String | username | M |-
password | String | password | M |-
otp_verification_code | String | otp code | O |-

**Request URL Example**
<pre><code>https://backend.nexybit.com/auth/authenticate/code></pre>

### Response
Element | Type | Description 
--------|------|------------
content | Object | 
content.refresh_token | String | refresh_token
content.access_token | String | access_token
content.token_type | String | token_type
content.expires_in | long | expires_in
content.scope | String | scope
content.jti | String | jti

<pre><code>{
	"status":200,
	"message":"OK",
	"timestamp":1540890478799,
	"content":{
		"refresh_token":"eyJhbGciOwerWER3EWRQsInR5cCI6IkpXVCJ9.eyJhdWQiOlsicGF4ZGFxcmVzb3VyY2UiXSwidXNlcl9uYW1lIjoiamluZG9saXM4NiIsInNjb3BlIjpbInJlYWQiLCJ3cml0ZSJdLCADFIKSDJAFKWwOTI3Ni03NDM2LTRkNzktOTFmZS02MDgwZjc3MjEzM2EiLCJhY3RpdmUiOnRydWUsImV4cCI6MTU0MTQ5NTI3OCwiYXV0aG9yaXRpZXMiOlsiVVNFUiIsWERSDFSAGESwianRpIjoiMGJjZjRkYTYtYTk4ZC00YjZjLTg4NjEtNmI1MzQwYjRkODU4IiwiY2xpZW50X2lkIjoicGF4ZGFxLWZ1dHVyZSJ9.V5hDfarKsH-GIS5f5QWEQERHGVWRfVZf9WU",
		"access_token":"eyJhbGciOiSFSAFDQERCJ9.eyJhdWQiOlsicGF4ZGFxcmVzb3VyY2UiXSwidXNlcl9uYW1lIjoiamluZG9saXM4NiIsInNjb3BlIjpbInJlYWQiLCJ3cml0ZSJdLCJhY3RpdmUiOnRydWUsImV4cCITREWDFSGXV0aG9yaXRpZXMiOlsiVVNFUiIsIlBBUlRORVIiXSwianRpIjoiOGUwMDkyNzYtNzQzNi00ZDc5LTkxZmUtNjA4MGY3NzIxMzNhASDFSADFAF4ZGFxLWZ1dHVyZSJ9.igUeEmspMMGxvrgOvirQbkfaldsh32HlXvMDhPRHOA0",
		"token_type":"bearer",
		"expires_in":35999,
		"scope":"read write",
		"jti":"8e009276-7436-4d79-91fe-3045f1983903a"
	}	
}</code></pre>

***

## Api Key List

### Request
**URL**
* GET https://backend.nexybit.com/api/v1/apiKey

**HEADER**
* authorization ("Bearer " + access_token(Login Api))

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
-|-|-|-|-

**Request URL Example**
<pre><code>https://backend.nexybit.com/api/v1/apiKey</code></pre>

### Response
Element | Type | Description 
--------|------|------------
content | Object | 
content.seq | Long | seq
content.access_key | String | access_key
content.enabled | boolean | enabled
content.endedAt | long | apikey endtime

<pre><code>{
    "status": 200,
    "message": "ok",
    "timestamp": 1534927202696,
    "content": [
        {
            "seq": 9,
            "access_key": "9AA53984E2B01C100AE01BD83D41AD4C0006250F384CE3F0",
            "enabled": true,
            "ended_at": 1551367688000
        },
        ...
    ]
}</code></pre>

***

## Api Key Create

### Request
**URL**
* POST https://backend.nexybit.com/api/v1/apiKey

**HEADER**
* authorization ("Bearer " + access_token(Login Api))

**BODY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
password | String | password | M | 
code | String | otp code | M | 

**Request URL Example**
<pre><code>https://backend.nexybit.com/api/v1/apiKey</code></pre>

### Response
Element | Type | Description 
--------|------|------------
content | Object | 
content.access_key | String | access_key
content.secret_key | String | secret_key

<pre><code>{
    "status": 200,
    "message": "ok",
    "timestamp": 1534915215772,
    "content": {
        "access_key": "9AA53984E2B01C100AE01BD83D41AD4C0006250F384CE3F0",
        "secret_key": "0424423D8B29989EFEACD1BDF878F4BF1B0885FF05461577"
    }
}</code></pre>

***

## Api Key Update

### Request
**URL**
* POST https://backend.nexybit.com/api/v1/apiKey/{seq}

**HEADER**
* authorization ("Bearer " + access_token(Login Api))

**PATH VARIABLE**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
seq | Long | seq | M | 

**BODY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
password | String | password | M | 
code | String | otp code | M | 
enabled | boolean | enabled | O | true/false 

**Request URL Example**
<pre><code>https://backend.nexybit.com/api/v1/apiKey/1</code></pre>

### Response
Element | Type | Description 
--------|------|------------
content | Object | 

<pre><code>{
    "status": 200,
    "message": "ok",
    "timestamp": 1534927912153,
    "content": null
}</code></pre>

***

## Api Key Delete

### Request
**URL**
* DELETE https://backend.nexybit.com/api/v1/apiKey/{seq}

**HEADER**
* authorization ("Bearer " + access_token(Login Api))

**PATH VARIABLE**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
seq | Long | seq | M | 

**BODY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
password | String | password | M | 
code | String | otp code | M | 

**Request URL Example**
<pre><code>https://backend.nexybit.com/api/v1/apiKey/1</code></pre>

### Response
Element | Type | Description 
--------|------|------------
content | Object | 

<pre><code>{
    "status": 200,
    "message": "ok",
    "timestamp": 1534927912153,
    "content": null
}</code></pre>