# PaymentResponseEmbeddedEmbedded

An object with the embedded resources you requested via the `embed` query string parameter. Only present
when the `embed` parameter was used.


## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `captures`                                                                                    | T::Array<[Models::Components::CaptureResponse](../../models/shared/captureresponse.md)>       | :heavy_minus_sign:                                                                            | The captures created for this payment. Only present when `embed=captures` is requested.       |
| `refunds`                                                                                     | T::Array<[Models::Components::RefundResponse](../../models/shared/refundresponse.md)>         | :heavy_minus_sign:                                                                            | The refunds created for this payment. Only present when `embed=refunds` is requested.         |
| `chargebacks`                                                                                 | T::Array<[Models::Components::EntityChargeback](../../models/shared/entitychargeback.md)>     | :heavy_minus_sign:                                                                            | The chargebacks created for this payment. Only present when `embed=chargebacks` is requested. |