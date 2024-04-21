Welcome to the SKitLs.Payments.Lava wiki!

# Contents

# General

The `LavaShop` class is provided to interact with the Lava API.

| Returns                 | Signature                          | Description
| ----------------------- | ---------------------------------- | ---------------
| LavaShop                | SetAdditionalSecret(string)        | Used for [WebHooks](#WebHooks) validation.
| LavaShopBalanceResponse | GetBalanceAsync(CancellationToken) | Returns current shop balance ([API](https://dev.lava.ru/shop-balance))

Other available methods grouped and described below:
* [Invoices](#invoices)
* [Payoffs](#payoffs)
* [Recurrent payments](#recurrent)


# Invoices

| Returns                    | Signature                                                          | Description
| -------------------------- | ------------------------------------------------------------------ | ---------------
| LavaInvoiceCreateResponse  | CreateInvoiceAsync(string, double, CancellationToken)              | Creates new invoice using order ID and amount ([API](https://dev.lava.ru/api-invoice-create))
| LavaInvoiceCreateResponse  | CreateInvoiceAsync(LavaInvoiceCreateRequest, CancellationToken)    | Creates new invoice using invoice request ([API](https://dev.lava.ru/api-invoice-create))
| LavaInvoiceStatusResponse  | GetInvoiceStatusByOrderIdAsync(string, CancellationToken)          | Gets invoice status using order ID ([API](https://dev.lava.ru/api-invoice-status))
| LavaInvoiceStatusResponse  | GetInvoiceStatusByInvoiceIdAsync(string, CancellationToken)        | Gets invoice status using invoice ID ([API](https://dev.lava.ru/api-invoice-status))
| LavaInvoiceStatusResponse  | GetInvoiceStatusAsync(LavaInvoiceStatusRequest, CancellationToken) | Gets invoice status using invoice request ([API](https://dev.lava.ru/api-invoice-status))
| LavaInvoiceTariffsResponse | GetInvoiceTariffsAsync(CancellationToken)                          | Gets available shop's tariffs ([API](https://dev.lava.ru/api-invoice-services))

### InvoiceCreateResponse



### InvoiceStatusResponse

### InvoiceTariffsResponse

## WebHooks


# Payoffs


# Recurrent

_Not implemented yet._


# Rest

## Responses model

| Type      | Member      | Description
| --------- | ----------- | ---------------
| `T?`      | Data        | Data related to the Lava response. Overridden by appropriate responses types (ex [InvoiceStatusResponse](#InvoiceStatusResponse)).
| `int`     | Status      | [HTTP status code](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) of the response.
| `bool`    | StatusCheck | Indicates whether the status of the response is successful. If `true` Data is not null; otherwise ErrorData is not null.
| `object?` | ErrorData   | Details of any error that occurred during the request.