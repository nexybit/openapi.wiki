# REST API for the NEXYBIT Platform

# Getting Started

### Exchange API
* Account
  * [Account Balance List](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#account-balance-list)
* Order
  * [OpenPosition List](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#openposition-list)
  * [ClosePosition List](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#closeposition-list)
  * [OpenOrder List](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#openorder-list)
  * [FilledOrder List](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#filledorder-list)
  * [OrderHistory List](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#orderhistory-list)
  * [Order](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#order)

### Quotation API
* Depth
  * [Depth List](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#depth-list)
* Quotes
  * [Quotes List](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#quotes-list)
* CodeBatch
  * [CodeBatch List](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#codebatch-list)
* Ticker
  * [Ticker List](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#ticker-list)

# API Endpoints

*** 

# Exchange API

## Account Balance List

### Request
**URL**
* GET https://api.nexybit.com/api/future/v1/account/balances

**HEADER**
* authorization 

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
currency | String | currency | M | BTC

**Request URL Example**
<pre><code>https://api.nexybit.com/api/future/v1/account/balances?currency=BTC</code></pre>

### Response
Element | Type | Description 
--------|------|------------
currency | String | currency
account_balance | String | account_balance
account_equity | String | account_equity
order_margin | String | order_margin
initial_margin | String | initial_margin
unrealized_pnl | String | unrealized_pnl
available_balance | String | available_balance
withdrawable_balance | String | withdrawable_balance

<pre><code>{
    "currency": "BTC",
    "account_balance": "9.999992849754",
    "account_equity": "9.999992849754",
    "order_margin": "0.000143719459",
    "initial_margin": "0",
    "unrealized_pnl": "0",
    "available_balance": "9.999849130295",
    "withdrawable_balance": "9.999849130295"
}</code></pre>

*** 

## OpenPosition List

### Request
**URL**
* GET https://api.nexybit.com/api/future/v1/order/openpositions

**HEADER**
* authorization 

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
page | int | page | O | Default = 0

**Request URL Example**
<pre><code>https://api.nexybit.com/api/future/v1/order/openpositions?page=0</code></pre>

### Response
Element | Type | Description 
--------|------|------------
quantity | String | quantity
contract_name | String | contract_name
position_type | String | position_type
average_price | String | average_price
available_quantity | String | available_quantity
init_margin | String | init_margin
unrealized_pnl | String | unrealized_pnl
unrealized_ratio | String | unrealized_ratio
leverage_rate | String | leverage_rate
liquid_price | String | liquid_price

<pre><code>[
    {
        "quantity": "1",
        "contract_name": "BTC181228",
        "position_type": "2",
        "average_price": "7300.000000000000",
        "available_quantity": "1",
        "init_margin": "0.000136986301",
        "unrealized_pnl": "0.000000000000",
        "unrealized_ratio": "0.000000000000",
        "leverage_rate": "10",
        "liquid_price": "8021"
    },
    ...
]</code></pre>

*** 

## ClosePosition List

### Request
**URL**
* GET https://api.nexybit.com/api/future/v1/order/closepositions

**HEADER**
* authorization 

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
page | int | page | O | Default = 0

**Request URL Example**
<pre><code>https://api.nexybit.com/api/future/v1/order/closepositions?page=0</code></pre>

### Response
Element | Type | Description 
--------|------|------------
time | Long | time
contract_name | String | contract_name
close_order_number | String | close_order_number
close_position_type | String | close_position_type
close_quantity | String | close_quantity
open_price | String | open_price
close_price | String | close_price
profit | String | profit
leverage_rate | String | leverage_rate
order_type | String | order_type

<pre><code>[
    {
        "time": 1535578717000,
        "contract_name": "BTC180928",
        "close_order_number": "8698044",
        "close_position_type": "4",
        "close_quantity": "1",
        "open_price": "6946.00000000000000000000",
        "close_price": "6952.00000000000000000000",
        "profit": "-0.00000124253000000000",
        "leverage_rate": "10.00000000000000000000",
        "order_type": "0"
    },
    ...
]</code></pre>

*** 

## OpenOrder List

### Request
**URL**
* GET https://api.nexybit.com/api/future/v1/order/openorders

**HEADER**
* authorization 

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
page | int | page | O | Default = 0

**Request URL Example**
<pre><code>https://api.nexybit.com/api/future/v1/order/openorders?page=0</code></pre>

### Response
Element | Type | Description 
--------|------|------------
time | Long | time
order_number | String | order_number
contract_name | String | contract_name
contract_type | String | contract_type
position_type | String | position_type
order_quantity | String | order_quantity
order_price | String | order_price
leverage_rate | String | leverage_rate
filled_quantity | String | filled_quantity

<pre><code>[
    {
        "time": 1535957526461,
        "order_number": "9486359",
        "contract_name": "BTC180928",
        "contract_type": "this_month",
        "position_type": "2",
        "order_quantity": "1",
        "order_price": "6958.000000000000",
        "leverage_rate": "10",
        "filled_quantity": "0"
    },
    ...
]</code></pre>

*** 

## FilledOrder List

### Request
**URL**
* GET https://api.nexybit.com/api/future/v1/order/filledorders

**HEADER**
* authorization 

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
page | int | page | O | Default = 0

**Request URL Example**
<pre><code>https://api.nexybit.com/api/future/v1/order/filledorders?page=0</code></pre>

### Response
Element | Type | Description 
--------|------|------------
time | Long | time
contract_name | String | contract_name
order_number | String | order_number
position_type | String | position_type
order_type | String | order_type
filled_quantity | String | filled_quantity
order_price | String | order_price
filled_price | String | filled_price
leverage_rate | String | leverage_rate

<pre><code>[
    {
        "time": 1535578717000,
        "contract_name": "BTC180928",
        "order_number": "8698044",
        "position_type": "4",
        "order_type": "0",
        "filled_quantity": "1",
        "order_price": "6952.00000000000000000000",
        "filled_price": "6952.00000000000000000000",
        "leverage_rate": "10.00000000000000000000"
    },
    ...
]</code></pre>

*** 

## OrderHistory List

### Request
**URL**
* GET https://api.nexybit.com/api/future/v1/order/orderhistories

**HEADER**
* authorization 

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
page | int | page | O | Default = 0

**Request URL Example**
<pre><code>https://api.nexybit.com/api/future/v1/order/orderhistories?page=0</code></pre>

### Response
Element | Type | Description 
--------|------|------------
time | Long | time
order_number | String | order_number
contract_name | String | contract_name
position_type | String | position_type
order_status | String | order_status
order_type | String | order_type
order_quantity | String | order_quantity
order_price | String | order_price
order_margin | String | order_margin

<pre><code>[
    {
        "order_number": "9486360",
        "contract_name": "BTC181228",
        "position_type": "1",
        "order_status": "0",
        "order_type": "0",
        "order_quantity": "1",
        "order_price": "6011.00000000000000000000",
        "order_margin": "0.00016636167000000000",
        "time": 1535925921000
    },
    ...
]</code></pre>

*** 

## Order

### Request
**URL**
* GET https://api.nexybit.com/api/future/v1/order

**HEADER**
* authorization 

**BODY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
account_type | String | account_type | M | 
contract_name | String | contract_name | M | 
contract_type | String | contract_type | M | 
leverage_rate | String | leverage_rate | M | 
order_price | String | order_price | M | 
order_quantity | String | order_quantity | M | 
order_type | String | order_type | M | 0:LIMIT, 1:MARKET
position_type | String | position_type | M | 
symbol | String | symbol | M | 1:OpenLong, 2:OpenShort, 3:CloseLong, 4:CloseShort, 6:CancelOpenLong, 7:CancelOpenShort, 8:CancelCloseLong, 9:CancelCloseShort

**Request URL Example**
<pre><code>https://api.nexybit.com/api/future/v1/order/orderhistories?page=0</code></pre>

### Response
Element | Type | Description 
--------|------|------------
time | Long | time
order_number | String | order_number
contract_name | String | contract_name
position_type | String | position_type
order_status | String | order_status
order_type | String | order_type
order_quantity | String | order_quantity
order_price | String | order_price
order_margin | String | order_margin

<pre><code>[
    {
        "order_number": "9486360",
        "contract_name": "BTC181228",
        "position_type": "1",
        "order_status": "0",
        "order_type": "0",
        "order_quantity": "1",
        "order_price": "6011.00000000000000000000",
        "order_margin": "0.00016636167000000000",
        "time": 1535925921000
    },
    ...
]</code></pre>

*** 

# Quotation API

## Depth List

### Request
**URL**
* GET https://api.nexybit.com/api/future/v1/depths

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
contract_name | String | contract_name | M | BTC180928

**Request URL Example**
<pre><code>https://api.nexybit.com/api/future/v1/depths?contract_name=BTC180928</code></pre>

### Response
Element | Type | Description 
--------|------|------------
symbol | String | symbol
changeTime | Long | change time
asks | List<List<BigDecimal>> | asks
bids | List<List<BigDecimal>> | bids
contract_type | String | contract_type
contract_name | String | contract_name

<pre><code>{
    "asks": [
        [
            8300,
            1356
        ],
        ...
    ],
    "bids": [
        [
            8205,
            1726
        ],
        ...
    ],
    "contract_type": "this_month",
    "contract_name": "BTC180928"
}</code></pre>

***

## Quotes List

### Request
**URL**
* GET https://api.nexybit.com/api/future/v1/quotes

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
symbol | String | symbol | M | BTC
type | String | type | M | 1min, 15min, 30min, 1hour, 2hour, 4hour, 6hour, 12hour, 1day, 3day, 1week
contract_type | String | M | this_month, next_month

**Request URL Example**
<pre><code>https://api.nexybit.com/api/future/v1/quotes?symbol=BTC&type=4hour&contract_type=this_month</code></pre>

### Response
Element | Type | Description
--------|------|------------
-| Long | timestamp
-| Integer | open_price
-| Integer | high_price
-| Integer | low_price
-| Integer | lose_price
-| Integer | volume

<pre><code>[
    [
        1526529600000,
        8475,
        8501,
        8429,
        8441,
        5376,
        0
    ],
    ...
]
</code></pre>

***

## Codebatch List

### Request
**URL**
* GET https://api.nexybit.com/api/future/v1/codebatch

**QUERY PARAMS**

Element | Type | Description | M/O | Example 
--------|------|-------------|-----|--------

**Request URL Example**
<pre><code>https://api.nexybit.com/api/future/v1/codebatch</code></pre>

### Response
Element | Type | Description 
--------|------|------------
symbol | String | symbol
contract_type | String | contract_type
contract_name | String | contract_name
profit_currency | String | profit_currency
leverage_rate | BigDecimal | leverage_rate
contract_unit | BigDecimal | contract_unit
minimum_price | BigDecimal | minimum_price
last_price | String | last_price
previous_closing_price | String | previous_closing_price
transition_rate | String | transition_rate
open_price | String | open_price
low_price | String | low_price
high_price | String | high_price
h24_trade_amount | String | h24_trade_amount

<pre><code>[
    {
        "symbol":"BTC",
        "contract_type":"this_month",
        "contract_name":"BTC180928",
        "profit_currency":"BTC",
        "leverage_rate":50,
        "contract_unit":10,
        "minimum_price":1,
        "last_price":"8205",
        "previous_closing_price":"8205",
        "transition_rate":"0",
        "open_price":"0",
        "low_price":"0",
        "high_price":"0",
        "h24_trade_amount":"0"
    },
    {
        "symbol":"BTC",
        "contract_type":"next_month",
        "contract_name":"BTC181228",
        "profit_currency":"BTC",
        "leverage_rate":50,
        "contract_unit":10,
        "minimum_price":1,
        "last_price":6300,
        "previous_closing_price":"6300",
        "transition_rate":"0",
        "open_price":"0",
        "low_price":"0",
        "high_price":"0",
        "h24_trade_amount":"0"
    }
]</code></pre>

***

## Ticker List

### Request
**URL**
* GET https://api.nexybit.com/api/future/v1/tickers

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
contract_name | String | contract_name | M | BTC180928
size | long | size | O | ticker size | O | Default=1

**Request URL Example**
<pre><code>https://api.nexybit.com/api/future/v1/tickers?contract_name=BTC180928&size=20</code></pre>

### Response
Element | Type | Description
--------|------|------------
contract_type | String | contract_type
contract_name | String | contract_name
quantity | String | quantity
date | String | date
date_ms | String | date_ms
price | String | price
tid | String | tid
position_type | String | position_type
symbol | String | symbol

<pre><code>[
    {
        "quantity": "1",
        "date": "1533630010",
        "price": "8205",
        "tid": "999999999",
        "symbol": "BTC",
        "contract_type": "this_month",
        "contract_name": "BTC180928",
        "date_ms": "1533630010940",
        "position_type": "sell"
    },
    ...
]</code></pre>