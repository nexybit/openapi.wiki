# REST API for the NEXYBIT Platform

# Getting Started

### Exchange API
* Account
  * [Account List](https://github.com/nexybit/openapi/wiki/OpenAPI---Spot#account-list)
* Order
  * [OpenOrder List](https://github.com/nexybit/openapi/wiki/OpenAPI---Spot#openorder-list)
  * [OrderHistory List](https://github.com/nexybit/openapi/wiki/OpenAPI---Spot#orderhistory-list)
  * [Create Order](https://github.com/nexybit/openapi/wiki/OpenAPI---Spot#create-order)
  * [Cancel Order](https://github.com/nexybit/openapi/wiki/OpenAPI---Spot#cancel-order)

### Quotation API
* Depth
  * [Depth List](https://github.com/nexybit/openapi/wiki/OpenAPI---Spot#depth-list)
* Quotes
  * [Quotes List](https://github.com/nexybit/openapi/wiki/OpenAPI---Spot#quotes-list)
* Symbol
  * [Market List](https://github.com/nexybit/openapi/wiki/OpenAPI---Spot#market-list)
  * [Symbol List](https://github.com/nexybit/openapi/wiki/OpenAPI---Spot#symbol-list)
* Ticker
  * [Ticker List](https://github.com/nexybit/openapi/wiki/OpenAPI---Spot#ticker-list)

# API Endpoints

*** 

# Exchange API

## Account List

### Request
**URL**
* GET https://api.nexybit.com/api/spot/v1/accounts

**HEADER**
* authorization : (Generate authentication token)

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
-|-|-|-|- 

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/accounts</code></pre>

### Response
Element | Type | Description 
--------|------|------------
account_id | String | account_id
user_id | String | user_id
account_type | String | account_type
currency | String | currency
amount | String | amount
hold_amount | String | hold_amount
btc_exchange_amount | String | btc_exchange_amount
btc_exchange_amount_usd | String | btc_exchange_amount_usd
available_amount | String | available_amount
average_price | String | average_price
btc_value_amount | String | btc_value_amount
last_price | String | last_price
profit | String | profit
profit_rate | String | profit_rate
created_at | Long | created_at
updated_at | Long | updated_at

<pre><code>{
    "BTC": {
        "account_id": "913",
        "user_id": "user",
        "account_type": "02",
        "currency": "BTC",
        "amount": "100.00000000000000000000",
        "hold_amount": "0.00000000000000000000",
        "btc_exchange_amount": "0.00000000000000000000",
        "btc_exchange_amount_usd": "0.0000000000000000000000",
        "available_amount": "100.00000000000000000000",
        "average_price": "0",
        "btc_value_amount": "0",
        "last_price": "0",
        "profit": "0",
        "profit_rate": "0",
        "created_at": 1534485550000,
        "updated_at": 1534922391000
    },
    "EXC": {
        "account_id": "916",
        "user_id": "jindolis0824",
        "account_type": "02",
        "currency": "EXC",
        "amount": "0.00000000000000000000",
        "hold_amount": "0.00000000000000000000",
        "btc_exchange_amount": "0.00000000000000000000",
        "btc_exchange_amount_usd": "0.0000000000000000000000",
        "available_amount": "0.00000000000000000000",
        "average_price": "0",
        "btc_value_amount": "0",
        "last_price": "0",
        "profit": "0",
        "profit_rate": "0",
        "created_at": 1534485558000,
        "updated_at": 1534485558000
    },
    "ETH": {
        "account_id": "914",
        "user_id": "user",
        "account_type": "02",
        "currency": "ETH",
        "amount": "0.00000000000000000000",
        "hold_amount": "0.00000000000000000000",
        "btc_exchange_amount": "0.00000000000000000000",
        "btc_exchange_amount_usd": "0.0000000000000000000000",
        "available_amount": "0.00000000000000000000",
        "average_price": "0",
        "btc_value_amount": "0",
        "last_price": "0",
        "profit": "0",
        "profit_rate": "0",
        "created_at": 1534485553000,
        "updated_at": 1534485553000
    },
    "ATM": {
        "account_id": "915",
        "user_id": "user",
        "account_type": "02",
        "currency": "ATM",
        "amount": "0.00000000000000000000",
        "hold_amount": "0.00000000000000000000",
        "btc_exchange_amount": "0.00000000000000000000",
        "btc_exchange_amount_usd": "0.0000000000000000000000",
        "available_amount": "0.00000000000000000000",
        "average_price": "0",
        "btc_value_amount": "0",
        "last_price": "0",
        "profit": "0",
        "profit_rate": "0",
        "created_at": 1534485556000,
        "updated_at": 1534485556000
    },
    ...
}</code></pre>

***

## OpenOrder List

Returns open orders.

### Request
**URL**
* GET https://api.nexybit.com/api/spot/v1/order/openorders

**HEADER**
* authorization : (Generate authentication token)

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
page | int | page number | O | Default = 0
size | int | page size | O | Default = 40

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/order/openorders</code></pre>

### Response
Element | Type | Description 
--------|------|------------
id | String | id
message_type | String | message_type
order_id | String | Order ID
symbol | String | Coin symbol
order_side | String | order_side
order_quantity | String | Initial ordered amount
order_cancel_quantity | String | Cancelled order quantity
order_price | String | Order price
order_type | String | order_type
origin_order_id | String | origin_order_id
order_status | String | 0 : new order, 1 : new order, 2 : partial fill, 3 : filled, 4 : cancel
reference_currency | String | Reference currency
trade_currency | String | Trade currency
order_fee_rate | String | Order fee rate
order_unit_fee_amount | String | order_unit_fee_amount
order_fee_amount | String | order_fee_amount
order_amount | String | Order amount
filled_price | String | Filled price
filled_quantity | String | Filled quantity
filled_amount | String | Filled amount
filled_fee | String | Filled fee
user_id | String | User ID
account_type | String | account_type
user_ip | String | User IP
order_exit | String | order_exit
created_at | Long | Created time
updated_at | Long | Updated time

<pre><code>[
    {
        "id": "2605049",
        "message_type": "0",
        "order_id": "3028",
        "symbol": "EXC/BTC",
        "order_side": "1",
        "order_quantity": "10000.00000000000000000000",
        "order_cancel_quantity": "0.00000000000000000000",
        "order_price": "0.00000110000000000000",
        "order_type": "0",
        "origin_order_id": "0",
        "order_status": "1",
        "reference_currency": "BTC",
        "trade_currency": "EXC",
        "order_fee_rate": "0.00000000000000000000",
        "order_unit_fee_amount": "0.00000000000000000000",
        "order_fee_amount": "0.00000000000000000000",
        "order_amount": "0.01100000000000000000",
        "filled_price": "0.00000000000000000000",
        "filled_quantity": "0.00000000000000000000",
        "filled_amount": "0.00000000000000000000",
        "filled_fee": "0.00000000000000000000",
        "user_id": "jindolis0824",
        "account_type": "02",
        "user_ip": "0:0:0:0:0:0:0:1",
        "order_exit": "0",
        "created_at": 1534963700000,
        "updated_at": 1534931300000
    },
    ...
]</code></pre>

***

## OrderHistory List

### Request
**URL**
* GET https://api.nexybit.com/api/spot/v1/order/histories

**HEADER**
* authorization : (Generate authentication token)

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
page | int | page number | O | Default = 0
size | int | page size | O | Default = 40

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/order/histories</code></pre>

### Response
Element | Type | Description 
--------|------|------------
id | String | id
message_type | String | message_type
order_id | String | order_id
symbol | String | symbol
order_side | String | order_side
order_quantity | String | order_quantity
order_cancel_quantity | String | order_cancel_quantity
order_price | String | order_price
order_type | String | order_type
origin_order_id | String | origin_order_id
order_status | String | order_status
reference_currency | String | reference_currency
trade_currency | String | trade_currency
order_fee_rate | String | order_fee_rate
order_unit_fee_amount | String | order_unit_fee_amount
order_fee_amount | String | order_fee_amount
order_amount | String | order_amount
filled_price | String | filled_price
filled_quantity | String | filled_quantity
filled_amount | String | filled_amount
filled_fee | String | filled_fee
user_id | String | user_id
account_type | String | account_type
user_ip | String | user_ip
order_exit | String | order_exit
created_at | Long | created_at
updated_at | Long | updated_at

<pre><code>[
    {
        "id": "2605049",
        "message_type": "0",
        "order_id": "3028",
        "symbol": "EXC/BTC",
        "order_side": "1",
        "order_quantity": "10000.00000000000000000000",
        "order_cancel_quantity": "0.00000000000000000000",
        "order_price": "0.00000110000000000000",
        "order_type": "0",
        "origin_order_id": "0",
        "order_status": "1",
        "reference_currency": "BTC",
        "trade_currency": "EXC",
        "order_fee_rate": "0.00000000000000000000",
        "order_unit_fee_amount": "0.00000000000000000000",
        "order_fee_amount": "0.00000000000000000000",
        "order_amount": "0.01100000000000000000",
        "filled_price": "0.00000000000000000000",
        "filled_quantity": "0.00000000000000000000",
        "filled_amount": "0.00000000000000000000",
        "filled_fee": "0.00000000000000000000",
        "user_id": "jindolis0824",
        "account_type": "02",
        "user_ip": "0:0:0:0:0:0:0:1",
        "order_exit": "0",
        "created_at": 1534963700000,
        "updated_at": 1534931300000
    },
    ...
]</code></pre>

***

## Create Order

### Request
**URL**
* POST https://api.nexybit.com/api/spot/v1/order

**HEADER**
* authorization : (Generate authentication token)

**BODY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
order_price | String | order_price| M | 
order_quantity | String | order_quantity| M | 
order_side | String | order_side| M | 1:BID, 2:ASK
order_type | String | order_type| M | 0:LIMIT, 1:MARKET
symbol | String | symbol| M | EXC/BTC

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/order</code></pre>

### Response
Element | Type | Description 
--------|------|------------
order_id | String | order_id

<pre><code>{
    "order_id": "1"
}</code></pre>

***

## Cancel Order

### Request
**URL**
* DELETE https://api.nexybit.com/api/spot/v1/order

**HEADER**
* authorization : (Generate authentication token)

**BODY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
origin_order_id | String | origin_order_id| M | 
order_side | String | order_side| M | 1:BID, 2:ASK
symbol | String | symbol| M | EXC/BTC

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/order</code></pre>

### Response
Element | Type | Description 
--------|------|------------
origin_order_id | String | Returned the ID that was cancelled

<pre><code>{
    "origin_order_id": "1"
}</code></pre>

***

# Quotation API

## Depth List

### Request
**URL**
* GET https://api.nexybit.com/api/spot/v1/depths

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
symbol | String | symbol | M | EXC/BTC

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/depths?symbol=EXC/BTC</code></pre>

### Response
Element | Type | Description 
--------|------|------------
symbol | String | symbol
changeTime | Long | change time
asks | List<List<BigDecimal>> | asks
bids | List<List<BigDecimal>> | bids

<pre><code>{
    "symbol": "EXC/BTC",
    "changeTime": 0,
    "asks": [
        [
            "0.00000085",
            "100000.000"
        ],
        ...
    ],
    "bids": [
        [
            "0.00000046",
            "100000.000"
        ],
        ...
    ]
}</code></pre>

***

## Quotes List

### Request
**URL**
* GET https://api.nexybit.com/api/spot/v1/quotes

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
symbol | String | symbol | M | EXC/BTC
type | String | type | M | 1min, 15min, 30min, 1hour, 2hour, 4hour, 6hour, 12hour, 1day, 3day, 1week

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/quotes?symbol=EXC/BTC&type=4hour</code></pre>

### Response
Element | Type | Description
--------|------|------------
-| Long | timestamp
-| String | open_price
-| String | high_price
-| String | low_price
-| String | lose_price
-| String | volume
<pre><code>[
    [
        1529280000000,
        "0.001000000000",
        "0.002000000000",
        "0.001000000000",
        "0.002000000000",
        "100",
        0
    ],
    ...
]
</code></pre>

***

## Market List

### Request
**URL**
* GET https://api.nexybit.com/api/spot/v1/symbols/markets

**QUERY PARAMS**

Element | Type | Description | M/O | Example 
--------|------|-------------|-----|--------
symbol | String | symbol | O | EXC/BTC

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/symbols/markets?symbol=ATM/ETH</code></pre>

### Response
Element | Type | Description 
--------|------|------------
symbol | String | symbol
trade_amount | String | trade_amount
h24_trade_amount | String | h24_trade_amount
previous_closing_price | String | previous_closing_price
last_price | String | last_price
open_price | String | open_price
high_price | String | high_price
low_price | String | low_price
transition_rate | String | transition_rate

<pre><code>[
    {
        "symbol": "NXY/BTC",
        "trade_amount": "0",
        "h24_trade_amount": "0",
        "previous_closing_price": "0",
        "last_price": "0",
        "open_price": "0",
        "high_price": "0",
        "low_price": "0",
        "transition_rate": "0"
    },
    {
        "symbol": "EXC/BTC",
        "trade_amount": "1881232.1980",
        "h24_trade_amount": "0",
        "previous_closing_price": "0.000000900000",
        "last_price": "0.000000900000",
        "open_price": "0",
        "high_price": "0",
        "low_price": "0",
        "transition_rate": "0"
    },
    {
        "symbol": "EXC/ETH",
        "trade_amount": "25952366.547",
        "h24_trade_amount": "0",
        "previous_closing_price": "0.000000070000",
        "last_price": "0.000000070000",
        "open_price": "0",
        "high_price": "0",
        "low_price": "0",
        "transition_rate": "0"
    },
    {
        "symbol": "KVN/ETH",
        "trade_amount": "4",
        "h24_trade_amount": "0",
        "previous_closing_price": "0.001000000000",
        "last_price": "0.001000000000",
        "open_price": "0",
        "high_price": "0",
        "low_price": "0",
        "transition_rate": "0"
    },
    {
        "symbol": "ATM/ETH",
        "trade_amount": "286716.403",
        "h24_trade_amount": "1000",
        "previous_closing_price": "0.000000140000",
        "last_price": "0.000000330000",
        "open_price": "0.000000280000",
        "high_price": "0.000000330000",
        "low_price": "0",
        "transition_rate": "135.714285714285714285714285714285700"
    },
    {
        "symbol": "ATM/BTC",
        "trade_amount": "0",
        "h24_trade_amount": "0",
        "previous_closing_price": "0",
        "last_price": "0",
        "open_price": "0",
        "high_price": "0",
        "low_price": "0",
        "transition_rate": "0"
    },
    {
        "symbol": "ETH/BTC",
        "trade_amount": "403.41200000000000000000",
        "h24_trade_amount": "0",
        "previous_closing_price": "1.000000000000",
        "last_price": "1.000000000000",
        "open_price": "0",
        "high_price": "0",
        "low_price": "0",
        "transition_rate": "0"
    },
    {
        "symbol": "KVN/BTC",
        "trade_amount": "11.0000",
        "h24_trade_amount": "0",
        "previous_closing_price": "2.000000000000",
        "last_price": "2.000000000000",
        "open_price": "0",
        "high_price": "0",
        "low_price": "0",
        "transition_rate": "0"
    },
    ...
]</code></pre>

***

## Symbol List

### Request
**URL**
* GET https://api.nexybit.com/api/spot/v1/symbols

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/symbols</code></pre>

### Response
Element | Type | Description 
--------|------|------------
spotCodeBatchD | Object |  
spotCodeBatchD.market | List of Objects | 
spotCodeBatchD.market.symbol | List of Objects | 
spotCodeBatchD.market.symbol.symbol | String | 
spotCodeBatchD.market.symbol.reference_currency | String | 
spotCodeBatchD.market.symbol.trade_currency | String | 
spotCodeBatchD.market.symbol.ticker_unit | String | 
spotCodeBatchD.market.symbol.quantity_unit | String | 
spotCodeBatchD.market.symbol.minimum_trade_amount | String | 
spotCodeBatchD.market.symbol.decimal_point | String | 

<pre><code>{
    "spotCodeBatchD": {
        "BTC": {
            "ETH/BTC": {
                "symbol": "ETH/BTC",
                "reference_currency": "BTC",
                "trade_currency": "ETH",
                "ticker_unit": "0.00000001000000000000",
                "quantity_unit": "0.00100000000000000000",
                "minimum_trade_amount": "0.00500000000000000000",
                "decimal_point": "8"
            },
            "KVN/BTC": {
                "symbol": "KVN/BTC",
                "reference_currency": "BTC",
                "trade_currency": "KVN",
                "ticker_unit": "0.00010000000000000000",
                "quantity_unit": "0.00010000000000000000",
                "minimum_trade_amount": "0.00010000000000000000",
                "decimal_point": "8"
            },
            "EXC/BTC": {
                "symbol": "EXC/BTC",
                "reference_currency": "BTC",
                "trade_currency": "EXC",
                "ticker_unit": "0.00000001000000000000",
                "quantity_unit": "0.00100000000000000000",
                "minimum_trade_amount": "0.00500000000000000000",
                "decimal_point": "8"
            },
            "NXY/BTC": {
                "symbol": "NXY/BTC",
                "reference_currency": "BTC",
                "trade_currency": "NXY",
                "ticker_unit": "0.00000001000000000000",
                "quantity_unit": "0.00100000000000000000",
                "minimum_trade_amount": "0.00100000000000000000",
                "decimal_point": "8"
            },
            ...
        },
        "ETH": {
            "KVN/ETH": {
                "symbol": "KVN/ETH",
                "reference_currency": "ETH",
                "trade_currency": "KVN",
                "ticker_unit": "0.00010000000000000000",
                "quantity_unit": "0.00010000000000000000",
                "minimum_trade_amount": "0.00010000000000000000",
                "decimal_point": "3"
            },
            "ATM/ETH": {
                "symbol": "ATM/ETH",
                "reference_currency": "ETH",
                "trade_currency": "ATM",
                "ticker_unit": "0.00000001000000000000",
                "quantity_unit": "0.00100000000000000000",
                "minimum_trade_amount": "0.00000500000000000000",
                "decimal_point": "8"
            },
            "EXC/ETH": {
                "symbol": "EXC/ETH",
                "reference_currency": "ETH",
                "trade_currency": "EXC",
                "ticker_unit": "0.00000001000000000000",
                "quantity_unit": "0.00100000000000000000",
                "minimum_trade_amount": "0.00500000000000000000",
                "decimal_point": "8"
            },
            ...
        }
    }
}</code></pre>

***

## Ticker List

### Request
**URL**
* GET https://api.nexybit.com/api/spot/v1/tickers

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
symbol | String | symbol | M | EXC/BTC
size | Integer | ticker size | O | Default=1

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/tickers?symbol=EXC/BTC&size=20</code></pre>

### Response
Element | Type | Description
--------|------|------------
symbol | String | symbol
side | String | side
price | String | price
quantity | String | quantity
date | String | date
date_ms | String | date_ms
tid | String | tid

<pre><code>[
    {
        "symbol": "EXC/BTC",
        "side": "buy",
        "price": "0.00000046000000000000",
        "quantity": "100000.00000000000000000000",
        "date": 1532324449,
        "date_ms": 1532324449000,
        "tid": "999999999"
    },
    ...
]</code></pre>