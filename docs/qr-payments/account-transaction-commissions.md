---
sidebar_position: 13
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import ApiEndpoint from '@site/src/components/ApiEndpoint';
import ApiResponseSelector from '@site/src/components/ApiResponseSelector';

# Account Transaction Commissions

Returns the QR transaction-level commission breakdown for the authenticated client's settlement wallet. Use this endpoint to inspect the individual QR transactions that make up an aggregate commission entry in [Account Transactions](./account-transactions), or to check the commission calculation for a specific QR transaction.

<ApiEndpoint method="GET" url="/wallet/qrcode/account/transactions/commissions" />

## How Commission Breakdown Works

In [Account Transactions](./account-transactions), commission movements (`CREDIT_COMMISSION` and `DEBIT_COMMISSION`) are booked as **aggregate entries** per settlement run (separately for credit and debit directions, without netting). Each aggregate entry carries its own `transactionId` and the total commission amount for that batch.

This endpoint links those aggregate entries back to the individual QR payments and refunds (`PAYMENT` / `REFUND`) that generated them. Exactly one of the following identifiers must be provided per request:

- **Query by `commissionTransactionId`** — Pass the `transactionId` of a `CREDIT_COMMISSION` or `DEBIT_COMMISSION` record from [Account Transactions](./account-transactions) to retrieve a paginated list of all QR transactions included in that aggregate commission booking.
- **Query by `qrTransactionId`** — Pass the `transactionId` of an individual QR transaction (`PAYMENT` or `REFUND`) to retrieve its commission rate, calculated commission amount, and the `commissionTransactionId` of the aggregate commission entry it belongs to.

:::note Zero-commission & unsettled transactions
- **Unsettled transactions**: Commissions are calculated only after card scheme settlement completes. Querying a `qrTransactionId` whose settlement has not yet been processed returns an empty `data: []` array (`totalItems: 0`).
- **Zero-commission transactions**: If a settled QR transaction calculates to `"0.00"` commission and is not bound to an aggregate commission booking, querying by `qrTransactionId` returns the breakdown record with `commissionAmount: "0.00"`, while `commissionTransactionId` is omitted.
:::

---

**Request**

<Tabs>
  <TabItem value="table" label="Parameters" default>

| Parameter | Type | Required | Length | Description |
| :--- | :--- | :--- | :--- | :--- |
| `commissionTransactionId` | String | If `qrTransactionId` empty | 11 | Aggregate commission transaction ID (`transactionId` of a `CREDIT_COMMISSION` or `DEBIT_COMMISSION` record in [Account Transactions](./account-transactions)). |
| `qrTransactionId` | String | If `commissionTransactionId` empty | 11 | QR transaction ID (`transactionId` in the [Payment Object](./payment-object), [Reconciliation](./reconciliation), or `CARD_SALE` / `CARD_REFUND` / `CARD_CANCEL` in [Account Transactions](./account-transactions)). |
| `page` | Integer | No | - | Page number (0-indexed, default `0`). |
| `size` | Integer | No | - | Page size (default `100`, max `1000`). |

  </TabItem>
</Tabs>

## Error Codes

See [Error Response Format](./intro#error-response-format).

| HTTP Status | Code | Description |
|-------------|------|-------------|
| `406` | `QR_CODE_QUERY_IDENTIFIER_EMPTY` | Neither `commissionTransactionId` nor `qrTransactionId` was provided, or both were provided in the same request. |

## Response Fields

| Field | Type | Presence | Length | Description |
| :--- | :--- | :--- | :--- | :--- |
| `data` | Array | Always | - | List of commission breakdown records. Empty (`[]`) if no matching commission record is found. See [Commission Breakdown Record Fields](#commission-breakdown-record-fields). |
| `pagination` | Object | Always | - | Standard pagination metadata. |
| `pagination.page` | Integer | Always | - | Current page number. |
| `pagination.pageSize` | Integer | Always | - | Number of records per page. |
| `pagination.totalItems` | Integer | Always | - | Total number of items across all pages. |
| `pagination.totalPages` | Integer | Always | - | Total number of pages available. |
| `pagination.hasNext` | Boolean | Always | - | Indicates if there is a subsequent page. |
| `pagination.hasPrevious` | Boolean | Always | - | Indicates if there is a preceding page. |

### Commission Breakdown Record Fields

| Field | Type | Presence | Length | Description |
| :--- | :--- | :--- | :--- | :--- |
| `qrTransactionId` | String | Always | 11 | Originating QR transaction identifier (11-digit numeric). Matches `transactionId` in [Payment Object](./payment-object) and [Reconciliation](./reconciliation). |
| `qrTransactionType` | String | Always | 10 | Originating QR transaction type: `PAYMENT` or `REFUND`. |
| `qrTransactionDate` | String | Always | 24 | Originating QR transaction timestamp (ISO 8601, UTC, e.g. `2025-07-14T10:30:00Z`). |
| `qrTransactionAmount` | String | Always | 12 | Settled QR transaction amount on which the commission was calculated (pattern `999999999.99`). |
| `tenantReferenceId` | String | Conditional | 100 | Partner's unique reference ID for the QR transaction. Omitted when not present (e.g., refunds without a partner reference). |
| `tenantUserId` | String | Conditional | 50 | The tenant's user identifier for the QR transaction. |
| `commissionTransactionId` | String | Conditional | 11 | Aggregate commission transaction ID (11-digit numeric). Matches `transactionId` of the corresponding `CREDIT_COMMISSION` or `DEBIT_COMMISSION` record in [Account Transactions](./account-transactions). Omitted for zero-commission transactions that were not booked into an aggregate entry. |
| `commissionType` | String | Conditional | 30 | `CREDIT_COMMISSION` or `DEBIT_COMMISSION`. Matches `transactionType` in [Account Transactions](./account-transactions). |
| `commissionRate` | String | Always | 10 | Applied commission rate expressed as a decimal fraction (e.g., `"0.02"` for 2%). |
| `commissionAmount` | String | Always | 12 | Calculated commission amount for this QR transaction (pattern `999999999.99`). |
| `currency` | String | Always | 3 | Currency code (e.g., `TRY`). |

<Tabs>
  <TabItem value="by_commission_id" label="By commissionTransactionId" default>
<ApiResponseSelector>

```json status="200" title="Success — Aggregate Breakdown"
{
  "data": [
    {
      "qrTransactionId": "47002323201",
      "qrTransactionType": "PAYMENT",
      "qrTransactionDate": "2025-07-14T10:30:00Z",
      "qrTransactionAmount": "84.00",
      "tenantReferenceId": "08e6e4d3-7031-4f0a-bc90-3235aaa2600c",
      "tenantUserId": "364",
      "commissionTransactionId": "47002399901",
      "commissionType": "CREDIT_COMMISSION",
      "commissionRate": "0.02",
      "commissionAmount": "1.68",
      "currency": "TRY"
    },
    {
      "qrTransactionId": "47002323205",
      "qrTransactionType": "PAYMENT",
      "qrTransactionDate": "2025-07-14T12:15:00Z",
      "qrTransactionAmount": "250.00",
      "tenantReferenceId": "b3f1a9c7-5e22-4d8a-a016-72f8b1e44d03",
      "tenantUserId": "364",
      "commissionTransactionId": "47002399901",
      "commissionType": "CREDIT_COMMISSION",
      "commissionRate": "0.02",
      "commissionAmount": "5.00",
      "currency": "TRY"
    },
    {
      "qrTransactionId": "47002323210",
      "qrTransactionType": "PAYMENT",
      "qrTransactionDate": "2025-07-14T14:00:00Z",
      "qrTransactionAmount": "120.50",
      "tenantReferenceId": "c4d5e6f7-8901-2345-ab67-890123456789",
      "tenantUserId": "364",
      "commissionTransactionId": "47002399901",
      "commissionType": "CREDIT_COMMISSION",
      "commissionRate": "0.02",
      "commissionAmount": "2.41",
      "currency": "TRY"
    },
    {
      "qrTransactionId": "47002323215",
      "qrTransactionType": "PAYMENT",
      "qrTransactionDate": "2025-07-14T17:30:00Z",
      "qrTransactionAmount": "45.00",
      "tenantReferenceId": "d7e8f901-2345-6789-abcd-ef0123456789",
      "tenantUserId": "364",
      "commissionTransactionId": "47002399901",
      "commissionType": "CREDIT_COMMISSION",
      "commissionRate": "0.02",
      "commissionAmount": "0.90",
      "currency": "TRY"
    }
  ],
  "pagination": {
    "page": 0,
    "pageSize": 100,
    "totalItems": 4,
    "totalPages": 1,
    "hasNext": false,
    "hasPrevious": false
  }
}
```

```json status="406" title="Missing or Ambiguous Identifier"
{
  "status": "error",
  "code": "QR_CODE_QUERY_IDENTIFIER_EMPTY",
  "message": "Exactly one of commissionTransactionId or qrTransactionId must be provided."
}
```

</ApiResponseSelector>
  </TabItem>
  <TabItem value="by_qr_id" label="By qrTransactionId">
<ApiResponseSelector>

```json status="200" title="Success — Single QR Transaction"
{
  "data": [
    {
      "qrTransactionId": "47002323201",
      "qrTransactionType": "PAYMENT",
      "qrTransactionDate": "2025-07-14T10:30:00Z",
      "qrTransactionAmount": "84.00",
      "tenantReferenceId": "08e6e4d3-7031-4f0a-bc90-3235aaa2600c",
      "tenantUserId": "364",
      "commissionTransactionId": "47002399901",
      "commissionType": "CREDIT_COMMISSION",
      "commissionRate": "0.02",
      "commissionAmount": "1.68",
      "currency": "TRY"
    }
  ],
  "pagination": {
    "page": 0,
    "pageSize": 100,
    "totalItems": 1,
    "totalPages": 1,
    "hasNext": false,
    "hasPrevious": false
  }
}
```

</ApiResponseSelector>
  </TabItem>
</Tabs>
