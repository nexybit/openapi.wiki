# REST API for the NEXYBIT Platform

# Getting Started

### _Contents_
* Depth
  * [Depth List](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#depth-list)
* Quotes
  * [Quotes List](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#quotes-list)
* Symbol
  * [Market List](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#market-list)
  * [Symbol List](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#symbol-list)
* Ticker
  * [Ticker List](https://github.com/nexybit/openapi/wiki/OpenAPI---Future#ticker-list)

# API Endpoints

## Depth List

### Request
**URL**
* GET https://api.nexybit.com/api/future/v1/depth

**QUERY PARAMS**

Element | Type | Description | M/O | Example
--------|------|-------------|-----|--------
contract_name | String | contract_name | M | BTC180928

**Request URL Example**
<pre><code>https://api.nexybit.com/api/future/v1/depth?contract_name=BTC180928</code></pre>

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
* GET https://api.nexybit.com/api/spot/v1/markets

**QUERY PARAMS**

Element | Type | Description | M/O | Example 
--------|------|-------------|-----|--------
symbol | String | symbol | O | EXC/BTC

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/markets?symbol=EXC/BTC</code></pre>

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