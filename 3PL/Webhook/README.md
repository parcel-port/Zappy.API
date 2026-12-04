# Webhooks

Zappy 3PL can push real-time notifications to your system via webhooks. There are currently
**two** webhooks available:

1. **Stock Change** – notifies you when a product's stock level changes.
2. **Outwards Status & Tracking** – notifies you when an outwards order's status changes or its
   carrier tracking is updated.

***

## Setup

Webhooks are registered on your behalf by Zappy. **If you would like to enable either webhook,
please contact your account manager (Zappy) and provide:**

- The **Callback URL** (your HTTPS endpoint that will receive the `POST` requests).
- Which webhook(s) you want to receive (Stock Change and/or Outwards Status & Tracking).

Zappy will register the webhook and, if required, issue you a **Client Id** and **Client Secret**
used to authenticate the requests (see below). You cannot register webhooks yourself.

***

## Delivery & Authentication

- Each notification is sent as an HTTP **`POST`** to your Callback URL.
- `Content-Type: application/json; charset=utf-8`.
- The request body is a JSON object (camelCase property names).
- If a Client Id / Client Secret is configured, the request carries an HTTP **Basic**
  authorization header built from them:
  ```
  Authorization: Basic BASE64(ClientId:ClientSecret)
  ```
  Your endpoint should validate this header.
- Your endpoint must respond with an HTTP **2xx** status to acknowledge receipt. A non-2xx
  response (or no response) is recorded as a failure and may be re-sent manually by Zappy.
- Each payload is a **full snapshot** – you always receive the complete current state on every
  trigger (not a delta). The `serial` field is a unique id for each individual delivery.

***
***

# 1. Stock Change webhook

Sent whenever the available stock of one or more of your products changes.

## Triggered by
- Stock received (Inwards).
- Stock picked / packed for an outwards order.
- An outwards order being cancelled (stock returned).
- Items removed from an outwards order (stock returned).
- A manual stock adjustment made in the warehouse.

## Payload
- **serial** - [A unique id for this notification.]
- **products** - [A list of the products whose stock changed.]
  - **referenceNumber** - [The Inwards / Outwards reference associated with the change.]
  - **barcode**
  - **change** - [The stock delta. Negative = decrease, positive = increase.]
  - **availableStock** - [The available stock after the change.]
  - **bizTimeUTC** - [A UTC datetime indicating when the change occurred.]
  - **notes** - [Optional. Nullable.]

## Example

**Request Headers**
```
Content-Type: application/json; charset=utf-8
Authorization: Basic RjYzNkFGNjM1OTNBRDM5RjUyQjpaNFpTUzRSUTJJRENMUjhCT0U=
```

**Request Body [json]**
``` json
{
    "serial": "9b1c0f2e-5a4d-4e3b-8f21-7c6d5e4a3b2c",
    "products": [
        {
            "referenceNumber": "ORD-10231",
            "barcode": "I-001",
            "change": -3,
            "availableStock": 4275,
            "bizTimeUTC": "2026-12-04T02:20:13",
            "notes": null
        }
    ]
}
```

***
***

# 2. Outwards Status & Tracking webhook

Sent whenever an outwards order's status changes, or when its carrier tracking is updated.

## Triggered by
- Order starts being processed (first item added) → **Processing**.
- All items picked → **Picked**.
- Packing completed → **Packed** (delivery order) or **Ready for Pickup** (pickup order).
- The delivery option (Pickup / Delivery) is changed on a completed order.
- Order cancelled → **Cancelled**.
- A pickup order is marked picked up → **Picked up**.
- Carrier tracking updates from the courier (In Transit, Delivered, etc.). Tracking updates for an
  order are **coalesced to one notification per order per polling cycle**, and may also advance the
  order to **Picked up**, **Partially Delivered**, or **Delivered**.

> Note: order **creation** does not trigger this webhook. The first notification you receive for an
> order is its first real status transition (Processing).

## Payload
- **companyId**
- **referenceNumber** - [The reference you supplied when creating the order.]
- **outwardsRef** - [Zappy's internal reference for the order.]
- **status** - [Current status. Refer to the 'Order status table' below.]
- **statusName** - [A description for `status`.]
- **serial** - [A unique id for this notification.]
- **timestamp** - [A UTC datetime indicating when the notification was generated.]
- **statusHistory** - [The order's full status transition history, oldest first.]
  - **status** - [Refer to the 'Order status table' below.]
  - **statusName**
  - **dateStatus** - [UTC datetime of the transition.]
  - **cancelReason** - [Nullable. Set when the order was cancelled.]
  - **statusNotes** - [Nullable.]
- **deliveries** - [A list of packages/consignments for the order.]
  - **carrier** - [Nullable.]
  - **consignmentRef** - [Nullable.]
  - **trackingRef** - [Nullable.]
  - **trackingLink** - [Nullable.]
  - **trackingStatus** - [Latest tracking status. Refer to the 'Tracking status table' below. Nullable.]
  - **trackingStatusName** - [A description for `trackingStatus`. Nullable.]
  - **statusHistory** - [The delivery's tracking history, oldest first.]
    - **status** - [Refer to the 'Tracking status table' below.]
    - **statusName**
    - **dateStatus** - [UTC datetime.]

*Order status table*
<table>
  <tr>
    <th>Status Code</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>1</td>
    <td>New</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Processing</td>
  </tr>
  <tr>
    <td>5</td>
    <td>Picked (waiting for packing)</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Packed</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Ready for Pickup</td>
  </tr>
  <tr>
    <td>6</td>
    <td>Picked up</td>
  </tr>
  <tr>
    <td>7</td>
    <td>Partially Delivered</td>
  </tr>
  <tr>
    <td>8</td>
    <td>Delivered</td>
  </tr>
  <tr>
    <td>9</td>
    <td>Cancelled</td>
  </tr>
</table>

*Tracking status table*
<table>
  <tr>
    <th>Tracking Status Code</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Picked Up</td>
  </tr>
  <tr>
    <td>2</td>
    <td>In Transit</td>
  </tr>
  <tr>
    <td>3</td>
    <td>At Depot</td>
  </tr>
  <tr>
    <td>4</td>
    <td>On Board</td>
  </tr>
  <tr>
    <td>6</td>
    <td>Delivered</td>
  </tr>
</table>

## Example

**Request Headers**
```
Content-Type: application/json; charset=utf-8
Authorization: Basic RjYzNkFGNjM1OTNBRDM5RjUyQjpaNFpTUzRSUTJJRENMUjhCT0U=
```

**Request Body [json]**
``` json
{
    "companyId": 2,
    "referenceNumber": "ORD-10231",
    "outwardsRef": "2-240409-0001",
    "status": "8",
    "statusName": "Delivered",
    "serial": "7c6d5e4a-3b2c-4e3b-8f21-9b1c0f2e5a4d",
    "timestamp": "2026-12-04T02:25:40",
    "statusHistory": [
        {
            "status": "2",
            "statusName": "Processing",
            "dateStatus": "2026-12-03T22:06:08",
            "cancelReason": null,
            "statusNotes": null
        },
        {
            "status": "5",
            "statusName": "Picked",
            "dateStatus": "2026-12-03T23:01:11",
            "cancelReason": null,
            "statusNotes": null
        },
        {
            "status": "3",
            "statusName": "Packed",
            "dateStatus": "2026-12-03T23:03:17",
            "cancelReason": null,
            "statusNotes": null
        }
    ],
    "deliveries": [
        {
            "carrier": "Fastway - ft_freight",
            "consignmentRef": "CN00xxxxxxxx",
            "trackingRef": "MX00xxxxxxxx",
            "trackingLink": "https://www.aramex.co.nz/tools/track?l=MX00xxxxxxxx",
            "trackingStatus": "6",
            "trackingStatusName": "Delivered",
            "statusHistory": [
                {
                    "status": "1",
                    "statusName": "Picked Up",
                    "dateStatus": "2026-12-04T02:20:13"
                },
                {
                    "status": "6",
                    "statusName": "Delivered",
                    "dateStatus": "2026-12-04T02:25:40"
                }
            ]
        }
    ]
}
```
