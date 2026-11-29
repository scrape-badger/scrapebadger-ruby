# ScrapeBadger::AccountInfo

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **credits_balance** | **Integer** |  |  |
| **subscription_credits_balance** | **Integer** |  |  |
| **total_credits_balance** | **Integer** |  |  |
| **max_concurrency** | **Integer** |  |  |
| **concurrent_requests** | **Integer** |  |  |
| **subscription** | [**SubscriptionInfo**](SubscriptionInfo.md) |  | [optional] |
| **agent_trial** | [**AgentTrialInfo**](AgentTrialInfo.md) |  | [optional] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::AccountInfo.new(
  credits_balance: null,
  subscription_credits_balance: null,
  total_credits_balance: null,
  max_concurrency: null,
  concurrent_requests: null,
  subscription: null,
  agent_trial: null
)
```

