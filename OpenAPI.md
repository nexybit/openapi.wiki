# REST API for the NEXYBIT Platform

# Getting Started

### _Contents_
* Depth
  * [Depth List](https://github.com/jindolis86/test/wiki/OpenAPI#depth-list)
* Quotes
  * [Quotes List](https://github.com/jindolis86/test/wiki/OpenAPI#quotes-list)
* Symbol
  * [Market List](https://github.com/jindolis86/test/wiki/OpenAPI#market-list)
  * [Symbol List](https://github.com/jindolis86/test/wiki/OpenAPI#symbol-list)
* Ticker
  * [Ticker List](https://github.com/jindolis86/test/wiki/OpenAPI#ticker-list)

# API Endpoints

## Depth List

### Request
**URL**
* GET https://api.nexybit.com/api/spot/v1/depth

**QUERY PARAMS**
* (  Element  |  Type  |  Description  |  M/O  |  Ex  )
  * symbol  |  String  |  symbol  |  M  |  EXC/BTC

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/depth?symbol=EXC/BTC</code></pre>

### Response
* (  Element  |  Type  |  Description  )
  * status  |  String  |  status
  * message  |  String  |  message
  * timestamp  |  Long  |  response time
  * content.symbol  |  String  |  symbol
  * content.changeTime  |  Long  |  change time
  * content.asks  |  List<List<BigDecimal>>  |  asks
  * content.bids  |  List<List<BigDecimal>>  |  bids

<pre><code>{
    "status": 200,
    "message": "ok",
    "timestamp": 1532917406735,
    "content": {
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
    }
}</code></pre>

***

## Quotes List

### Request
**URL**
* GET https://api.nexybit.com/api/spot/v1/quotes

**QUERY PARAMS**
* (  Element  |  Type  |  Description  |  M/O  |  Ex  )
  * symbol  |  String  |  symbol  |  M  |  EXC/BTC
  * type  |  String  |  type  |  M  |  1min, 15min, 30min, 1hour, 2hour, 4hour, 6hour, 12hour, 1day, 3day, 1week

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/quotes?symbol=EXC/BTC&type=4hour</code></pre>

### Response
* (  Element  |  Type  |  Description  )
  * status  |  String  |  status
  * message  |  String  |  message
  * timestamp  |  Long  |  response time
  * content  |  Object  |  content

<pre><code>{
    "status": 200,
    "message": "ok",
    "timestamp": 1532397456939,
    "content": [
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
}</code></pre>

***

## Market List

### Request
**URL**
* GET https://api.nexybit.com/api/spot/v1/markets

**QUERY PARAMS**
* (  Element  |  Type  |  Description  |  M/O  |  Ex  )
  * symbol  |  String  |  symbol  |  M  |  EXC/BTC

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/markets?symbol=EXC/BTC</code></pre>

### Response
* (  Element  |  Type  |  Description  )
  * status  |  String  |  status
  * message  |  String  |  message
  * timestamp  |  Long  |  response time
  * content  |  List of Objects  |  
  * content.symbol  |  String  |  symbol
  * content.trade_amount  |  String  |  trade_amount
  * content.h24_trade_amount  |  String  |  h24_trade_amount
  * content.previous_closing_price  |  String  |  previous_closing_price
  * content.last_price |  String  |  last_price
  * content.open_price  |  String  |  open_price
  * content.high_price  |  String  |  high_price
  * content.low_price  |  String  |  low_price
  * content.transition_rate  |  String  |  transition_rate

<pre><code>{
    "status": 200,
    "message": "ok",
    "timestamp": 1529042227627,
    "content": [
        {
            "symbol": "ETH/BTC",
            "trade_amount": "1500.30000000000000000000",
            "h24_trade_amount": "700.20000000000000000000",
            "previous_closing_price": "0.090000000000",
            "last_price": "0.001000000000",
            "open_price": "0.090000000000",
            "high_price": "0.090000000000",
            "low_price": "0.001000000000",
            "transition_rate": "-98.88888888888888888888888888888888900"
        },
        {
            "symbol": "EXC/BTC",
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
            "symbol": "EXC/ETH",
            "trade_amount": "197.000",
            "h24_trade_amount": "7.000",
            "previous_closing_price": "0.000900000000",
            "last_price": "0.020000000000",
            "open_price": "0.000900000000",
            "high_price": "0.020000000000",
            "low_price": "0.000900000000",
            "transition_rate": "2122.22222222222222222222222222222200"
        }
    ]
}</code></pre>

***

## Symbol List

### Request
**URL**
* GET https://api.nexybit.com/api/spot/v1/symbols

**QUERY PARAMS**
* (  Element  |  Type  |  Description  |  M/O  |  Ex  )
  * symbol  |  String  |  symbol  |  M  |  EXC/BTC

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/symbols</code></pre>

### Response
* (  Element  |  Type  |  Description  )
  * status  |  String  |  status
  * message  |  String  |  message
  * timestamp  |  Long  |  response time
  * content  |  Object  |  
  * content.spotCodeBatchD  |  Object  |  
  * content.spotCodeBatchD.market  |  List of Objects  | 
  * content.spotCodeBatchD.market.symbol  |  List of Objects  | 
  * content.spotCodeBatchD.market.symbol.symbol  |  String  | 
  * content.spotCodeBatchD.market.symbol.reference_currency  |  String  | 
  * content.spotCodeBatchD.market.symbol.trade_currency  |  String  | 
  * content.spotCodeBatchD.market.symbol.ticker_unit  |  String  | 
  * content.spotCodeBatchD.market.symbol.quantity_unit  |  String  | 
  * content.spotCodeBatchD.market.symbol.minimum_trade_amount  |  String  | 
  * content.spotCodeBatchD.market.symbol.decimal_point  |  String  | 

<pre><code>{
        "spotCodeBatchD": {
            "BTC": {
                "ETH/BTC": {
                    "symbol": "ETH/BTC",
                    "reference_currency": "BTC",
                    "trade_currency": "ETH",
                    "ticker_unit": "0.00000001000000000000",
                    "quantity_unit": "0.00010000000000000000",
                    "minimum_trade_amount": "0.00010000000000000000",
                    "decimal_point": "8"
                },
                "EXC/BTC": {
                    "symbol": "EXC/BTC",
                    "reference_currency": "BTC",
                    "trade_currency": "EXC",
                    "ticker_unit": "0.00000001000000000000",
                    "quantity_unit": "0.00010000000000000000",
                    "minimum_trade_amount": "0.00000000000000000000",
                    "decimal_point": "8"
                },
                ...
            },
            "ETH": {
                "EXC/ETH": {
                    "symbol": "EXC/ETH",
                    "reference_currency": "ETH",
                    "trade_currency": "EXC",
                    "ticker_unit": "0.00000001000000000000",
                    "quantity_unit": "0.00010000000000000000",
                    "minimum_trade_amount": "0.00000000000000000000",
                    "decimal_point": "8"
                },
                ...
            }
        }
    }
}</code></pre>

***

## Ticker List

### Request
**URL**
* GET https://api.nexybit.com/api/spot/v1/tickers

**QUERY PARAMS**
* (  Element  |  Type  |  Description  |  M/O  |  Ex  )
  * symbol  |  String  |  symbol  |  M  |  EXC/BTC
  * size  |  Integer  |  ticker size  |  O  |  Default=1

**Request URL Example**
<pre><code>https://api.nexybit.com/api/spot/v1/tickers?symbol=EXC/BTC&size=20</code></pre>

### Response
* (  Element  |  Type  |  Description  )
  * symbol  |  String  |  symbol
  * side  |  String  |  side
  * price  |  String  |  price
  * quantity  |  String  |  quantity
  * date  |  String  |  date
  * date_ms  |  String  |  date_ms
  * tid  |  String  |  tid

<pre><code>{
    [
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
    ]
}</code></pre>