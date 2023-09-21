Learn about API features, enhancements, fixes, breaking changes, deprecations, and documentation changes.

## 21 September 2023
### Features

- An HTTP status code 400 error (`INVALID_GUARANTEE_TYPE`) is now returned if you request a balance for an unsupported guarantee type.

## 27 February 2023
### Features

- [CTC Guarantee Balance API v2.0](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-guarantee-balance/2.0) (Beta) is now available for testing:
  - it supports only NCTS phase 5
  - for information about testing the API, see [CTC Guarantee Balance API phase 5 service guide](https://developer.service.hmrc.gov.uk/guides/ctc-guarantee-balance-phase5-service-guide/)
- You can use the [Get a balance](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/common-transit-convention-guarantee-balance/2.0/oas/page#operation/getGuaranteeBalance) endpoint to get the balance associated with a guarantee reference number (GRN).
