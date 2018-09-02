# REST API for the NEXYBIT Platform

# Getting Started

### API-KEY API
* API KEY
  * [Api Key List](https://github.com/nexybit/openapi/wiki/OpenAPI-API-KEY#api-key-list)
  * [Api Key Create](https://github.com/nexybit/openapi/wiki/OpenAPI-API-KEY#api-key-create)
  * [Api Key Update](https://github.com/nexybit/openapi/wiki/OpenAPI-API-KEY#api-key-update)
  * [Api Key Delete](https://github.com/nexybit/openapi/wiki/OpenAPI-API-KEY#api-key-delete)

# API Endpoints

## Api Key List

### Request
**URL**
* GET https://backend.nexybit.com/api/v1/apiKey

**HEADER**
* authorization 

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
* authorization 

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
* authorization 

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
* authorization 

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