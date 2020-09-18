# Sales Tax API Reference
IMC Tax Service will provide sales tax rates and calculations.

***

## Tax Jar: External Tax API Service

***

### GetRateAsync
This service provides tax rates for a given US zip code.

REQUEST

The input parameter is "userZipCodeInput" of type String.

***

RESPONSE

Returns a "ReturnTaxRate" object. The following Entities are currently supported:
| Entity Name | Type |
|-|-|
| City | String |
| State| String |
| ZipCode| String |
| TaxRate| Float|


***
### CalculateSalesTaxAsync
This service provides tax calculations for a given order.

REQUEST

The input parameter is "taxForOrder" of type TaxForOrder. The following Entities are currently supported:
| Entity Name | Type |
|-|-|
| Shipping | Double |
| Amount | Double |
| ToCountry | String |
| ToZip | String |
| ToState | String |
| ToCity | String |
| ToStreet | String |

***

RESPONSE

Returns a "ReturnOrderTax" object. The following Entities are currently supported:
| Entity Name | Type |
|-|-|
| SubTotal | Float |
| TaxRate | Float |
| Tax | Float |
| Shipping | Float |

