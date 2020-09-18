# Sales Tax API Reference
IMC Tax Service will provide sales tax rates and calculations.

***

## Tax Jar: External Tax API Service

***

### GetRateAsync
This service provides tax rates for a given US zip code.

REQUEST

***

RESPONSE
| ReturnTaxRate | Type |
|-|-|
| City | String |
| State| String |
| ZipCode| String |
| TaxRate| Float|


