# LidlConnect API Documentation

Reference for `LidlConnect.py`, an unofficial Python client for the Lidl Connect Self-Care portal (Austria).

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Client](#client)
- [client.user](#clientuser)
- [client.usage](#clientusage)
- [client.tariffs](#clienttariffs)
- [client.invoices](#clientinvoices)
- [client.settings](#clientsettings)
- [client.credit](#clientcredit)
- [Caching](#caching)
- [Error Handling](#error-handling)

## Installation

```bash
pip install LidlConnect.py
```

The package is imported as `lidlconnect`. Requires Python 3.10+ (dependencies: `requests`, `beautifulsoup4`).

To work on the library itself:

```bash
git clone https://github.com/hatsuraide/LidlConnect.py.git
cd LidlConnect.py
pip install -e .
```

## Quick Start

```python
from lidlconnect import LidlConnect

with LidlConnect(identifier="069012345678", puk="12345678") as client:
    print(f"Name: {client.user.name}")
    print(f"Balance: {client.user.balance}")

    data = client.usage.data
    print(f"Data: {data['remaining']}/{data['total']} {data['unit']}")
    print(f"Package valid until: {client.usage.valid_to}")
```

The context manager logs in on entry and logs out on exit.

## Client

### `LidlConnect(identifier, puk=None, password=None)`

Create a client. Nothing is sent over the network until `initialize()` is called.

| Parameter | Type | Description |
| --- | --- | --- |
| `identifier` | `str` | Your phone number or customer ID |
| `puk` | `str`, optional | Your PUK code |
| `password` | `str`, optional | Your account password |

Either `puk` or `password` is required, otherwise `ValueError` is raised. If both are given, the PUK is used.

```python
client = LidlConnect(identifier="069012345678", puk="12345678")
client = LidlConnect(identifier="069012345678", password="yourPassword")
```

### `initialize() -> LidlConnect`

Logs in, loads the dashboard and extracts the CSRF token, user ID and endpoint ID. Returns the client itself, so calls can be chained. Raises `AuthError` if login or setup fails.

```python
client = LidlConnect("069012345678", puk="12345678").initialize()
```

### `logout() -> None`

Logs out and clears the session. It does nothing if the client is not initialized.

### Context manager

`with LidlConnect(...) as client:` calls `initialize()` on entry and `logout()` on exit.

### Automatic cleanup

The client registers an `atexit` hook and `SIGINT`/`SIGTERM` handlers that log out when the program exits or is killed. Registering the signal handlers means a client can only be created from the main thread.

### Properties

| Property | Type | Description |
| --- | --- | --- |
| `logged_in` | `bool` | `True` once `initialize()` has succeeded and until `logout()` |
| `user_id` | `Optional[int]` | User ID from the dashboard |
| `endpoint_id` | `Optional[int]` | Endpoint (SIM) ID from the dashboard |
| `csrf_token` | `Optional[str]` | CSRF token used for API requests |

The client uses the first endpoint of the first account.

### Sub-clients

The API is split into namespaces, which are available after `initialize()`:

`client.user`, `client.usage`, `client.tariffs`, `client.invoices`, `client.settings`, `client.credit`

Using any of them before `initialize()` raises `NotInitializedError`.

## client.user

Account and SIM information. All values come from one cached request.

### `get() -> dict`

Raw user data (`/customer/dashboard/login-check`). Cached for 30 seconds.

### Properties

| Property | Type | Description |
| --- | --- | --- |
| `name` | `Optional[str]` | Account holder's name |
| `phone_number` | `Optional[str]` | Phone number as returned by the API, e.g. `4369012345678` |
| `balance` | `Optional[float]` | Account balance |
| `bonus_balance` | `Optional[float]` | Bonus balance |
| `status` | `Optional[str]` | Endpoint status, e.g. `ACTIVE` |
| `has_password` | `bool` | Whether a password is set |
| `birth_date` | `Optional[str]` | Birth date |
| `customer_type` | `Optional[str]` | Customer type |
| `customer_language` | `Optional[str]` | Language preference |
| `activation_date` | `Optional[str]` | Activation date of the endpoint |
| `deactivation_date` | `Optional[str]` | Deactivation date of the endpoint |
| `imsi` | `Optional[str]` | IMSI of the SIM |
| `iccid` | `Optional[str]` | ICCID of the SIM |
| `is_esim` | `bool` | Whether the SIM is an eSIM |
| `notification_settings` | `Optional[dict]` | Notification preferences |
| `topup_settings` | `Optional[dict]` | Auto top-up settings |

```python
print(client.user.name, client.user.balance, client.user.is_esim)
```

## client.usage

Data and minute counters for the current tariff package.

### `get() -> dict`

Raw usage data (`/customer/usage/`). Cached for 30 seconds.

### Counters

Each counter returns `{"remaining", "total", "used", "unit"}`. If the counter does not exist, all numbers are `0` and `unit` is `""`.

| Property | Description |
| --- | --- |
| `data` | Domestic data |
| `eu_data` | EU roaming data |
| `minutes` | Voice and SMS |
| `international_minutes` | International voice and SMS |

```python
eu = client.usage.eu_data
print(f"EU data: {eu['remaining']}/{eu['total']} {eu['unit']}")
```

### Tariff package

| Property | Type | Description |
| --- | --- | --- |
| `tariff_name` | `Optional[str]` | Name of the active tariff package |
| `valid_from` | `Optional[str]` | Start of the package |
| `valid_to` | `Optional[str]` | End of the package |
| `next_renewal` | `Optional[str]` | Next renewal (prolongation) date |
| `gross_price` | `Optional[float]` | Gross price of the package |
| `download_speed` | `Optional[int]` | Download speed limit in bytes per second |
| `upload_speed` | `Optional[int]` | Upload speed limit in bytes per second |
| `queued` | `list[dict]` | Packages queued for activation |

## client.tariffs

Tariffs and add-on packages.

| Method | Returns | Description |
| --- | --- | --- |
| `get_available()` | `list[dict]` | All tariffs from the catalog (names, descriptions, pricing). Cached 60 s |
| `get_switchable()` | `list[dict]` | Tariffs you can switch to at the next billing cycle. Cached 30 s |
| `get_purchasable()` | `list[dict]` | Add-on packages you can buy right now. Cached 30 s |
| `get_balance()` | `dict` | `{"balance", "bonusBalance"}` |
| `switch(item_id)` | `bool` | Schedule a tariff switch for the next billing cycle |
| `buy(item_id)` | `bool` | Buy an add-on package immediately |

`switch` and `buy` return `True` on success and raise `APIError` otherwise. **`buy` spends real money**, so check `get_purchasable()` first.

```python
for pkg in client.tariffs.get_purchasable():
    print(pkg)
```

## client.invoices

Payment and call history.

| Method | Returns | Description |
| --- | --- | --- |
| `get_invoices()` | `list[dict]` | Card and banking top-ups. Cached 60 s |
| `get_vouchers()` | `list[dict]` | Consumed scratch-card vouchers. Cached 60 s |
| `get_calls(page=1, size=50)` | `dict` | Itemised call, SMS and data events: `{"events", "count", "filtered"}` |
| `get_config()` | `dict` | Invoice display config (months shown, available list types) |
| `get_timeline()` | `dict` | Combined timeline of all usage events. Cached 120 s |
| `download_calls()` | `bytes` | The call list as a file (PDF or CSV, depending on the server) |
| `total_spent()` | `float` | Sum of all invoices and vouchers, in euros |
| `last_payment_date` | `Optional[str]` | Date of the latest invoice or voucher (property) |

```python
print(f"Total spent: €{client.invoices.total_spent():.2f}")
print(f"Last payment: {client.invoices.last_payment_date}")

with open("calls.pdf", "wb") as f:
    f.write(client.invoices.download_calls())
```

`download_calls()` raises `requests.HTTPError` rather than `APIError` when the request fails.

## client.settings

Service, top-up, notification and privacy settings.

### Reading

| Method | Returns | Description |
| --- | --- | --- |
| `get_services()` | `list[dict]` | Service settings grouped by category (voicemail, calls/SMS, data, roaming). Cached 60 s |
| `get_topup()` | `dict` | Auto top-up settings. Cached 30 s |
| `get_consents()` | `dict` | Marketing consent settings. Cached 300 s |
| `get_egn()` | `dict` | Number masking: `{"maskPremiumNumbers", "maskNonPremiumNumbers"}`. Cached 300 s |

### Writing

All of these return `True` on success and raise `APIError` otherwise.

| Method | Description |
| --- | --- |
| `update_service(service_id, active)` | Turn a service on or off by ID, e.g. `"VOICEMAIL"` or `"VOICE_ROAMING"` |
| `update_topup(settings)` | Update auto top-up. `settings` is a dict with keys such as `enableThresholdTopup`, `thresholdTopupThreshold`, `thresholdTopupAmount`, `enablePriceBasedTopup` |
| `update_notifications(email_enabled, sms_enabled)` | Choose the notification channels |
| `update_egn(mask_premium, mask_non_premium)` | Update number masking |
| `update_consents(consents)` | Update the consent list (`list[dict]`) |

`update_service` looks up the full setting in `get_services()` first, so the server receives the right type and keys.

```python
client.settings.update_service("VOICE_ROAMING", active=False)
client.settings.update_notifications(email_enabled=True, sms_enabled=False)
```

## client.credit

Topping up credit.

| Method | Returns | Description |
| --- | --- | --- |
| `topup(code)` | `bool` | Redeem a scratch-card voucher code. Raises `APIError` on failure |
| `get_balance()` | `dict` | `{"balance", "bonusBalance"}` |
| `get_payment_channels(phone_number=None)` | `list[dict]` | Available payment channels. `phone_number` defaults to the logged-in account, in API format (`4369012345678`) |

```python
client.credit.topup("1234567890123456")
print(client.credit.get_balance())
```

`topup` does not clear the cache, so `client.user.balance` can show the old value for up to 30 seconds afterwards. `client.credit.get_balance()` always fetches fresh.

## Caching

Read methods are cached per client instance for a short time, to avoid repeated requests.

| Data | TTL |
| --- | --- |
| `user.get()`, `usage.get()` | 30 s |
| `tariffs.get_available()` | 60 s |
| `tariffs.get_switchable()`, `tariffs.get_purchasable()` | 30 s |
| `invoices.get_invoices()`, `invoices.get_vouchers()` | 60 s |
| `invoices.get_timeline()` | 120 s |
| `settings.get_services()` | 60 s |
| `settings.get_topup()` | 30 s |
| `settings.get_consents()`, `settings.get_egn()` | 300 s |

The `update_*` methods in `client.settings` clear the cache of the matching `get_*` method. Calls such as `get_calls()` and `get_balance()` are never cached.

## Error Handling

All exceptions inherit from `LidlConnectError` and can be imported from `lidlconnect`.

| Exception | Raised when |
| --- | --- |
| `LidlConnectError` | Base class for everything below |
| `AuthError` | Login failed, or the dashboard could not be read during `initialize()` |
| `APIError` | The server returned an error status. Has `status_code`, and the message contains the response body |
| `NotInitializedError` | A sub-client was used before `initialize()` |

A missing `puk`/`password` raises a plain `ValueError` from the constructor.

```python
from lidlconnect import LidlConnect, AuthError, APIError

try:
    with LidlConnect(identifier="069012345678", puk="12345678") as client:
        print(client.user.balance)
except AuthError as e:
    print(f"Login failed: {e}")
except APIError as e:
    print(f"API error {e.status_code}: {e}")
```

Properties such as `client.user.name` return `None` when the data is missing. They still raise `APIError` or `NotInitializedError` if the underlying request fails.
