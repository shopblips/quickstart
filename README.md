# Shopblips quickstart

Shopblips helps Shopify agencies find new stores to pitch every hour. Start with the [public daily archive](https://shopblips.com/free-lists/daily/) or use the hourly sample API below.

## Read the public hourly sample

Run this with Python 3. The sample is available without an account.

```python
import json
from urllib.request import urlopen

endpoint = "https://shopblips.com/public/api/hourly-sample"
with urlopen(endpoint, timeout=10) as response:
    sample = json.load(response)

print("Window:", sample["window_utc"])
print("Sample rows:", sample["sample_count"])
print("Valid until:", sample["valid_until_utc"])
```

Verification time records when Shopblips observed a storefront. It does not give the store’s launch date.

## Connect through MCP

Open the [Shopblips API and MCP setup guide](https://shopblips.com/docs/mcp/) for the hosted connector and its sign-in steps. Once connected, ask it to summarize the newest public sample and report the time window used.

[Shopblips website](https://shopblips.com/)
