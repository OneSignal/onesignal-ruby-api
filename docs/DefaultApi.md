# OneSignal::DefaultApi

All URIs are relative to *https://api.onesignal.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**cancel_notification**](DefaultApi.md#cancel_notification) | **DELETE** /notifications/{notification_id} | Stop a scheduled or currently outgoing notification |
| [**copy_template_to_app**](DefaultApi.md#copy_template_to_app) | **POST** /templates/{template_id}/copy_to_app | Copy template to another app |
| [**create_alias**](DefaultApi.md#create_alias) | **PATCH** /apps/{app_id}/users/by/{alias_label}/{alias_id}/identity |  |
| [**create_alias_by_subscription**](DefaultApi.md#create_alias_by_subscription) | **PATCH** /apps/{app_id}/subscriptions/{subscription_id}/user/identity |  |
| [**create_api_key**](DefaultApi.md#create_api_key) | **POST** /apps/{app_id}/auth/tokens | Create API key |
| [**create_app**](DefaultApi.md#create_app) | **POST** /apps | Create an app |
| [**create_custom_events**](DefaultApi.md#create_custom_events) | **POST** /apps/{app_id}/custom_events | Create custom events |
| [**create_in_app_message**](DefaultApi.md#create_in_app_message) | **POST** /apps/{app_id}/in_app_messages | Create in-app message |
| [**create_journey**](DefaultApi.md#create_journey) | **POST** /apps/{app_id}/journeys | Create journey |
| [**create_notification**](DefaultApi.md#create_notification) | **POST** /notifications | Create notification |
| [**create_segment**](DefaultApi.md#create_segment) | **POST** /apps/{app_id}/segments | Create Segment |
| [**create_subscription**](DefaultApi.md#create_subscription) | **POST** /apps/{app_id}/users/by/{alias_label}/{alias_id}/subscriptions |  |
| [**create_template**](DefaultApi.md#create_template) | **POST** /templates | Create template |
| [**create_user**](DefaultApi.md#create_user) | **POST** /apps/{app_id}/users |  |
| [**delete_alias**](DefaultApi.md#delete_alias) | **DELETE** /apps/{app_id}/users/by/{alias_label}/{alias_id}/identity/{alias_label_to_delete} |  |
| [**delete_api_key**](DefaultApi.md#delete_api_key) | **DELETE** /apps/{app_id}/auth/tokens/{token_id} | Delete API key |
| [**delete_in_app_message**](DefaultApi.md#delete_in_app_message) | **DELETE** /apps/{app_id}/in_app_messages/{in_app_message_id} | Delete in-app message |
| [**delete_journey**](DefaultApi.md#delete_journey) | **DELETE** /apps/{app_id}/journeys/{journey_id} | Delete journey |
| [**delete_segment**](DefaultApi.md#delete_segment) | **DELETE** /apps/{app_id}/segments/{segment_id} | Delete Segment |
| [**delete_subscription**](DefaultApi.md#delete_subscription) | **DELETE** /apps/{app_id}/subscriptions/{subscription_id} |  |
| [**delete_template**](DefaultApi.md#delete_template) | **DELETE** /templates/{template_id} | Delete template |
| [**delete_user**](DefaultApi.md#delete_user) | **DELETE** /apps/{app_id}/users/by/{alias_label}/{alias_id} |  |
| [**duplicate_journey**](DefaultApi.md#duplicate_journey) | **POST** /apps/{app_id}/journeys/{journey_id}/duplicate | Duplicate journey |
| [**estimate_notification_recipients**](DefaultApi.md#estimate_notification_recipients) | **POST** /notifications/count-unsaved | Estimate notification recipients |
| [**export_events**](DefaultApi.md#export_events) | **POST** /notifications/{notification_id}/export_events | Export CSV of Events |
| [**export_subscriptions**](DefaultApi.md#export_subscriptions) | **POST** /players/csv_export?app_id&#x3D;{app_id} | Export CSV of Subscriptions |
| [**get_aliases**](DefaultApi.md#get_aliases) | **GET** /apps/{app_id}/users/by/{alias_label}/{alias_id}/identity |  |
| [**get_aliases_by_subscription**](DefaultApi.md#get_aliases_by_subscription) | **GET** /apps/{app_id}/subscriptions/{subscription_id}/user/identity |  |
| [**get_app**](DefaultApi.md#get_app) | **GET** /apps/{app_id} | View an app |
| [**get_apps**](DefaultApi.md#get_apps) | **GET** /apps | View apps |
| [**get_email_provider_metrics**](DefaultApi.md#get_email_provider_metrics) | **GET** /apps/{app_id}/email_analytics/provider_metrics | Get email inbox provider metrics |
| [**get_email_provider_metrics_timeseries**](DefaultApi.md#get_email_provider_metrics_timeseries) | **GET** /apps/{app_id}/email_analytics/provider_metrics_timeseries | Get email inbox provider metrics over time |
| [**get_email_reputation**](DefaultApi.md#get_email_reputation) | **GET** /apps/{app_id}/email_analytics/delivery_metrics | Get email reputation statistics |
| [**get_journey_schema**](DefaultApi.md#get_journey_schema) | **GET** /journeys/schema | Get Journey schema |
| [**get_notification**](DefaultApi.md#get_notification) | **GET** /notifications/{notification_id} | View notification |
| [**get_notification_history**](DefaultApi.md#get_notification_history) | **POST** /notifications/{notification_id}/history | Notification History |
| [**get_notifications**](DefaultApi.md#get_notifications) | **GET** /notifications | View notifications |
| [**get_outcomes**](DefaultApi.md#get_outcomes) | **GET** /apps/{app_id}/outcomes | View Outcomes |
| [**get_segment**](DefaultApi.md#get_segment) | **GET** /apps/{app_id}/segments/{segment_id} | View Segment |
| [**get_segments**](DefaultApi.md#get_segments) | **GET** /apps/{app_id}/segments | Get Segments |
| [**get_user**](DefaultApi.md#get_user) | **GET** /apps/{app_id}/users/by/{alias_label}/{alias_id} |  |
| [**list_audit_logs**](DefaultApi.md#list_audit_logs) | **GET** /organizations/{organization_id}/audit_logs | List audit logs |
| [**pause_or_resume_in_app_message**](DefaultApi.md#pause_or_resume_in_app_message) | **PUT** /apps/{app_id}/in_app_messages/{in_app_message_id}/set_enabled | Pause or resume in-app message |
| [**rotate_api_key**](DefaultApi.md#rotate_api_key) | **POST** /apps/{app_id}/auth/tokens/{token_id}/rotate | Rotate API key |
| [**start_live_activity**](DefaultApi.md#start_live_activity) | **POST** /apps/{app_id}/activities/activity/{activity_type} | Start Live Activity |
| [**transfer_subscription**](DefaultApi.md#transfer_subscription) | **PATCH** /apps/{app_id}/subscriptions/{subscription_id}/owner |  |
| [**unsubscribe_email_with_token**](DefaultApi.md#unsubscribe_email_with_token) | **POST** /apps/{app_id}/notifications/{notification_id}/unsubscribe | Unsubscribe with token |
| [**update_api_key**](DefaultApi.md#update_api_key) | **PATCH** /apps/{app_id}/auth/tokens/{token_id} | Update API key |
| [**update_app**](DefaultApi.md#update_app) | **PUT** /apps/{app_id} | Update an app |
| [**update_in_app_message**](DefaultApi.md#update_in_app_message) | **PUT** /apps/{app_id}/in_app_messages/{in_app_message_id} | Update in-app message |
| [**update_journey**](DefaultApi.md#update_journey) | **PATCH** /apps/{app_id}/journeys/{journey_id} | Update journey |
| [**update_journey_node**](DefaultApi.md#update_journey_node) | **PATCH** /apps/{app_id}/journeys/{journey_id}/nodes/{node_id} | Update journey node |
| [**update_live_activity**](DefaultApi.md#update_live_activity) | **POST** /apps/{app_id}/live_activities/{activity_id}/notifications | Update a Live Activity via Push |
| [**update_segment**](DefaultApi.md#update_segment) | **PATCH** /apps/{app_id}/segments/{segment_id} | Update Segment |
| [**update_subscription**](DefaultApi.md#update_subscription) | **PATCH** /apps/{app_id}/subscriptions/{subscription_id} |  |
| [**update_subscription_by_token**](DefaultApi.md#update_subscription_by_token) | **PATCH** /apps/{app_id}/subscriptions_by_token/{token_type}/{token} | Update subscription by token |
| [**update_template**](DefaultApi.md#update_template) | **PATCH** /templates/{template_id} | Update template |
| [**update_user**](DefaultApi.md#update_user) | **PATCH** /apps/{app_id}/users/by/{alias_label}/{alias_id} |  |
| [**view_api_keys**](DefaultApi.md#view_api_keys) | **GET** /apps/{app_id}/auth/tokens | View API keys |
| [**view_in_app_message**](DefaultApi.md#view_in_app_message) | **GET** /apps/{app_id}/in_app_messages/{in_app_message_id} | View in-app message |
| [**view_in_app_message_stats**](DefaultApi.md#view_in_app_message_stats) | **GET** /apps/{app_id}/in_app_messages/{in_app_message_id}/stats | View in-app message stats |
| [**view_in_app_messages**](DefaultApi.md#view_in_app_messages) | **GET** /apps/{app_id}/in_app_messages | View in-app messages |
| [**view_journey**](DefaultApi.md#view_journey) | **GET** /apps/{app_id}/journeys/{journey_id} | View journey |
| [**view_journey_stats**](DefaultApi.md#view_journey_stats) | **GET** /apps/{app_id}/journeys/{journey_id}/stats | View journey stats |
| [**view_journeys**](DefaultApi.md#view_journeys) | **GET** /apps/{app_id}/journeys | View journeys |
| [**view_template**](DefaultApi.md#view_template) | **GET** /templates/{template_id} | View template |
| [**view_templates**](DefaultApi.md#view_templates) | **GET** /templates | View templates |

## Common patterns

The per-endpoint examples below illustrate one specific call each. This section covers patterns that apply to most operations.

### Authentication

Every operation requires either a **REST API Key** (App-scoped, used by ~77% of endpoints) or an **Organization API Key** (used by the remaining ~23% — the app-management endpoints `get_apps` / `create_app` / `get_app` / `update_app` / `copy_template_to_app`, plus the API-key administration endpoints `view_api_keys` / `create_api_key` / `delete_api_key` / `update_api_key` / `rotate_api_key`). The two are not interchangeable. The "Authorization" row on each endpoint below lists the exact scheme.

### Idempotency

`POST /notifications` accepts a top-level `idempotency_key` (UUIDv4) that the server uses for request dedup within a **30-day window**. Pass a freshly-generated UUID per logical send so that network-level retries are safe. Never reuse a key across distinct sends — the server returns the original response instead of acting on the new payload. The hero `create_notification` example below demonstrates the call.

Prefer the bundled `create_notification_with_retry` helper over wiring this up by hand: it generates the key when absent (a caller-provided key is respected), retries 429 / 503 / connection errors with the **same** key (honoring `Retry-After`, exponential backoff otherwise; `max_retries` / `base_delay` configurable), fails fast on other errors, and reports via `was_replayed` whether the server answered from a previously completed request (`Idempotent-Replayed` response header). It is available as a `DefaultApi` method so the call mirrors `create_notification`:

```ruby
result = api_instance.create_notification_with_retry(notification)
puts "#{result.response.id} replayed=#{result.was_replayed}"
```

### Error handling

When a request fails, the SDK raises `OneSignal::ApiError`. The HTTP status code is `e.code` (Integer); the parsed error body is `e.response_body` (String — the raw JSON envelope). Response headers are available via `e.response_headers`. Most envelopes match `{ "errors": ["..."] }` (an array of strings) but a few endpoints return `{ "errors": [{"code": ..., "title": ..., "meta": {...}}] }` (an array of structured error objects — used by `POST /apps/{app_id}/users` 409 conflict, see `CreateUserConflictResponse`), `{ "errors": "..." }` (string), or `{ "success": false }` (no `errors` field at all). Robust error-handling code should tolerate all four shapes. The `e.error_messages` method does this for you, normalizing every shape to a flat `Array<String>` (empty when the body carries no `errors`). To branch on a specific error without hard-coding message strings, test membership against the generated [`OneSignal::Errors`](https://github.com/OneSignal/onesignal-ruby-api/blob/master/lib/onesignal/errors.rb) catalog — e.g. `e.error_messages.include?(OneSignal::Errors::NO_TARGETING_SPECIFIED)`.

### Polymorphic 200 from POST /notifications

`CreateNotificationSuccessResponse` has two distinct shapes that share the same schema; branch on `id`:
- **Success** — `id` is a non-empty UUID. `errors`, if present, is an object keyed by recipient-identifier type (`invalid_player_ids`, `invalid_external_user_ids`, `invalid_aliases`, ...) listing recipients that were skipped (partial-success path).
- **No-send** — `id` is the empty string `""`. `errors` is a string array with the sentinel reason, typically `["All included players are not subscribed"]`.

The hero `create_notification` example below demonstrates the branch pattern explicitly.

### Targeting users by External ID

Set `include_aliases.external_id` to a list of External IDs and set `target_channel` to `push` / `email` / `sms`. The alias label must be the literal string `external_id` — camelCase variants such as `externalId` are silently ignored and yield zero recipients. **Do not confuse** this with the deprecated top-level `external_id` notification field — a separate correlation/idempotency field with its own 30-day dedup keyspace (parallel to `idempotency_key`, not an alias) and no targeting effect.


## cancel_notification

> <GenericSuccessBoolResponse> cancel_notification(app_id, notification_id)

Stop a scheduled or currently outgoing notification

Used to stop a scheduled or currently outgoing notification

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
notification_id = 'b3a0c8bd-3a4c-4b22-9a73-3f1a8c2d1b88' # String | 

begin
  # Stop a scheduled or currently outgoing notification
  result = api_instance.cancel_notification(app_id, notification_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->cancel_notification: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the cancel_notification_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GenericSuccessBoolResponse>, Integer, Hash)> cancel_notification_with_http_info(app_id, notification_id)

```ruby
begin
  # Stop a scheduled or currently outgoing notification
  data, status_code, headers = api_instance.cancel_notification_with_http_info(app_id, notification_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GenericSuccessBoolResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->cancel_notification_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **notification_id** | **String** |  |  |

### Return type

[**GenericSuccessBoolResponse**](GenericSuccessBoolResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## copy_template_to_app

> <TemplateResource> copy_template_to_app(template_id, app_id, copy_template_request)

Copy template to another app

Copy a template to a destination app.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: organization_api_key
  config.organization_api_key = 'YOUR_ORGANIZATION_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
template_id = 'e4d3c2b1-a09f-4f1e-8d7c-6b5a4f3e2d1c' # String | 
app_id = 'YOUR_APP_ID' # String | 
copy_template_request = OneSignal::CopyTemplateRequest.new({target_app_id: 'YOUR_TARGET_APP_ID'}) # CopyTemplateRequest | 

begin
  # Copy template to another app
  result = api_instance.copy_template_to_app(template_id, app_id, copy_template_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->copy_template_to_app: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the copy_template_to_app_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TemplateResource>, Integer, Hash)> copy_template_to_app_with_http_info(template_id, app_id, copy_template_request)

```ruby
begin
  # Copy template to another app
  data, status_code, headers = api_instance.copy_template_to_app_with_http_info(template_id, app_id, copy_template_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TemplateResource>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->copy_template_to_app_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** |  |  |
| **app_id** | **String** |  |  |
| **copy_template_request** | [**CopyTemplateRequest**](CopyTemplateRequest.md) |  |  |

### Return type

[**TemplateResource**](TemplateResource.md)

### Authorization

[organization_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_alias

> <UserIdentityBody> create_alias(app_id, alias_label, alias_id, user_identity_body)



Upserts one or more Aliases to an existing User identified by (:alias_label, :alias_id).

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
alias_label = 'external_id' # String | 
alias_id = 'YOUR_USER_EXTERNAL_ID' # String | 
user_identity_body = OneSignal::UserIdentityBody.new # UserIdentityBody | 

begin
  
  result = api_instance.create_alias(app_id, alias_label, alias_id, user_identity_body)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_alias: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the create_alias_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UserIdentityBody>, Integer, Hash)> create_alias_with_http_info(app_id, alias_label, alias_id, user_identity_body)

```ruby
begin
  
  data, status_code, headers = api_instance.create_alias_with_http_info(app_id, alias_label, alias_id, user_identity_body)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UserIdentityBody>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_alias_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **alias_label** | **String** |  |  |
| **alias_id** | **String** |  |  |
| **user_identity_body** | [**UserIdentityBody**](UserIdentityBody.md) |  |  |

### Return type

[**UserIdentityBody**](UserIdentityBody.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_alias_by_subscription

> <UserIdentityBody> create_alias_by_subscription(app_id, subscription_id, user_identity_body)



Upserts one or more Aliases for the User identified by :subscription_id.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
subscription_id = '7e4c5b9a-1f60-4d07-9b1a-2e8c8d2cae51' # String | 
user_identity_body = OneSignal::UserIdentityBody.new # UserIdentityBody | 

begin
  
  result = api_instance.create_alias_by_subscription(app_id, subscription_id, user_identity_body)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_alias_by_subscription: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the create_alias_by_subscription_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UserIdentityBody>, Integer, Hash)> create_alias_by_subscription_with_http_info(app_id, subscription_id, user_identity_body)

```ruby
begin
  
  data, status_code, headers = api_instance.create_alias_by_subscription_with_http_info(app_id, subscription_id, user_identity_body)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UserIdentityBody>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_alias_by_subscription_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **subscription_id** | **String** |  |  |
| **user_identity_body** | [**UserIdentityBody**](UserIdentityBody.md) |  |  |

### Return type

[**UserIdentityBody**](UserIdentityBody.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_api_key

> <CreateApiKeyResponse> create_api_key(app_id, create_api_key_request)

Create API key

Use this API to create a new App API Key (also called a Rich Authentication Token) for a specific OneSignal app. These keys are used to authenticate API requests at the app level and offer enhanced security features, including optional IP allowlisting.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: organization_api_key
  config.organization_api_key = 'YOUR_ORGANIZATION_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
create_api_key_request = OneSignal::CreateApiKeyRequest.new # CreateApiKeyRequest | 

begin
  # Create API key
  result = api_instance.create_api_key(app_id, create_api_key_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_api_key: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the create_api_key_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateApiKeyResponse>, Integer, Hash)> create_api_key_with_http_info(app_id, create_api_key_request)

```ruby
begin
  # Create API key
  data, status_code, headers = api_instance.create_api_key_with_http_info(app_id, create_api_key_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateApiKeyResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_api_key_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **create_api_key_request** | [**CreateApiKeyRequest**](CreateApiKeyRequest.md) |  |  |

### Return type

[**CreateApiKeyResponse**](CreateApiKeyResponse.md)

### Authorization

[organization_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_app

> <App> create_app(app)

Create an app

Creates a new OneSignal app

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: organization_api_key
  config.organization_api_key = 'YOUR_ORGANIZATION_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app = OneSignal::App.new # App | 

begin
  # Create an app
  result = api_instance.create_app(app)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_app: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the create_app_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<App>, Integer, Hash)> create_app_with_http_info(app)

```ruby
begin
  # Create an app
  data, status_code, headers = api_instance.create_app_with_http_info(app)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <App>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_app_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app** | [**App**](App.md) |  |  |

### Return type

[**App**](App.md)

### Authorization

[organization_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_custom_events

> Object create_custom_events(app_id, custom_events_request)

Create custom events

The Custom Events API allows you to record user events. Custom events can represent any action users take in your application, such as completing a purchase, viewing content, or achieving milestones.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
custom_events_request = OneSignal::CustomEventsRequest.new({events: [OneSignal::CustomEvent.new({name: 'YOUR_NAME'})]}) # CustomEventsRequest | 

begin
  # Create custom events
  result = api_instance.create_custom_events(app_id, custom_events_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_custom_events: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the create_custom_events_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Object, Integer, Hash)> create_custom_events_with_http_info(app_id, custom_events_request)

```ruby
begin
  # Create custom events
  data, status_code, headers = api_instance.create_custom_events_with_http_info(app_id, custom_events_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Object
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_custom_events_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **custom_events_request** | [**CustomEventsRequest**](CustomEventsRequest.md) |  |  |

### Return type

**Object**

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_in_app_message

> <InAppMessageIdResponse> create_in_app_message(app_id, create_in_app_message_request)

Create in-app message

Create a custom HTML in-app message with a schedule, audience, and triggers. Returns the `id` of the new in-app message. The in-app message is shown full screen with no margin.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
create_in_app_message_request = OneSignal::CreateInAppMessageRequest.new({is_draft: false, in_app_message: OneSignal::CreateInAppMessageInput.new({name: 'YOUR_IN_APP_MESSAGE_NAME', display_duration: 37, html: 'YOUR_HTML'})}) # CreateInAppMessageRequest | 

begin
  # Create in-app message
  result = api_instance.create_in_app_message(app_id, create_in_app_message_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_in_app_message: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the create_in_app_message_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InAppMessageIdResponse>, Integer, Hash)> create_in_app_message_with_http_info(app_id, create_in_app_message_request)

```ruby
begin
  # Create in-app message
  data, status_code, headers = api_instance.create_in_app_message_with_http_info(app_id, create_in_app_message_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InAppMessageIdResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_in_app_message_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **create_in_app_message_request** | [**CreateInAppMessageRequest**](CreateInAppMessageRequest.md) |  |  |

### Return type

[**InAppMessageIdResponse**](InAppMessageIdResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_journey

> <Journey> create_journey(app_id, create_journey_request)

Create journey

The Journeys API is in beta. Endpoints and response fields can still change. Create a new journey with an audience and a node graph. Journeys are always created in the draft state. The authenticated App API key must have permission to create journeys.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
create_journey_request = OneSignal::CreateJourneyRequest.new({name: 'YOUR_NAME'}) # CreateJourneyRequest | 

begin
  # Create journey
  result = api_instance.create_journey(app_id, create_journey_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_journey: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the create_journey_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Journey>, Integer, Hash)> create_journey_with_http_info(app_id, create_journey_request)

```ruby
begin
  # Create journey
  data, status_code, headers = api_instance.create_journey_with_http_info(app_id, create_journey_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Journey>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_journey_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **create_journey_request** | [**CreateJourneyRequest**](CreateJourneyRequest.md) |  |  |

### Return type

[**Journey**](Journey.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_notification

> <CreateNotificationSuccessResponse> create_notification(notification)

Create notification

Sends notifications to your users.  **Target by External ID (push example):** set `include_aliases` to `{ \"external_id\": [\"your-user-id\"] }` and set `target_channel` to `push` (or `email` / `sms` for those channels). Alias object keys must match API labels exactly (for example `external_id`, not camelCase).  **Do not confuse** the notification-level `external_id` field with External ID targeting: top-level `external_id` / `idempotency_key` are for idempotent notification requests only, not for selecting recipients.  **Targeting compatibility:** `include_aliases` must not be combined with other targeting modes (segments, filters, subscription IDs, legacy player IDs, etc.). Clients should send only one targeting strategy per request. 

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
require 'securerandom'

notification = OneSignal::Notification.new
notification.app_id = 'YOUR_APP_ID'
notification.contents = OneSignal::LanguageStringMap.new({ en: 'Hello from OneSignal!' })
notification.headings = OneSignal::LanguageStringMap.new({ en: 'Push Notification' })
notification.include_aliases = { 'external_id' => ['YOUR_USER_EXTERNAL_ID'] }
notification.target_channel = 'push'
# Idempotency key: a client-generated UUID that lets you safely retry on network failure.
# If two requests arrive with the same key inside the 30-day window, only the first is sent
# and the second returns the original response. Use SecureRandom.uuid — DO NOT reuse keys
# across logically distinct sends.
notification.idempotency_key = SecureRandom.uuid

begin
  # Create notification
  result = api_instance.create_notification(notification)
  # `result.id` discriminates the two HTTP 200 shapes. An empty string means no
  # notification was created (e.g. all targets were unreachable / not subscribed).
  # `result.errors` is polymorphic: an `Array<String>` in the no-subscribers case, or
  # a Hash keyed by recipient-identifier type (`invalid_player_ids`,
  # `invalid_external_user_ids`, `invalid_aliases`, ...) when the notification WAS
  # created but some recipients were skipped.
  if result.id.to_s.empty?
    puts "Notification was not sent: #{result.errors}"
  elsif result.errors
    puts "Notification created: #{result.id} (partial failures: #{result.errors})"
  else
    puts "Notification created: #{result.id}"
  end
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_notification: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using `create_notification_with_retry` (preferred for safe, idempotent retries)

The `create_notification_with_retry` method mirrors `create_notification` but generates the `idempotency_key` for you, transparently retries transient failures (HTTP 429 / 503 / connection errors) with the **same** key, and reports via `was_replayed` whether the server answered from a previously-completed request.

```ruby
require 'onesignal'

OneSignal.configure do |config|
  config.rest_api_key = 'YOUR_REST_API_KEY'
end

api_instance = OneSignal::DefaultApi.new
notification = OneSignal::Notification.new
notification.app_id = 'YOUR_APP_ID'
notification.contents = OneSignal::LanguageStringMap.new({ en: 'Hello from OneSignal!' })
notification.headings = OneSignal::LanguageStringMap.new({ en: 'Push Notification' })
notification.include_aliases = { 'external_id' => ['YOUR_USER_EXTERNAL_ID'] }
notification.target_channel = 'push'
# No idempotency_key set: the helper generates a UUIDv4 and reuses it across retries.

begin
  # max_retries / base_delay are optional (defaults: 3 retries, 1.0s backoff base).
  result = api_instance.create_notification_with_retry(notification, max_retries: 5, base_delay: 0.5)
  if result.was_replayed
    puts "Server replayed a prior send (no duplicate): #{result.response.id}"
  else
    puts "Notification created: #{result.response.id}"
  end
rescue OneSignal::ApiError => e
  # `e.error_messages` flattens any error-envelope shape to an Array<String>.
  puts "create_notification_with_retry failed: HTTP #{e.code} #{e.error_messages}"
end
```

#### Using the create_notification_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateNotificationSuccessResponse>, Integer, Hash)> create_notification_with_http_info(notification)

```ruby
begin
  # Create notification
  data, status_code, headers = api_instance.create_notification_with_http_info(notification)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateNotificationSuccessResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_notification_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **notification** | [**Notification**](Notification.md) |  |  |

### Return type

[**CreateNotificationSuccessResponse**](CreateNotificationSuccessResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_segment

> <CreateSegmentSuccessResponse> create_segment(app_id, opts)

Create Segment

Create a segment visible and usable in the dashboard and API - Required: OneSignal Paid Plan The Create Segment method is used when you want your server to programmatically create a segment instead of using the OneSignal Dashboard UI. Just like creating Segments from the dashboard you can pass in filters with multiple \"AND\" or \"OR\" operator's. &#x1F6A7; Does Not Update Segments This endpoint will only create segments, it does not edit or update currently created Segments. You will need to use the Delete Segment endpoint and re-create it with this endpoint to edit. 

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | The OneSignal App ID for your app.  Available in Keys & IDs.
opts = {
  segment: OneSignal::Segment.new({name: 'Inactive 30 days', filters: [OneSignal::Filter.new]}) # Segment | 
}

begin
  # Create Segment
  result = api_instance.create_segment(app_id, opts)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_segment: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the create_segment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateSegmentSuccessResponse>, Integer, Hash)> create_segment_with_http_info(app_id, opts)

```ruby
begin
  # Create Segment
  data, status_code, headers = api_instance.create_segment_with_http_info(app_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateSegmentSuccessResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_segment_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | The OneSignal App ID for your app.  Available in Keys &amp; IDs. |  |
| **segment** | [**Segment**](Segment.md) |  | [optional] |

### Return type

[**CreateSegmentSuccessResponse**](CreateSegmentSuccessResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_subscription

> <SubscriptionBody> create_subscription(app_id, alias_label, alias_id, subscription_body)



Creates a new Subscription under the User provided. Useful to add email addresses and SMS numbers to the User.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
alias_label = 'external_id' # String | 
alias_id = 'YOUR_USER_EXTERNAL_ID' # String | 
subscription_body = OneSignal::SubscriptionBody.new # SubscriptionBody | 

begin
  
  result = api_instance.create_subscription(app_id, alias_label, alias_id, subscription_body)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_subscription: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the create_subscription_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SubscriptionBody>, Integer, Hash)> create_subscription_with_http_info(app_id, alias_label, alias_id, subscription_body)

```ruby
begin
  
  data, status_code, headers = api_instance.create_subscription_with_http_info(app_id, alias_label, alias_id, subscription_body)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SubscriptionBody>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_subscription_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **alias_label** | **String** |  |  |
| **alias_id** | **String** |  |  |
| **subscription_body** | [**SubscriptionBody**](SubscriptionBody.md) |  |  |

### Return type

[**SubscriptionBody**](SubscriptionBody.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_template

> <TemplateResource> create_template(create_template_request)

Create template

Create reusable message templates for push, email, and SMS channels.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
create_template_request = OneSignal::CreateTemplateRequest.new({app_id: 'YOUR_APP_ID', name: 'YOUR_NAME', contents: OneSignal::LanguageStringMap.new}) # CreateTemplateRequest | 

begin
  # Create template
  result = api_instance.create_template(create_template_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_template: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the create_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TemplateResource>, Integer, Hash)> create_template_with_http_info(create_template_request)

```ruby
begin
  # Create template
  data, status_code, headers = api_instance.create_template_with_http_info(create_template_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TemplateResource>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_template_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_template_request** | [**CreateTemplateRequest**](CreateTemplateRequest.md) |  |  |

### Return type

[**TemplateResource**](TemplateResource.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_user

> <User> create_user(app_id, user)



Creates a User, optionally Subscriptions owned by the User as well as Aliases. Aliases provided in the payload will be used to look up an existing User.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
user = OneSignal::User.new # User | 

begin
  
  result = api_instance.create_user(app_id, user)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_user: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the create_user_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<User>, Integer, Hash)> create_user_with_http_info(app_id, user)

```ruby
begin
  
  data, status_code, headers = api_instance.create_user_with_http_info(app_id, user)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <User>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->create_user_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Reading the 409 conflict metadata

A `409` from this endpoint returns a `CreateUserConflictResponse` envelope. The `e.error_messages` method flattens each error to its `title`/`code` and omits the structured `meta` object (currently `conflicting_aliases`); parse it from the raw body when you need it:

```ruby
if e.code == 409
  JSON.parse(e.response_body)['errors'].each do |err|
    puts "#{err['title']} #{err.dig('meta', 'conflicting_aliases')}"
  end
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **user** | [**User**](User.md) |  |  |

### Return type

[**User**](User.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_alias

> <UserIdentityBody> delete_alias(app_id, alias_label, alias_id, alias_label_to_delete)



Deletes an alias by alias label

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
alias_label = 'external_id' # String | 
alias_id = 'YOUR_USER_EXTERNAL_ID' # String | 
alias_label_to_delete = 'external_id' # String | 

begin
  
  result = api_instance.delete_alias(app_id, alias_label, alias_id, alias_label_to_delete)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_alias: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the delete_alias_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UserIdentityBody>, Integer, Hash)> delete_alias_with_http_info(app_id, alias_label, alias_id, alias_label_to_delete)

```ruby
begin
  
  data, status_code, headers = api_instance.delete_alias_with_http_info(app_id, alias_label, alias_id, alias_label_to_delete)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UserIdentityBody>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_alias_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **alias_label** | **String** |  |  |
| **alias_id** | **String** |  |  |
| **alias_label_to_delete** | **String** |  |  |

### Return type

[**UserIdentityBody**](UserIdentityBody.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_api_key

> Object delete_api_key(app_id, token_id)

Delete API key

Delete a specific Rich Authentication Token (App API Key) for a OneSignal app. Requires your Organization API Key and the token’s unique ID, not the token value itself.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: organization_api_key
  config.organization_api_key = 'YOUR_ORGANIZATION_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
token_id = '0aa1b2c3-d4e5-46f7-8899-aabbccddeeff' # String | 

begin
  # Delete API key
  result = api_instance.delete_api_key(app_id, token_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_api_key: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the delete_api_key_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Object, Integer, Hash)> delete_api_key_with_http_info(app_id, token_id)

```ruby
begin
  # Delete API key
  data, status_code, headers = api_instance.delete_api_key_with_http_info(app_id, token_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Object
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_api_key_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **token_id** | **String** |  |  |

### Return type

**Object**

### Authorization

[organization_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_in_app_message

> <InAppMessageDeleteResponse> delete_in_app_message(app_id, in_app_message_id)

Delete in-app message

Permanently delete an in-app message by its UUID. Deletion cannot be undone. An in-app message used by a Journey cannot be deleted.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
in_app_message_id = 'YOUR_IN_APP_MESSAGE_ID' # String | UUID of the in-app message to delete.

begin
  # Delete in-app message
  result = api_instance.delete_in_app_message(app_id, in_app_message_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_in_app_message: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the delete_in_app_message_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InAppMessageDeleteResponse>, Integer, Hash)> delete_in_app_message_with_http_info(app_id, in_app_message_id)

```ruby
begin
  # Delete in-app message
  data, status_code, headers = api_instance.delete_in_app_message_with_http_info(app_id, in_app_message_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InAppMessageDeleteResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_in_app_message_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **in_app_message_id** | **String** | UUID of the in-app message to delete. |  |

### Return type

[**InAppMessageDeleteResponse**](InAppMessageDeleteResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_journey

> <GenericSuccessBoolResponse> delete_journey(app_id, journey_id)

Delete journey

The Journeys API is in beta. Endpoints and response fields can still change. Permanently delete a journey by its UUID. Returns { \"success\": true } on success. The authenticated App API key must have permission to delete journeys. Deleting a journey stops any in-flight users and cannot be undone. Archive a running journey instead if you need to keep its data.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
journey_id = 'YOUR_JOURNEY_ID' # String | UUID of the journey to delete.

begin
  # Delete journey
  result = api_instance.delete_journey(app_id, journey_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_journey: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the delete_journey_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GenericSuccessBoolResponse>, Integer, Hash)> delete_journey_with_http_info(app_id, journey_id)

```ruby
begin
  # Delete journey
  data, status_code, headers = api_instance.delete_journey_with_http_info(app_id, journey_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GenericSuccessBoolResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_journey_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **journey_id** | **String** | UUID of the journey to delete. |  |

### Return type

[**GenericSuccessBoolResponse**](GenericSuccessBoolResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_segment

> <GenericSuccessBoolResponse> delete_segment(app_id, segment_id)

Delete Segment

Delete a segment (not user devices) - Required: OneSignal Paid Plan You can delete a segment under your app by calling this API. You must provide an API key in the Authorization header that has admin access on the app. The segment_id can be found in the URL of the segment when viewing it in the dashboard. 

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | The OneSignal App ID for your app.  Available in Keys & IDs.
segment_id = 'd6c5a3e1-9f17-44a1-9d10-7c0e4a2b1c8e' # String | The segment's unique identifier. In the dashboard, go to Audience > Segments, open the segment's options menu, and select Copy segment ID. You can also get it from the View Segments API or the segment's URL in the dashboard.

begin
  # Delete Segment
  result = api_instance.delete_segment(app_id, segment_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_segment: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the delete_segment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GenericSuccessBoolResponse>, Integer, Hash)> delete_segment_with_http_info(app_id, segment_id)

```ruby
begin
  # Delete Segment
  data, status_code, headers = api_instance.delete_segment_with_http_info(app_id, segment_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GenericSuccessBoolResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_segment_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | The OneSignal App ID for your app.  Available in Keys &amp; IDs. |  |
| **segment_id** | **String** | The segment&#39;s unique identifier. In the dashboard, go to Audience &gt; Segments, open the segment&#39;s options menu, and select Copy segment ID. You can also get it from the View Segments API or the segment&#39;s URL in the dashboard. |  |

### Return type

[**GenericSuccessBoolResponse**](GenericSuccessBoolResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_subscription

> delete_subscription(app_id, subscription_id)



Deletes the Subscription.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
subscription_id = '7e4c5b9a-1f60-4d07-9b1a-2e8c8d2cae51' # String | 

begin
  
  api_instance.delete_subscription(app_id, subscription_id)
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_subscription: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the delete_subscription_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_subscription_with_http_info(app_id, subscription_id)

```ruby
begin
  
  data, status_code, headers = api_instance.delete_subscription_with_http_info(app_id, subscription_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_subscription_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **subscription_id** | **String** |  |  |

### Return type

nil (empty response body)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_template

> <GenericSuccessBoolResponse> delete_template(template_id, app_id)

Delete template

Delete a template by id.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
template_id = 'e4d3c2b1-a09f-4f1e-8d7c-6b5a4f3e2d1c' # String | 
app_id = 'YOUR_APP_ID' # String | 

begin
  # Delete template
  result = api_instance.delete_template(template_id, app_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_template: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the delete_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GenericSuccessBoolResponse>, Integer, Hash)> delete_template_with_http_info(template_id, app_id)

```ruby
begin
  # Delete template
  data, status_code, headers = api_instance.delete_template_with_http_info(template_id, app_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GenericSuccessBoolResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_template_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** |  |  |
| **app_id** | **String** |  |  |

### Return type

[**GenericSuccessBoolResponse**](GenericSuccessBoolResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## delete_user

> delete_user(app_id, alias_label, alias_id)



Removes the User identified by (:alias_label, :alias_id), and all Subscriptions and Aliases

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
alias_label = 'external_id' # String | 
alias_id = 'YOUR_USER_EXTERNAL_ID' # String | 

begin
  
  api_instance.delete_user(app_id, alias_label, alias_id)
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_user: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the delete_user_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_user_with_http_info(app_id, alias_label, alias_id)

```ruby
begin
  
  data, status_code, headers = api_instance.delete_user_with_http_info(app_id, alias_label, alias_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->delete_user_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **alias_label** | **String** |  |  |
| **alias_id** | **String** |  |  |

### Return type

nil (empty response body)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## duplicate_journey

> <Journey> duplicate_journey(app_id, journey_id, opts)

Duplicate journey

The Journeys API is in beta. Endpoints and response fields can still change. Copy an existing journey into a new draft. The source does not change. The copy is always a draft, and started_at and archived_at are null. If you omit the body, or omit overrides, the copy keeps the source description, audience, nodes, early_exit, and reentry_rules. The copy takes the source name plus \" (Copy)\". The copy does not keep schedule. Send schedule under overrides to set it. Server-controlled fields are rejected with 400. The authenticated App API key must have permission to create journeys.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
journey_id = 'YOUR_JOURNEY_ID' # String | UUID of the journey to copy.
opts = {
  duplicate_journey_request: OneSignal::DuplicateJourneyRequest.new # DuplicateJourneyRequest | 
}

begin
  # Duplicate journey
  result = api_instance.duplicate_journey(app_id, journey_id, opts)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->duplicate_journey: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the duplicate_journey_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Journey>, Integer, Hash)> duplicate_journey_with_http_info(app_id, journey_id, opts)

```ruby
begin
  # Duplicate journey
  data, status_code, headers = api_instance.duplicate_journey_with_http_info(app_id, journey_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Journey>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->duplicate_journey_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **journey_id** | **String** | UUID of the journey to copy. |  |
| **duplicate_journey_request** | [**DuplicateJourneyRequest**](DuplicateJourneyRequest.md) |  | [optional] |

### Return type

[**Journey**](Journey.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## estimate_notification_recipients

> <EstimateNotificationRecipientsSuccessResponse> estimate_notification_recipients(estimate_notification_recipients_request)

Estimate notification recipients

Returns the estimated number of recipients for a notification's targeting, without creating or sending anything. The returned `count` reflects the same audience-size estimate you would see under \"Choose your target audience\" when composing a message. It is based on the user targeting method you've set and the specific platforms the message is targeted to send to. This endpoint only supports a subset of targeting parameters: `included_segments` is required (its `\"All\"` shorthand targets every subscriber), and `excluded_segments`, `filters`, `include_aliases`, and `target_channel` narrow that audience further. Use `target_channel` to select platforms. `include_subscription_ids` and the other raw subscription id/token fields, and the individual `isIos` / `isAndroid` / etc. platform flags, are not supported. All other notification fields (content, delivery options, and so on) are accepted, but ignored. 

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
estimate_notification_recipients_request = OneSignal::EstimateNotificationRecipientsRequest.new({app_id: 'YOUR_APP_ID'}) # EstimateNotificationRecipientsRequest | 

begin
  # Estimate notification recipients
  result = api_instance.estimate_notification_recipients(estimate_notification_recipients_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->estimate_notification_recipients: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the estimate_notification_recipients_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EstimateNotificationRecipientsSuccessResponse>, Integer, Hash)> estimate_notification_recipients_with_http_info(estimate_notification_recipients_request)

```ruby
begin
  # Estimate notification recipients
  data, status_code, headers = api_instance.estimate_notification_recipients_with_http_info(estimate_notification_recipients_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EstimateNotificationRecipientsSuccessResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->estimate_notification_recipients_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **estimate_notification_recipients_request** | [**EstimateNotificationRecipientsRequest**](EstimateNotificationRecipientsRequest.md) |  |  |

### Return type

[**EstimateNotificationRecipientsSuccessResponse**](EstimateNotificationRecipientsSuccessResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## export_events

> <ExportEventsSuccessResponse> export_events(notification_id, app_id)

Export CSV of Events

Generate a compressed CSV report of all of the events data for a notification. This will return a URL immediately upon success but it may take several minutes for the CSV to become available at that URL depending on the volume of data. Only one export can be in-progress per OneSignal account at any given time.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
notification_id = 'b3a0c8bd-3a4c-4b22-9a73-3f1a8c2d1b88' # String | The ID of the notification to export events from.
app_id = 'YOUR_APP_ID' # String | The ID of the app that the notification belongs to.

begin
  # Export CSV of Events
  result = api_instance.export_events(notification_id, app_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->export_events: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the export_events_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ExportEventsSuccessResponse>, Integer, Hash)> export_events_with_http_info(notification_id, app_id)

```ruby
begin
  # Export CSV of Events
  data, status_code, headers = api_instance.export_events_with_http_info(notification_id, app_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ExportEventsSuccessResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->export_events_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **notification_id** | **String** | The ID of the notification to export events from. |  |
| **app_id** | **String** | The ID of the app that the notification belongs to. |  |

### Return type

[**ExportEventsSuccessResponse**](ExportEventsSuccessResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## export_subscriptions

> <ExportSubscriptionsSuccessResponse> export_subscriptions(app_id, opts)

Export CSV of Subscriptions

Generate a compressed CSV export of all of your current user data This method can be used to generate a compressed CSV export of all of your current user data. It is a much faster alternative than retrieving this data using the /players API endpoint. The file will be compressed using GZip. The file may take several minutes to generate depending on the number of users in your app. The URL generated will be available for 3 days and includes random v4 uuid as part of the resource name to be unguessable. &#x1F6A7; 403 Error Responses          You can test if it is complete by making a GET request to the csv_file_url value. This file may take time to generate depending on how many device records are being pulled. If the file is not ready, a 403 error will be returned. Otherwise the file itself will be returned. &#x1F6A7; Requires Authentication Key Requires your OneSignal App's REST API Key, available in Keys & IDs. &#x1F6A7; Concurrent Exports Only one concurrent export is allowed per OneSignal account. Please ensure you have successfully downloaded the .csv.gz file before exporting another app. CSV File Format: - Default Columns:   | Field | Details |   | --- | --- |   | id | OneSignal Player Id |   | identifier | Push Token |   | session_count | Number of times they visited the app or site   | language | Device language code |   | timezone | Number of seconds away from UTC. Example: -28800 |   | game_version | Version of your mobile app gathered from Android Studio versionCode in your App/build.gradle and iOS uses kCFBundleVersionKey in Xcode. |   | device_os | Device Operating System Version. Example: 80 = Chrome 80, 9 = Android 9 |   | device_type | Device Operating System Type |   | device_model | Device Hardware String Code. Example: Mobile Web Subscribers will have `Linux armv` |   | ad_id | Based on the Google Advertising Id for Android, identifierForVendor for iOS. OptedOut means user turned off Advertising tracking on the device. |   | tags | Current OneSignal Data Tags on the device. |   | last_active | Date and time the user last opened the mobile app or visited the site. |   | playtime | Total amount of time in seconds the user had the mobile app open. |   | amount_spent |  Mobile only - amount spent in USD on In-App Purchases. |    | created_at | Date and time the device record was created in OneSignal. Mobile - first time they opened the app with OneSignal SDK. Web - first time the user subscribed to the site. |   | invalid_identifier | t = unsubscribed, f = subscibed |   | badge_count | Current number of badges on the device | - Extra Columns: set extra_fields in the request body. The extra_fields description lists the supported values. 

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | The app ID that you want to export devices from
opts = {
  export_subscriptions_request_body: OneSignal::ExportSubscriptionsRequestBody.new # ExportSubscriptionsRequestBody | 
}

begin
  # Export CSV of Subscriptions
  result = api_instance.export_subscriptions(app_id, opts)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->export_subscriptions: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the export_subscriptions_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ExportSubscriptionsSuccessResponse>, Integer, Hash)> export_subscriptions_with_http_info(app_id, opts)

```ruby
begin
  # Export CSV of Subscriptions
  data, status_code, headers = api_instance.export_subscriptions_with_http_info(app_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ExportSubscriptionsSuccessResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->export_subscriptions_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | The app ID that you want to export devices from |  |
| **export_subscriptions_request_body** | [**ExportSubscriptionsRequestBody**](ExportSubscriptionsRequestBody.md) |  | [optional] |

### Return type

[**ExportSubscriptionsSuccessResponse**](ExportSubscriptionsSuccessResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_aliases

> <UserIdentityBody> get_aliases(app_id, alias_label, alias_id)



Lists all Aliases for the User identified by (:alias_label, :alias_id).

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
alias_label = 'external_id' # String | 
alias_id = 'YOUR_USER_EXTERNAL_ID' # String | 

begin
  
  result = api_instance.get_aliases(app_id, alias_label, alias_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_aliases: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the get_aliases_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UserIdentityBody>, Integer, Hash)> get_aliases_with_http_info(app_id, alias_label, alias_id)

```ruby
begin
  
  data, status_code, headers = api_instance.get_aliases_with_http_info(app_id, alias_label, alias_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UserIdentityBody>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_aliases_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **alias_label** | **String** |  |  |
| **alias_id** | **String** |  |  |

### Return type

[**UserIdentityBody**](UserIdentityBody.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_aliases_by_subscription

> <UserIdentityBody> get_aliases_by_subscription(app_id, subscription_id)



Lists all Aliases for the User identified by :subscription_id.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
subscription_id = '7e4c5b9a-1f60-4d07-9b1a-2e8c8d2cae51' # String | 

begin
  
  result = api_instance.get_aliases_by_subscription(app_id, subscription_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_aliases_by_subscription: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the get_aliases_by_subscription_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UserIdentityBody>, Integer, Hash)> get_aliases_by_subscription_with_http_info(app_id, subscription_id)

```ruby
begin
  
  data, status_code, headers = api_instance.get_aliases_by_subscription_with_http_info(app_id, subscription_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UserIdentityBody>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_aliases_by_subscription_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **subscription_id** | **String** |  |  |

### Return type

[**UserIdentityBody**](UserIdentityBody.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_app

> <App> get_app(app_id)

View an app

View the details of a single OneSignal app

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: organization_api_key
  config.organization_api_key = 'YOUR_ORGANIZATION_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | An app id

begin
  # View an app
  result = api_instance.get_app(app_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_app: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the get_app_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<App>, Integer, Hash)> get_app_with_http_info(app_id)

```ruby
begin
  # View an app
  data, status_code, headers = api_instance.get_app_with_http_info(app_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <App>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_app_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | An app id |  |

### Return type

[**App**](App.md)

### Authorization

[organization_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_apps

> <Array<App>> get_apps

View apps

View the details of all of your current OneSignal apps

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: organization_api_key
  config.organization_api_key = 'YOUR_ORGANIZATION_API_KEY'

end

api_instance = OneSignal::DefaultApi.new

begin
  # View apps
  result = api_instance.get_apps
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_apps: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the get_apps_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Array<App>>, Integer, Hash)> get_apps_with_http_info

```ruby
begin
  # View apps
  data, status_code, headers = api_instance.get_apps_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Array<App>>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_apps_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**Array&lt;App&gt;**](App.md)

### Authorization

[organization_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_email_provider_metrics

> <EmailProviderMetricsResponse> get_email_provider_metrics(app_id, domain, start, _end)

Get email inbox provider metrics

Email delivery, opens, clicks, bounces, failures, and spam complaints broken down by inbox provider (Gmail, Outlook, Yahoo, Apple, and more) to pinpoint where deliverability problems are coming from. Metrics are reported for a single sending domain over the requested time range. `start` must be before `end` and no more than 365 days ago. `providers` is empty when the domain is not found for the app or is not currently active for sending. 

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
domain = 'mail.example.com' # String | The sending domain to report on. Must be an email domain configured for this app.
start = Time.parse('2026-08-01T00:00Z') # Time | Start of the reporting window, as an ISO 8601 timestamp (for example, `2026-08-01T00:00:00Z`).
_end = Time.parse('2026-08-08T00:00Z') # Time | End of the reporting window, as an ISO 8601 timestamp (for example, `2026-08-08T00:00:00Z`).

begin
  # Get email inbox provider metrics
  result = api_instance.get_email_provider_metrics(app_id, domain, start, _end)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_email_provider_metrics: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the get_email_provider_metrics_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EmailProviderMetricsResponse>, Integer, Hash)> get_email_provider_metrics_with_http_info(app_id, domain, start, _end)

```ruby
begin
  # Get email inbox provider metrics
  data, status_code, headers = api_instance.get_email_provider_metrics_with_http_info(app_id, domain, start, _end)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EmailProviderMetricsResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_email_provider_metrics_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **domain** | **String** | The sending domain to report on. Must be an email domain configured for this app. |  |
| **start** | **Time** | Start of the reporting window, as an ISO 8601 timestamp (for example, &#x60;2026-08-01T00:00:00Z&#x60;). |  |
| **_end** | **Time** | End of the reporting window, as an ISO 8601 timestamp (for example, &#x60;2026-08-08T00:00:00Z&#x60;). |  |

### Return type

[**EmailProviderMetricsResponse**](EmailProviderMetricsResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_email_provider_metrics_timeseries

> <EmailProviderMetricsTimeseriesResponse> get_email_provider_metrics_timeseries(app_id, domain, start, _end, granularity, opts)

Get email inbox provider metrics over time

Email delivery, opens, clicks, bounces, failures, and spam complaints for a sending domain over time, bucketed by hour, day, or month. Use `providers[]` to narrow the totals to specific inbox providers (Gmail, Outlook, Yahoo, Apple, and more) and track how deliverability to them changes. Each event's metrics are totaled across the requested providers, or across all providers when none are given. `start` must be before `end` and no more than 365 days ago, or 60 days ago for `hourly` granularity. `events` is empty when the domain is not found for the app or is not currently active for sending. 

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
domain = 'mail.example.com' # String | The sending domain to report on. Must be an email domain configured for this app.
start = Time.parse('2026-08-01T00:00Z') # Time | Start of the reporting window, as an ISO 8601 timestamp (for example, `2026-08-01T00:00:00Z`).
_end = Time.parse('2026-08-08T00:00Z') # Time | End of the reporting window, as an ISO 8601 timestamp (for example, `2026-08-08T00:00:00Z`).
granularity = 'hourly' # String | The size of each time bucket. Hourly data is only available for the last 60 days.
opts = {
  providers: ['gmail'] # Array<String> | Inbox providers to include in the totals. Omit to include all providers. Accepted values: `apple`, `att`, `canadian`, `chinese`, `comcast`, `free_fr`, `french`, `german`, `gmail`, `google_workspace`, `googlers`, `inbox_lv`, `italian`, `japanese`, `outlook_365`, `outlook_eu`, `outlook_us`, `proton`, `rackspace`, `russian`, `uk`, `united_online`, `yahoo_eu`, `yahoo_us`, `other_eu`, `other_us`, and `other`. Example: providers[]=gmail&providers[]=yahoo_us 
}

begin
  # Get email inbox provider metrics over time
  result = api_instance.get_email_provider_metrics_timeseries(app_id, domain, start, _end, granularity, opts)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_email_provider_metrics_timeseries: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the get_email_provider_metrics_timeseries_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EmailProviderMetricsTimeseriesResponse>, Integer, Hash)> get_email_provider_metrics_timeseries_with_http_info(app_id, domain, start, _end, granularity, opts)

```ruby
begin
  # Get email inbox provider metrics over time
  data, status_code, headers = api_instance.get_email_provider_metrics_timeseries_with_http_info(app_id, domain, start, _end, granularity, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EmailProviderMetricsTimeseriesResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_email_provider_metrics_timeseries_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **domain** | **String** | The sending domain to report on. Must be an email domain configured for this app. |  |
| **start** | **Time** | Start of the reporting window, as an ISO 8601 timestamp (for example, &#x60;2026-08-01T00:00:00Z&#x60;). |  |
| **_end** | **Time** | End of the reporting window, as an ISO 8601 timestamp (for example, &#x60;2026-08-08T00:00:00Z&#x60;). |  |
| **granularity** | **String** | The size of each time bucket. Hourly data is only available for the last 60 days. |  |
| **providers** | [**Array&lt;String&gt;**](String.md) | Inbox providers to include in the totals. Omit to include all providers. Accepted values: &#x60;apple&#x60;, &#x60;att&#x60;, &#x60;canadian&#x60;, &#x60;chinese&#x60;, &#x60;comcast&#x60;, &#x60;free_fr&#x60;, &#x60;french&#x60;, &#x60;german&#x60;, &#x60;gmail&#x60;, &#x60;google_workspace&#x60;, &#x60;googlers&#x60;, &#x60;inbox_lv&#x60;, &#x60;italian&#x60;, &#x60;japanese&#x60;, &#x60;outlook_365&#x60;, &#x60;outlook_eu&#x60;, &#x60;outlook_us&#x60;, &#x60;proton&#x60;, &#x60;rackspace&#x60;, &#x60;russian&#x60;, &#x60;uk&#x60;, &#x60;united_online&#x60;, &#x60;yahoo_eu&#x60;, &#x60;yahoo_us&#x60;, &#x60;other_eu&#x60;, &#x60;other_us&#x60;, and &#x60;other&#x60;. Example: providers[]&#x3D;gmail&amp;providers[]&#x3D;yahoo_us  | [optional] |

### Return type

[**EmailProviderMetricsTimeseriesResponse**](EmailProviderMetricsTimeseriesResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_email_reputation

> <EmailReputationResponse> get_email_reputation(app_id)

Get email reputation statistics

The email bounce and spam complaint rates received for the app over the last 24 hours, 7 days, and 30 days. Rates are expressed as fractions of successfully delivered emails (for example, `0.02` means 2%). A window reports `0` for both rates when the app has not successfully delivered any email in that period. 

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.

begin
  # Get email reputation statistics
  result = api_instance.get_email_reputation(app_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_email_reputation: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the get_email_reputation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EmailReputationResponse>, Integer, Hash)> get_email_reputation_with_http_info(app_id)

```ruby
begin
  # Get email reputation statistics
  data, status_code, headers = api_instance.get_email_reputation_with_http_info(app_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EmailReputationResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_email_reputation_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |

### Return type

[**EmailReputationResponse**](EmailReputationResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_journey_schema

> <JourneySchemaResponse> get_journey_schema(operation)

Get Journey schema

Retrieve the JSON Schema for a Journey authoring operation without authentication or app context. The response identifies the document to validate. Schema retrieval does not validate permissions or business rules for a later write.

### Examples

```ruby
require 'onesignal'

api_instance = OneSignal::DefaultApi.new
operation = 'create' # String | The authoring operation whose schema you need.

begin
  # Get Journey schema
  result = api_instance.get_journey_schema(operation)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_journey_schema: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the get_journey_schema_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<JourneySchemaResponse>, Integer, Hash)> get_journey_schema_with_http_info(operation)

```ruby
begin
  # Get Journey schema
  data, status_code, headers = api_instance.get_journey_schema_with_http_info(operation)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <JourneySchemaResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_journey_schema_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **operation** | **String** | The authoring operation whose schema you need. |  |

### Return type

[**JourneySchemaResponse**](JourneySchemaResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_notification

> <NotificationWithMeta> get_notification(app_id, notification_id)

View notification

View the details of a single notification and outcomes associated with it

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
notification_id = 'b3a0c8bd-3a4c-4b22-9a73-3f1a8c2d1b88' # String | 

begin
  # View notification
  result = api_instance.get_notification(app_id, notification_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_notification: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the get_notification_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<NotificationWithMeta>, Integer, Hash)> get_notification_with_http_info(app_id, notification_id)

```ruby
begin
  # View notification
  data, status_code, headers = api_instance.get_notification_with_http_info(app_id, notification_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <NotificationWithMeta>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_notification_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **notification_id** | **String** |  |  |

### Return type

[**NotificationWithMeta**](NotificationWithMeta.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_notification_history

> <NotificationHistorySuccessResponse> get_notification_history(notification_id, get_notification_history_request_body)

Notification History

-> View the devices sent a message - OneSignal Paid Plan Required This method will return all devices that were sent the given notification_id of an Email or Push Notification if used within 7 days of the date sent. After 7 days of the sending date, the message history data will be unavailable. After a successful response is received, the destination url may be polled until the file becomes available. Most exports are done in ~1-3 minutes, so setting a poll interval of 10 seconds should be adequate. For use cases that are not meant to be consumed by a script, an email will be sent to the supplied email address. &#x1F6A7; Requirements A OneSignal Paid Plan. Turn on Send History via OneSignal API in Settings -> Analytics. Cannot get data before this was turned on. Must be called within 7 days after sending the message. Messages targeting under 1000 recipients will not have \"sent\" events recorded, but will show \"clicked\" events. Requires your OneSignal App's REST API Key, available in Keys & IDs.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
notification_id = 'b3a0c8bd-3a4c-4b22-9a73-3f1a8c2d1b88' # String | The \"id\" of the message found in the Notification object
get_notification_history_request_body = OneSignal::GetNotificationHistoryRequestBody.new # GetNotificationHistoryRequestBody | 

begin
  # Notification History
  result = api_instance.get_notification_history(notification_id, get_notification_history_request_body)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_notification_history: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the get_notification_history_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<NotificationHistorySuccessResponse>, Integer, Hash)> get_notification_history_with_http_info(notification_id, get_notification_history_request_body)

```ruby
begin
  # Notification History
  data, status_code, headers = api_instance.get_notification_history_with_http_info(notification_id, get_notification_history_request_body)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <NotificationHistorySuccessResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_notification_history_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **notification_id** | **String** | The \&quot;id\&quot; of the message found in the Notification object |  |
| **get_notification_history_request_body** | [**GetNotificationHistoryRequestBody**](GetNotificationHistoryRequestBody.md) |  |  |

### Return type

[**NotificationHistorySuccessResponse**](NotificationHistorySuccessResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_notifications

> <NotificationSlice> get_notifications(app_id, opts)

View notifications

View the details of multiple notifications

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | The app ID that you want to view notifications from
opts = {
  limit: 10, # Integer | How many notifications to return.  Max is 50.  Default is 50.
  offset: 0, # Integer | Page offset.  Default is 0.  Results are sorted by queued_at in descending order.  queued_at is a representation of the time that the notification was queued at.
  kind: 0, # Integer | Kind of notifications returned:   * unset - All notification types (default)   * `0` - Dashboard only   * `1` - API only   * `3` - Automated only 
  time_offset: '2025-01-01T00:00:00.000Z' # String | Time-offset pagination cursor for sequential pulls of all messages.  Accepts either an ISO 8601 formatted timestamp (e.g. `2025-01-01T00:00:00.000Z`) or the opaque Base64 cursor token returned as `next_time_offset` in a prior response.  When set, results are sorted ascending by send_after and the standard `offset` parameter cannot be used.  Repeat the request with each `next_time_offset` until an empty notifications array is returned.
}

begin
  # View notifications
  result = api_instance.get_notifications(app_id, opts)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_notifications: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the get_notifications_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<NotificationSlice>, Integer, Hash)> get_notifications_with_http_info(app_id, opts)

```ruby
begin
  # View notifications
  data, status_code, headers = api_instance.get_notifications_with_http_info(app_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <NotificationSlice>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_notifications_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | The app ID that you want to view notifications from |  |
| **limit** | **Integer** | How many notifications to return.  Max is 50.  Default is 50. | [optional] |
| **offset** | **Integer** | Page offset.  Default is 0.  Results are sorted by queued_at in descending order.  queued_at is a representation of the time that the notification was queued at. | [optional] |
| **kind** | **Integer** | Kind of notifications returned:   * unset - All notification types (default)   * &#x60;0&#x60; - Dashboard only   * &#x60;1&#x60; - API only   * &#x60;3&#x60; - Automated only  | [optional] |
| **time_offset** | **String** | Time-offset pagination cursor for sequential pulls of all messages.  Accepts either an ISO 8601 formatted timestamp (e.g. &#x60;2025-01-01T00:00:00.000Z&#x60;) or the opaque Base64 cursor token returned as &#x60;next_time_offset&#x60; in a prior response.  When set, results are sorted ascending by send_after and the standard &#x60;offset&#x60; parameter cannot be used.  Repeat the request with each &#x60;next_time_offset&#x60; until an empty notifications array is returned. | [optional] |

### Return type

[**NotificationSlice**](NotificationSlice.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_outcomes

> <OutcomesData> get_outcomes(app_id, outcome_names, opts)

View Outcomes

View the details of all the outcomes associated with your app  &#x1F6A7; Requires Authentication Key Requires your OneSignal App's REST API Key, available in Keys & IDs.  &#x1F6A7; Outcome Data Limitations Outcomes are only accessible for around 30 days before deleted from our servers. You will need to export this data every month if you want to keep it. 

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | The OneSignal App ID for your app.  Available in Keys & IDs.
outcome_names = 'os__session_duration.count,os__click.count' # String | Required Comma-separated list of names and the value (sum/count) for the returned outcome data. Note: Clicks only support count aggregation. For out-of-the-box OneSignal outcomes such as click and session duration, please use the \"os\" prefix with two underscores. For other outcomes, please use the name specified by the user. Example:os__session_duration.count,os__click.count,CustomOutcomeName.sum 
opts = {
  outcome_names2: 'os__session_duration.count', # String | Optional If outcome names contain any commas, then please specify only one value at a time. Example: outcome_names[]=os__click.count&outcome_names[]=Sales, Purchase.count where \"Sales, Purchase\" is the custom outcomes with a comma in the name. 
  outcome_time_range: '1d', # String | Optional Time range for the returned data. The values can be 1h (for the last 1 hour data), 1d (for the last 1 day data), or 1mo (for the last 1 month data). Default is 1h if the parameter is omitted. 
  outcome_platforms: '0,1', # String | Optional Platform id. Refer device's platform ids for values. Example: outcome_platform=0 for iOS outcome_platform=7,8 for Safari and Firefox Default is data from all platforms if the parameter is omitted. 
  outcome_attribution: 'direct' # String | Optional Attribution type for the outcomes. The values can be direct or influenced or unattributed. Example: outcome_attribution=direct Default is total (returns direct+influenced+unattributed) if the parameter is omitted. 
}

begin
  # View Outcomes
  result = api_instance.get_outcomes(app_id, outcome_names, opts)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_outcomes: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the get_outcomes_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OutcomesData>, Integer, Hash)> get_outcomes_with_http_info(app_id, outcome_names, opts)

```ruby
begin
  # View Outcomes
  data, status_code, headers = api_instance.get_outcomes_with_http_info(app_id, outcome_names, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OutcomesData>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_outcomes_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | The OneSignal App ID for your app.  Available in Keys &amp; IDs. |  |
| **outcome_names** | **String** | Required Comma-separated list of names and the value (sum/count) for the returned outcome data. Note: Clicks only support count aggregation. For out-of-the-box OneSignal outcomes such as click and session duration, please use the \&quot;os\&quot; prefix with two underscores. For other outcomes, please use the name specified by the user. Example:os__session_duration.count,os__click.count,CustomOutcomeName.sum  |  |
| **outcome_names2** | **String** | Optional If outcome names contain any commas, then please specify only one value at a time. Example: outcome_names[]&#x3D;os__click.count&amp;outcome_names[]&#x3D;Sales, Purchase.count where \&quot;Sales, Purchase\&quot; is the custom outcomes with a comma in the name.  | [optional] |
| **outcome_time_range** | **String** | Optional Time range for the returned data. The values can be 1h (for the last 1 hour data), 1d (for the last 1 day data), or 1mo (for the last 1 month data). Default is 1h if the parameter is omitted.  | [optional] |
| **outcome_platforms** | **String** | Optional Platform id. Refer device&#39;s platform ids for values. Example: outcome_platform&#x3D;0 for iOS outcome_platform&#x3D;7,8 for Safari and Firefox Default is data from all platforms if the parameter is omitted.  | [optional] |
| **outcome_attribution** | **String** | Optional Attribution type for the outcomes. The values can be direct or influenced or unattributed. Example: outcome_attribution&#x3D;direct Default is total (returns direct+influenced+unattributed) if the parameter is omitted.  | [optional] |

### Return type

[**OutcomesData**](OutcomesData.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_segment

> <GetSegmentSuccessResponse> get_segment(app_id, segment_id, opts)

View Segment

Retrieve details for a single segment by its ID, including subscriber count and optionally segment metadata and filters.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | The OneSignal App ID for your app.  Available in Keys & IDs.
segment_id = 'd6c5a3e1-9f17-44a1-9d10-7c0e4a2b1c8e' # String | The segment's unique identifier. In the dashboard, go to Audience > Segments, open the segment's options menu, and select Copy segment ID. You can also get it from the View Segments API or the segment's URL in the dashboard.
opts = {
  include_segment_detail: true # Boolean | Set to true to include segment metadata and filters in the response.
}

begin
  # View Segment
  result = api_instance.get_segment(app_id, segment_id, opts)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_segment: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the get_segment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSegmentSuccessResponse>, Integer, Hash)> get_segment_with_http_info(app_id, segment_id, opts)

```ruby
begin
  # View Segment
  data, status_code, headers = api_instance.get_segment_with_http_info(app_id, segment_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSegmentSuccessResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_segment_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | The OneSignal App ID for your app.  Available in Keys &amp; IDs. |  |
| **segment_id** | **String** | The segment&#39;s unique identifier. In the dashboard, go to Audience &gt; Segments, open the segment&#39;s options menu, and select Copy segment ID. You can also get it from the View Segments API or the segment&#39;s URL in the dashboard. |  |
| **include_segment_detail** | **Boolean** | Set to true to include segment metadata and filters in the response. | [optional] |

### Return type

[**GetSegmentSuccessResponse**](GetSegmentSuccessResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_segments

> <GetSegmentsSuccessResponse> get_segments(app_id, opts)

Get Segments

Returns an array of segments from an app.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | The OneSignal App ID for your app.  Available in Keys & IDs.
opts = {
  offset: 0, # Integer | Segments are listed in ascending order of created_at date. offset will omit that number of segments from the beginning of the list. Eg offset 5, will remove the 5 earliest created Segments.
  limit: 10 # Integer | The amount of Segments in the response. Maximum 300.
}

begin
  # Get Segments
  result = api_instance.get_segments(app_id, opts)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_segments: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the get_segments_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetSegmentsSuccessResponse>, Integer, Hash)> get_segments_with_http_info(app_id, opts)

```ruby
begin
  # Get Segments
  data, status_code, headers = api_instance.get_segments_with_http_info(app_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetSegmentsSuccessResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_segments_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | The OneSignal App ID for your app.  Available in Keys &amp; IDs. |  |
| **offset** | **Integer** | Segments are listed in ascending order of created_at date. offset will omit that number of segments from the beginning of the list. Eg offset 5, will remove the 5 earliest created Segments. | [optional] |
| **limit** | **Integer** | The amount of Segments in the response. Maximum 300. | [optional] |

### Return type

[**GetSegmentsSuccessResponse**](GetSegmentsSuccessResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_user

> <User> get_user(app_id, alias_label, alias_id)



Returns the User’s properties, Aliases, and Subscriptions.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
alias_label = 'external_id' # String | 
alias_id = 'YOUR_USER_EXTERNAL_ID' # String | 

begin
  
  result = api_instance.get_user(app_id, alias_label, alias_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_user: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the get_user_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<User>, Integer, Hash)> get_user_with_http_info(app_id, alias_label, alias_id)

```ruby
begin
  
  data, status_code, headers = api_instance.get_user_with_http_info(app_id, alias_label, alias_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <User>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->get_user_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **alias_label** | **String** |  |  |
| **alias_id** | **String** |  |  |

### Return type

[**User**](User.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_audit_logs

> <ListAuditLogsSuccessResponse> list_audit_logs(organization_id, opts)

List audit logs

Retrieve a paginated, time-scoped list of audit log events for an organization. Requires an Enterprise plan with the audit logs entitlement enabled.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: organization_api_key
  config.organization_api_key = 'YOUR_ORGANIZATION_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
organization_id = 'YOUR_ORG_ID' # String | The UUID of the organization to retrieve audit logs for. Must match the authenticated Organization API Key.
opts = {
  start_time: '2026-02-01T00:00:00Z', # String | Start of the time range in ISO 8601 format (e.g. 2026-02-01T00:00:00Z). Required unless cursor is provided. Must be within the last 90 days.
  end_time: '2026-02-02T00:00:00Z', # String | End of the time range in ISO 8601 format. Defaults to the current time. Must be after start_time.
  cursor: 'YOUR_NEXT_CURSOR', # String | Pagination cursor returned in a previous response as next_cursor. When provided, start_time and end_time are ignored.
  limit: 50, # Integer | Maximum number of events to return per page. Minimum 1, maximum 100. Values outside this range are clamped automatically by the server.
  app_ids: ['YOUR_APP_ID'], # Array<String> | Filter events by app UUID. Accepts up to 10 values. Org-level events are always included.
  actions: ['notification.sent'], # Array<String> | Filter by action type (e.g. notification.sent, segment.created). Accepts up to 20 values.
  actor_ids: ['YOUR_ACTOR_ID'], # Array<String> | Filter by actor UUID (the user or service that performed the action). Accepts up to 10 values.
  actor_emails: ['admin@example.com'], # Array<String> | Filter by actor email address. Accepts up to 10 values.
  target_types: ['notification'], # Array<String> | Filter by the type of resource the action was performed on (e.g. notification, segment, journey). Accepts up to 10 values.
  target_ids: ['YOUR_TARGET_ID'], # Array<String> | Filter by the UUID of the resource the action was performed on. Accepts up to 10 values.
  ip_addresses: ['203.0.113.42'] # Array<String> | Filter by the IP address the action originated from. Accepts up to 10 values.
}

begin
  # List audit logs
  result = api_instance.list_audit_logs(organization_id, opts)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->list_audit_logs: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the list_audit_logs_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListAuditLogsSuccessResponse>, Integer, Hash)> list_audit_logs_with_http_info(organization_id, opts)

```ruby
begin
  # List audit logs
  data, status_code, headers = api_instance.list_audit_logs_with_http_info(organization_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListAuditLogsSuccessResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->list_audit_logs_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **organization_id** | **String** | The UUID of the organization to retrieve audit logs for. Must match the authenticated Organization API Key. |  |
| **start_time** | **String** | Start of the time range in ISO 8601 format (e.g. 2026-02-01T00:00:00Z). Required unless cursor is provided. Must be within the last 90 days. | [optional] |
| **end_time** | **String** | End of the time range in ISO 8601 format. Defaults to the current time. Must be after start_time. | [optional] |
| **cursor** | **String** | Pagination cursor returned in a previous response as next_cursor. When provided, start_time and end_time are ignored. | [optional] |
| **limit** | **Integer** | Maximum number of events to return per page. Minimum 1, maximum 100. Values outside this range are clamped automatically by the server. | [optional] |
| **app_ids** | [**Array&lt;String&gt;**](String.md) | Filter events by app UUID. Accepts up to 10 values. Org-level events are always included. | [optional] |
| **actions** | [**Array&lt;String&gt;**](String.md) | Filter by action type (e.g. notification.sent, segment.created). Accepts up to 20 values. | [optional] |
| **actor_ids** | [**Array&lt;String&gt;**](String.md) | Filter by actor UUID (the user or service that performed the action). Accepts up to 10 values. | [optional] |
| **actor_emails** | [**Array&lt;String&gt;**](String.md) | Filter by actor email address. Accepts up to 10 values. | [optional] |
| **target_types** | [**Array&lt;String&gt;**](String.md) | Filter by the type of resource the action was performed on (e.g. notification, segment, journey). Accepts up to 10 values. | [optional] |
| **target_ids** | [**Array&lt;String&gt;**](String.md) | Filter by the UUID of the resource the action was performed on. Accepts up to 10 values. | [optional] |
| **ip_addresses** | [**Array&lt;String&gt;**](String.md) | Filter by the IP address the action originated from. Accepts up to 10 values. | [optional] |

### Return type

[**ListAuditLogsSuccessResponse**](ListAuditLogsSuccessResponse.md)

### Authorization

[organization_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## pause_or_resume_in_app_message

> <InAppMessageStatusResponse> pause_or_resume_in_app_message(app_id, in_app_message_id, set_in_app_message_enabled_request)

Pause or resume in-app message

Pause or resume delivery of an in-app message without changing its content. A paused in-app message is not shown to anyone.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
in_app_message_id = 'YOUR_IN_APP_MESSAGE_ID' # String | UUID of the in-app message to pause or resume.
set_in_app_message_enabled_request = OneSignal::SetInAppMessageEnabledRequest.new({enabled: false}) # SetInAppMessageEnabledRequest | 

begin
  # Pause or resume in-app message
  result = api_instance.pause_or_resume_in_app_message(app_id, in_app_message_id, set_in_app_message_enabled_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->pause_or_resume_in_app_message: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the pause_or_resume_in_app_message_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InAppMessageStatusResponse>, Integer, Hash)> pause_or_resume_in_app_message_with_http_info(app_id, in_app_message_id, set_in_app_message_enabled_request)

```ruby
begin
  # Pause or resume in-app message
  data, status_code, headers = api_instance.pause_or_resume_in_app_message_with_http_info(app_id, in_app_message_id, set_in_app_message_enabled_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InAppMessageStatusResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->pause_or_resume_in_app_message_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **in_app_message_id** | **String** | UUID of the in-app message to pause or resume. |  |
| **set_in_app_message_enabled_request** | [**SetInAppMessageEnabledRequest**](SetInAppMessageEnabledRequest.md) |  |  |

### Return type

[**InAppMessageStatusResponse**](InAppMessageStatusResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## rotate_api_key

> <CreateApiKeyResponse> rotate_api_key(app_id, token_id)

Rotate API key

Rotate a Rich Authentication Token (App API Key) for a OneSignal app. Rotating a key revokes the current token and generates a new one under the same configuration—ideal when a token is lost or compromised but you don’t want to recreate and reconfigure it from scratch.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: organization_api_key
  config.organization_api_key = 'YOUR_ORGANIZATION_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
token_id = '0aa1b2c3-d4e5-46f7-8899-aabbccddeeff' # String | 

begin
  # Rotate API key
  result = api_instance.rotate_api_key(app_id, token_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->rotate_api_key: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the rotate_api_key_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateApiKeyResponse>, Integer, Hash)> rotate_api_key_with_http_info(app_id, token_id)

```ruby
begin
  # Rotate API key
  data, status_code, headers = api_instance.rotate_api_key_with_http_info(app_id, token_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateApiKeyResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->rotate_api_key_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **token_id** | **String** |  |  |

### Return type

[**CreateApiKeyResponse**](CreateApiKeyResponse.md)

### Authorization

[organization_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## start_live_activity

> <StartLiveActivitySuccessResponse> start_live_activity(app_id, activity_type, start_live_activity_request)

Start Live Activity

Remotely start a Live Activity on iOS devices via OneSignal’s REST API.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
activity_type = 'order_status' # String | The name of the Live Activity defined in your app. This should match the attributes struct used in your app's Live Activity implementation.
start_live_activity_request = OneSignal::StartLiveActivityRequest.new({name: 'YOUR_NAME', event: 'start', activity_id: 'YOUR_ACTIVITY_ID', event_attributes: {}, event_updates: {}, contents: OneSignal::LanguageStringMap.new, headings: OneSignal::LanguageStringMap.new}) # StartLiveActivityRequest | 

begin
  # Start Live Activity
  result = api_instance.start_live_activity(app_id, activity_type, start_live_activity_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->start_live_activity: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the start_live_activity_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StartLiveActivitySuccessResponse>, Integer, Hash)> start_live_activity_with_http_info(app_id, activity_type, start_live_activity_request)

```ruby
begin
  # Start Live Activity
  data, status_code, headers = api_instance.start_live_activity_with_http_info(app_id, activity_type, start_live_activity_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StartLiveActivitySuccessResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->start_live_activity_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **activity_type** | **String** | The name of the Live Activity defined in your app. This should match the attributes struct used in your app&#39;s Live Activity implementation. |  |
| **start_live_activity_request** | [**StartLiveActivityRequest**](StartLiveActivityRequest.md) |  |  |

### Return type

[**StartLiveActivitySuccessResponse**](StartLiveActivitySuccessResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## transfer_subscription

> <UserIdentityBody> transfer_subscription(app_id, subscription_id, transfer_subscription_request_body)



Transfers this Subscription to the User identified by the identity in the payload.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
subscription_id = '7e4c5b9a-1f60-4d07-9b1a-2e8c8d2cae51' # String | 
transfer_subscription_request_body = OneSignal::TransferSubscriptionRequestBody.new # TransferSubscriptionRequestBody | 

begin
  
  result = api_instance.transfer_subscription(app_id, subscription_id, transfer_subscription_request_body)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->transfer_subscription: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the transfer_subscription_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UserIdentityBody>, Integer, Hash)> transfer_subscription_with_http_info(app_id, subscription_id, transfer_subscription_request_body)

```ruby
begin
  
  data, status_code, headers = api_instance.transfer_subscription_with_http_info(app_id, subscription_id, transfer_subscription_request_body)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UserIdentityBody>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->transfer_subscription_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **subscription_id** | **String** |  |  |
| **transfer_subscription_request_body** | [**TransferSubscriptionRequestBody**](TransferSubscriptionRequestBody.md) |  |  |

### Return type

[**UserIdentityBody**](UserIdentityBody.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## unsubscribe_email_with_token

> <GenericSuccessBoolResponse> unsubscribe_email_with_token(app_id, notification_id, token)

Unsubscribe with token

Unsubscribe an email with a token when using your own custom email unsubscribe landing page

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | The OneSignal App ID for your app.  Available in Keys & IDs.
notification_id = 'b3a0c8bd-3a4c-4b22-9a73-3f1a8c2d1b88' # String | The id of the message found in the creation notification POST response, View Notifications GET response, or URL within the Message Report.
token = 'YOUR_TOKEN_ID' # String | The unsubscribe token that is generated via liquid syntax in {{subscription.unsubscribe_token}} when personalizing an email.

begin
  # Unsubscribe with token
  result = api_instance.unsubscribe_email_with_token(app_id, notification_id, token)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->unsubscribe_email_with_token: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the unsubscribe_email_with_token_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GenericSuccessBoolResponse>, Integer, Hash)> unsubscribe_email_with_token_with_http_info(app_id, notification_id, token)

```ruby
begin
  # Unsubscribe with token
  data, status_code, headers = api_instance.unsubscribe_email_with_token_with_http_info(app_id, notification_id, token)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GenericSuccessBoolResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->unsubscribe_email_with_token_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | The OneSignal App ID for your app.  Available in Keys &amp; IDs. |  |
| **notification_id** | **String** | The id of the message found in the creation notification POST response, View Notifications GET response, or URL within the Message Report. |  |
| **token** | **String** | The unsubscribe token that is generated via liquid syntax in {{subscription.unsubscribe_token}} when personalizing an email. |  |

### Return type

[**GenericSuccessBoolResponse**](GenericSuccessBoolResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_api_key

> Object update_api_key(app_id, token_id, update_api_key_request)

Update API key

Update a Rich Authentication Token (App API Key) for a OneSignal app.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: organization_api_key
  config.organization_api_key = 'YOUR_ORGANIZATION_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
token_id = '0aa1b2c3-d4e5-46f7-8899-aabbccddeeff' # String | 
update_api_key_request = OneSignal::UpdateApiKeyRequest.new # UpdateApiKeyRequest | 

begin
  # Update API key
  result = api_instance.update_api_key(app_id, token_id, update_api_key_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_api_key: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the update_api_key_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Object, Integer, Hash)> update_api_key_with_http_info(app_id, token_id, update_api_key_request)

```ruby
begin
  # Update API key
  data, status_code, headers = api_instance.update_api_key_with_http_info(app_id, token_id, update_api_key_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Object
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_api_key_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **token_id** | **String** |  |  |
| **update_api_key_request** | [**UpdateApiKeyRequest**](UpdateApiKeyRequest.md) |  |  |

### Return type

**Object**

### Authorization

[organization_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_app

> <App> update_app(app_id, app)

Update an app

Updates the name or configuration settings of an existing OneSignal app

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: organization_api_key
  config.organization_api_key = 'YOUR_ORGANIZATION_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | An app id
app = OneSignal::App.new # App | 

begin
  # Update an app
  result = api_instance.update_app(app_id, app)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_app: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the update_app_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<App>, Integer, Hash)> update_app_with_http_info(app_id, app)

```ruby
begin
  # Update an app
  data, status_code, headers = api_instance.update_app_with_http_info(app_id, app)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <App>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_app_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | An app id |  |
| **app** | [**App**](App.md) |  |  |

### Return type

[**App**](App.md)

### Authorization

[organization_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_in_app_message

> <InAppMessageIdResponse> update_in_app_message(app_id, in_app_message_id, update_in_app_message_request)

Update in-app message

Replace a custom HTML in-app message's definition. An update replaces the whole in-app message and is not a patch: `html`, `start_time`, `end_time`, and `triggers` are required on every request. Read the in-app message with View in-app message first and send the stored values back for anything you are not changing.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
in_app_message_id = 'YOUR_IN_APP_MESSAGE_ID' # String | UUID of the in-app message to update.
update_in_app_message_request = OneSignal::UpdateInAppMessageRequest.new({is_draft: false, in_app_message: OneSignal::UpdateInAppMessageInput.new({name: 'YOUR_IN_APP_MESSAGE_NAME', display_duration: 37, html: 'YOUR_HTML', start_time: 'YOUR_START_TIME', end_time: 'YOUR_END_TIME', triggers: [OneSignal::InAppMessageTriggerSet.new({conditions: [OneSignal::InAppMessageTriggerCondition.new({kind: 'custom', operator: 'greater'})]})]})}) # UpdateInAppMessageRequest | 

begin
  # Update in-app message
  result = api_instance.update_in_app_message(app_id, in_app_message_id, update_in_app_message_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_in_app_message: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the update_in_app_message_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InAppMessageIdResponse>, Integer, Hash)> update_in_app_message_with_http_info(app_id, in_app_message_id, update_in_app_message_request)

```ruby
begin
  # Update in-app message
  data, status_code, headers = api_instance.update_in_app_message_with_http_info(app_id, in_app_message_id, update_in_app_message_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InAppMessageIdResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_in_app_message_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **in_app_message_id** | **String** | UUID of the in-app message to update. |  |
| **update_in_app_message_request** | [**UpdateInAppMessageRequest**](UpdateInAppMessageRequest.md) |  |  |

### Return type

[**InAppMessageIdResponse**](InAppMessageIdResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_journey

> <Journey> update_journey(app_id, journey_id, update_journey_request)

Update journey

The Journeys API is in beta. Endpoints and response fields can still change. Apply a partial update to a journey using JSON Merge Patch (RFC 7396). Send only the fields you want to change; omitted fields are left unchanged. A null value clears a nullable field, and arrays such as nodes are replaced wholesale. Set state to active to activate a draft journey.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
journey_id = 'YOUR_JOURNEY_ID' # String | UUID of the journey to update.
update_journey_request = OneSignal::UpdateJourneyRequest.new # UpdateJourneyRequest | 

begin
  # Update journey
  result = api_instance.update_journey(app_id, journey_id, update_journey_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_journey: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the update_journey_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Journey>, Integer, Hash)> update_journey_with_http_info(app_id, journey_id, update_journey_request)

```ruby
begin
  # Update journey
  data, status_code, headers = api_instance.update_journey_with_http_info(app_id, journey_id, update_journey_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Journey>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_journey_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **journey_id** | **String** | UUID of the journey to update. |  |
| **update_journey_request** | [**UpdateJourneyRequest**](UpdateJourneyRequest.md) |  |  |

### Return type

[**Journey**](Journey.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_journey_node

> <Journey> update_journey_node(app_id, journey_id, node_id, update_journey_node_request)

Update journey node

The Journeys API is in beta. Endpoints and response fields can still change. Apply a partial update to a single node, located by its server-assigned id, using JSON Merge Patch (RFC 7396). Send only the node fields you want to change; the rest of the node and the rest of the journey graph are left untouched. Returns the full updated journey.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
journey_id = 'YOUR_JOURNEY_ID' # String | UUID of the journey that owns the node.
node_id = 'YOUR_NODE_ID' # String | Server-assigned UUID of the node to update, from a prior View journey fetch.
update_journey_node_request = OneSignal::UpdateJourneyNodeRequest.new # UpdateJourneyNodeRequest | 

begin
  # Update journey node
  result = api_instance.update_journey_node(app_id, journey_id, node_id, update_journey_node_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_journey_node: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the update_journey_node_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Journey>, Integer, Hash)> update_journey_node_with_http_info(app_id, journey_id, node_id, update_journey_node_request)

```ruby
begin
  # Update journey node
  data, status_code, headers = api_instance.update_journey_node_with_http_info(app_id, journey_id, node_id, update_journey_node_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Journey>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_journey_node_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **journey_id** | **String** | UUID of the journey that owns the node. |  |
| **node_id** | **String** | Server-assigned UUID of the node to update, from a prior View journey fetch. |  |
| **update_journey_node_request** | [**UpdateJourneyNodeRequest**](UpdateJourneyNodeRequest.md) |  |  |

### Return type

[**Journey**](Journey.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_live_activity

> <UpdateLiveActivitySuccessResponse> update_live_activity(app_id, activity_id, update_live_activity_request)

Update a Live Activity via Push

Updates a specified live activity.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | The OneSignal App ID for your app.  Available in Keys & IDs.
activity_id = '12345' # String | Live Activity record ID
update_live_activity_request = OneSignal::UpdateLiveActivityRequest.new({name: 'YOUR_NAME', event: 'update', event_updates: {}}) # UpdateLiveActivityRequest | 

begin
  # Update a Live Activity via Push
  result = api_instance.update_live_activity(app_id, activity_id, update_live_activity_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_live_activity: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the update_live_activity_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateLiveActivitySuccessResponse>, Integer, Hash)> update_live_activity_with_http_info(app_id, activity_id, update_live_activity_request)

```ruby
begin
  # Update a Live Activity via Push
  data, status_code, headers = api_instance.update_live_activity_with_http_info(app_id, activity_id, update_live_activity_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateLiveActivitySuccessResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_live_activity_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | The OneSignal App ID for your app.  Available in Keys &amp; IDs. |  |
| **activity_id** | **String** | Live Activity record ID |  |
| **update_live_activity_request** | [**UpdateLiveActivityRequest**](UpdateLiveActivityRequest.md) |  |  |

### Return type

[**UpdateLiveActivitySuccessResponse**](UpdateLiveActivitySuccessResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_segment

> <UpdateSegmentSuccessResponse> update_segment(app_id, segment_id, opts)

Update Segment

Update an existing segment's name and/or filters. The name parameter is always required. When filters are provided, all existing filters are replaced with the new ones.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | The OneSignal App ID for your app.  Available in Keys & IDs.
segment_id = 'd6c5a3e1-9f17-44a1-9d10-7c0e4a2b1c8e' # String | The segment's unique identifier. In the dashboard, go to Audience > Segments, open the segment's options menu, and select Copy segment ID. You can also get it from the View Segments API or the segment's URL in the dashboard.
opts = {
  update_segment_request: OneSignal::UpdateSegmentRequest.new({name: 'YOUR_NAME'}) # UpdateSegmentRequest | 
}

begin
  # Update Segment
  result = api_instance.update_segment(app_id, segment_id, opts)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_segment: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the update_segment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<UpdateSegmentSuccessResponse>, Integer, Hash)> update_segment_with_http_info(app_id, segment_id, opts)

```ruby
begin
  # Update Segment
  data, status_code, headers = api_instance.update_segment_with_http_info(app_id, segment_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <UpdateSegmentSuccessResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_segment_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | The OneSignal App ID for your app.  Available in Keys &amp; IDs. |  |
| **segment_id** | **String** | The segment&#39;s unique identifier. In the dashboard, go to Audience &gt; Segments, open the segment&#39;s options menu, and select Copy segment ID. You can also get it from the View Segments API or the segment&#39;s URL in the dashboard. |  |
| **update_segment_request** | [**UpdateSegmentRequest**](UpdateSegmentRequest.md) |  | [optional] |

### Return type

[**UpdateSegmentSuccessResponse**](UpdateSegmentSuccessResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_subscription

> update_subscription(app_id, subscription_id, subscription_body)



Updates an existing Subscription’s properties.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
subscription_id = '7e4c5b9a-1f60-4d07-9b1a-2e8c8d2cae51' # String | 
subscription_body = OneSignal::SubscriptionBody.new # SubscriptionBody | 

begin
  
  api_instance.update_subscription(app_id, subscription_id, subscription_body)
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_subscription: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the update_subscription_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> update_subscription_with_http_info(app_id, subscription_id, subscription_body)

```ruby
begin
  
  data, status_code, headers = api_instance.update_subscription_with_http_info(app_id, subscription_id, subscription_body)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_subscription_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **subscription_id** | **String** |  |  |
| **subscription_body** | [**SubscriptionBody**](SubscriptionBody.md) |  |  |

### Return type

nil (empty response body)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_subscription_by_token

> Object update_subscription_by_token(app_id, token_type, token, subscription_body)

Update subscription by token

Update properties on an existing OneSignal subscription using its token.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
token_type = 'Email' # String | The type of token to use when looking up the subscription. See Subscription Types.
token = 'user@example.com' # String | The value of the token to lookup by (e.g., email address, phone number).
subscription_body = OneSignal::SubscriptionBody.new # SubscriptionBody | 

begin
  # Update subscription by token
  result = api_instance.update_subscription_by_token(app_id, token_type, token, subscription_body)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_subscription_by_token: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the update_subscription_by_token_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Object, Integer, Hash)> update_subscription_by_token_with_http_info(app_id, token_type, token, subscription_body)

```ruby
begin
  # Update subscription by token
  data, status_code, headers = api_instance.update_subscription_by_token_with_http_info(app_id, token_type, token, subscription_body)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Object
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_subscription_by_token_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **token_type** | **String** | The type of token to use when looking up the subscription. See Subscription Types. |  |
| **token** | **String** | The value of the token to lookup by (e.g., email address, phone number). |  |
| **subscription_body** | [**SubscriptionBody**](SubscriptionBody.md) |  |  |

### Return type

**Object**

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_template

> <TemplateResource> update_template(template_id, app_id, update_template_request)

Update template

Update an existing template.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
template_id = 'e4d3c2b1-a09f-4f1e-8d7c-6b5a4f3e2d1c' # String | 
app_id = 'YOUR_APP_ID' # String | 
update_template_request = OneSignal::UpdateTemplateRequest.new # UpdateTemplateRequest | 

begin
  # Update template
  result = api_instance.update_template(template_id, app_id, update_template_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_template: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the update_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TemplateResource>, Integer, Hash)> update_template_with_http_info(template_id, app_id, update_template_request)

```ruby
begin
  # Update template
  data, status_code, headers = api_instance.update_template_with_http_info(template_id, app_id, update_template_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TemplateResource>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_template_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** |  |  |
| **app_id** | **String** |  |  |
| **update_template_request** | [**UpdateTemplateRequest**](UpdateTemplateRequest.md) |  |  |

### Return type

[**TemplateResource**](TemplateResource.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_user

> <PropertiesBody> update_user(app_id, alias_label, alias_id, update_user_request)



Updates an existing User’s properties.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 
alias_label = 'external_id' # String | 
alias_id = 'YOUR_USER_EXTERNAL_ID' # String | 
update_user_request = OneSignal::UpdateUserRequest.new # UpdateUserRequest | 

begin
  
  result = api_instance.update_user(app_id, alias_label, alias_id, update_user_request)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_user: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the update_user_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PropertiesBody>, Integer, Hash)> update_user_with_http_info(app_id, alias_label, alias_id, update_user_request)

```ruby
begin
  
  data, status_code, headers = api_instance.update_user_with_http_info(app_id, alias_label, alias_id, update_user_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PropertiesBody>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->update_user_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |
| **alias_label** | **String** |  |  |
| **alias_id** | **String** |  |  |
| **update_user_request** | [**UpdateUserRequest**](UpdateUserRequest.md) |  |  |

### Return type

[**PropertiesBody**](PropertiesBody.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## view_api_keys

> <ApiKeyTokensListResponse> view_api_keys(app_id)

View API keys

View the details of all of your current app API keys (Rich Authentication Token) for a single OneSignal app.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: organization_api_key
  config.organization_api_key = 'YOUR_ORGANIZATION_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | 

begin
  # View API keys
  result = api_instance.view_api_keys(app_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_api_keys: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the view_api_keys_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ApiKeyTokensListResponse>, Integer, Hash)> view_api_keys_with_http_info(app_id)

```ruby
begin
  # View API keys
  data, status_code, headers = api_instance.view_api_keys_with_http_info(app_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ApiKeyTokensListResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_api_keys_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** |  |  |

### Return type

[**ApiKeyTokensListResponse**](ApiKeyTokensListResponse.md)

### Authorization

[organization_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## view_in_app_message

> <InAppMessageDetailResponse> view_in_app_message(app_id, in_app_message_id)

View in-app message

Retrieve a single in-app message by its UUID, including its HTML, schedule, audience, triggers, and redisplay settings.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
in_app_message_id = 'YOUR_IN_APP_MESSAGE_ID' # String | UUID of the in-app message to retrieve.

begin
  # View in-app message
  result = api_instance.view_in_app_message(app_id, in_app_message_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_in_app_message: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the view_in_app_message_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InAppMessageDetailResponse>, Integer, Hash)> view_in_app_message_with_http_info(app_id, in_app_message_id)

```ruby
begin
  # View in-app message
  data, status_code, headers = api_instance.view_in_app_message_with_http_info(app_id, in_app_message_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InAppMessageDetailResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_in_app_message_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **in_app_message_id** | **String** | UUID of the in-app message to retrieve. |  |

### Return type

[**InAppMessageDetailResponse**](InAppMessageDetailResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## view_in_app_message_stats

> <InAppMessageStatsResponse> view_in_app_message_stats(app_id, in_app_message_id, opts)

View in-app message stats

Retrieve all-time impression and click totals for an in-app message. Without `group_by` the response is one row for the whole in-app message. With `group_by` it is one row per page, per clickable element, or per combination of the two.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
in_app_message_id = 'YOUR_IN_APP_MESSAGE_ID' # String | UUID of the in-app message to retrieve stats for.
opts = {
  group_by: ['page_name'], # Array<String> | Dimensions each row is grouped by: `page_name`, `element_name`, or both, comma-separated. Omit for a single row of totals for the whole in-app message.
  click_type: 'all', # String | Which clicks the `clicks` field counts. `all` counts every click. `first` counts only the first click a user makes on the in-app message. Later clicks on any element are not counted.
  page_names: ['YOUR_INNER'], # Array<String> | Only include these pages, comma-separated. Requires `page_name` in `group_by`.
  element_names: ['YOUR_INNER'], # Array<String> | Only include these clickable elements, comma-separated. For custom HTML in-app messages, element names are the `data-onesignal-unique-label` values. Requires `element_name` in `group_by`.
  show_deleted_pages: true, # Boolean | Include pages that have been removed from the in-app message. No effect without `group_by`.
  show_deleted_elements: true # Boolean | Include clickable elements that have been removed from the in-app message. No effect without `group_by`.
}

begin
  # View in-app message stats
  result = api_instance.view_in_app_message_stats(app_id, in_app_message_id, opts)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_in_app_message_stats: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the view_in_app_message_stats_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InAppMessageStatsResponse>, Integer, Hash)> view_in_app_message_stats_with_http_info(app_id, in_app_message_id, opts)

```ruby
begin
  # View in-app message stats
  data, status_code, headers = api_instance.view_in_app_message_stats_with_http_info(app_id, in_app_message_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InAppMessageStatsResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_in_app_message_stats_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **in_app_message_id** | **String** | UUID of the in-app message to retrieve stats for. |  |
| **group_by** | [**Array&lt;String&gt;**](String.md) | Dimensions each row is grouped by: &#x60;page_name&#x60;, &#x60;element_name&#x60;, or both, comma-separated. Omit for a single row of totals for the whole in-app message. | [optional] |
| **click_type** | **String** | Which clicks the &#x60;clicks&#x60; field counts. &#x60;all&#x60; counts every click. &#x60;first&#x60; counts only the first click a user makes on the in-app message. Later clicks on any element are not counted. | [optional][default to &#39;all&#39;] |
| **page_names** | [**Array&lt;String&gt;**](String.md) | Only include these pages, comma-separated. Requires &#x60;page_name&#x60; in &#x60;group_by&#x60;. | [optional] |
| **element_names** | [**Array&lt;String&gt;**](String.md) | Only include these clickable elements, comma-separated. For custom HTML in-app messages, element names are the &#x60;data-onesignal-unique-label&#x60; values. Requires &#x60;element_name&#x60; in &#x60;group_by&#x60;. | [optional] |
| **show_deleted_pages** | **Boolean** | Include pages that have been removed from the in-app message. No effect without &#x60;group_by&#x60;. | [optional][default to false] |
| **show_deleted_elements** | **Boolean** | Include clickable elements that have been removed from the in-app message. No effect without &#x60;group_by&#x60;. | [optional][default to false] |

### Return type

[**InAppMessageStatsResponse**](InAppMessageStatsResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## view_in_app_messages

> <InAppMessageListResponse> view_in_app_messages(app_id, opts)

View in-app messages

Retrieve a paginated list of the in-app messages in an app, newest first. Each in-app message is returned in a summary representation; use View in-app message for the HTML, targeting, and triggers.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
opts = {
  limit: 20, # Integer | In-app messages per page, up to `20`. A larger value returns `20`. A value below `1` also returns `20`.
  offset: 0 # Integer | Number of in-app messages to skip.
}

begin
  # View in-app messages
  result = api_instance.view_in_app_messages(app_id, opts)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_in_app_messages: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the view_in_app_messages_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InAppMessageListResponse>, Integer, Hash)> view_in_app_messages_with_http_info(app_id, opts)

```ruby
begin
  # View in-app messages
  data, status_code, headers = api_instance.view_in_app_messages_with_http_info(app_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InAppMessageListResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_in_app_messages_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **limit** | **Integer** | In-app messages per page, up to &#x60;20&#x60;. A larger value returns &#x60;20&#x60;. A value below &#x60;1&#x60; also returns &#x60;20&#x60;. | [optional][default to 20] |
| **offset** | **Integer** | Number of in-app messages to skip. | [optional][default to 0] |

### Return type

[**InAppMessageListResponse**](InAppMessageListResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## view_journey

> <Journey> view_journey(app_id, journey_id)

View journey

The Journeys API is in beta. Endpoints and response fields can still change. Retrieve the full configuration of a single journey by its UUID, including its audience and node graph.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
journey_id = 'YOUR_JOURNEY_ID' # String | UUID of the journey to retrieve.

begin
  # View journey
  result = api_instance.view_journey(app_id, journey_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_journey: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the view_journey_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Journey>, Integer, Hash)> view_journey_with_http_info(app_id, journey_id)

```ruby
begin
  # View journey
  data, status_code, headers = api_instance.view_journey_with_http_info(app_id, journey_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Journey>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_journey_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **journey_id** | **String** | UUID of the journey to retrieve. |  |

### Return type

[**Journey**](Journey.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## view_journey_stats

> <JourneyStats> view_journey_stats(app_id, journey_id)

View journey stats

The Journeys API is in beta. Endpoints and response fields can still change. Retrieve performance stats for a single journey: journey-level entry and exit counts, per-node counts keyed by node id, per-branch counts keyed by branch id, and channel delivery stats for message-sending nodes. The response carries no definition detail, so join it by id against the journey from View journey.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
journey_id = 'YOUR_JOURNEY_ID' # String | UUID of the journey to retrieve stats for.

begin
  # View journey stats
  result = api_instance.view_journey_stats(app_id, journey_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_journey_stats: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the view_journey_stats_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<JourneyStats>, Integer, Hash)> view_journey_stats_with_http_info(app_id, journey_id)

```ruby
begin
  # View journey stats
  data, status_code, headers = api_instance.view_journey_stats_with_http_info(app_id, journey_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <JourneyStats>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_journey_stats_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **journey_id** | **String** | UUID of the journey to retrieve stats for. |  |

### Return type

[**JourneyStats**](JourneyStats.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## view_journeys

> <JourneyListResponse> view_journeys(app_id, opts)

View journeys

The Journeys API is in beta. Endpoints and response fields can still change. Retrieve a paginated list of journeys for an app. Returns a summary representation of each journey; use View journey for the full configuration. Uses forward-only cursor-based pagination.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
opts = {
  cursor: 'YOUR_NEXT_CURSOR', # String | Opaque pagination token from a previous response's next_cursor. Omit for the first page.
  limit: 50 # Integer | Maximum journeys to return per page. Minimum 1, maximum 50.
}

begin
  # View journeys
  result = api_instance.view_journeys(app_id, opts)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_journeys: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the view_journeys_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<JourneyListResponse>, Integer, Hash)> view_journeys_with_http_info(app_id, opts)

```ruby
begin
  # View journeys
  data, status_code, headers = api_instance.view_journeys_with_http_info(app_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <JourneyListResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_journeys_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **cursor** | **String** | Opaque pagination token from a previous response&#39;s next_cursor. Omit for the first page. | [optional] |
| **limit** | **Integer** | Maximum journeys to return per page. Minimum 1, maximum 50. | [optional][default to 50] |

### Return type

[**JourneyListResponse**](JourneyListResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## view_template

> <TemplateResource> view_template(template_id, app_id)

View template

Fetch a single template by id.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
template_id = 'e4d3c2b1-a09f-4f1e-8d7c-6b5a4f3e2d1c' # String | 
app_id = 'YOUR_APP_ID' # String | 

begin
  # View template
  result = api_instance.view_template(template_id, app_id)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_template: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the view_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TemplateResource>, Integer, Hash)> view_template_with_http_info(template_id, app_id)

```ruby
begin
  # View template
  data, status_code, headers = api_instance.view_template_with_http_info(template_id, app_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TemplateResource>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_template_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** |  |  |
| **app_id** | **String** |  |  |

### Return type

[**TemplateResource**](TemplateResource.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## view_templates

> <TemplatesListResponse> view_templates(app_id, opts)

View templates

List templates for an app.

### Examples

```ruby
require 'onesignal'
# setup authorization
OneSignal.configure do |config|
  # Configure Bearer authorization: rest_api_key
  config.rest_api_key = 'YOUR_REST_API_KEY'

end

api_instance = OneSignal::DefaultApi.new
app_id = 'YOUR_APP_ID' # String | Your OneSignal App ID in UUID v4 format.
opts = {
  limit: 10, # Integer | Maximum number of templates. Default and max is 50.
  offset: 0, # Integer | Pagination offset.
  channel: 'push', # String | Filter by delivery channel.
  name: 'Welcome' # String | Return only templates whose name contains this text, ignoring case.
}

begin
  # View templates
  result = api_instance.view_templates(app_id, opts)
  p result
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_templates: #{e}"
  puts "Status Code: #{e.code}"
  # `e.error_messages` flattens any error-envelope shape to an Array<String>;
  # the raw body remains on `e.response_body`.
  puts "Error Messages: #{e.error_messages}"
  puts "Response Body: #{e.response_body}"
end
```

#### Using the view_templates_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TemplatesListResponse>, Integer, Hash)> view_templates_with_http_info(app_id, opts)

```ruby
begin
  # View templates
  data, status_code, headers = api_instance.view_templates_with_http_info(app_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TemplatesListResponse>
rescue OneSignal::ApiError => e
  puts "Error when calling DefaultApi->view_templates_with_http_info: #{e}"
  puts "Status Code: #{e.code}"
  puts "Response Body: #{e.response_body}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app_id** | **String** | Your OneSignal App ID in UUID v4 format. |  |
| **limit** | **Integer** | Maximum number of templates. Default and max is 50. | [optional][default to 50] |
| **offset** | **Integer** | Pagination offset. | [optional][default to 0] |
| **channel** | **String** | Filter by delivery channel. | [optional] |
| **name** | **String** | Return only templates whose name contains this text, ignoring case. | [optional] |

### Return type

[**TemplatesListResponse**](TemplatesListResponse.md)

### Authorization

[rest_api_key](https://github.com/OneSignal/onesignal-ruby-api#configuration)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

