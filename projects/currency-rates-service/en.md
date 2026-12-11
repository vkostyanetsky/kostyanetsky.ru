---
title: Exchange Rate Service
description: A set of applications that collect currency exchange rates in the UAE
  and Saudi Arabia.
created: 2022-07-16 00:00:00
stacks:
- python
- fastapi
- mongodb
- telegram
- 1c-v8
- fb-erp
options:
- no-rss
- draft
---

We wanted FirstBit ERP users to be able to automatically retrieve the dirham exchange rates published by the Central Bank of the UAE.

We could have added the website parsing code to the configuration itself, but that approach had several drawbacks: the Central Bank’s website offers no convenient way to retrieve exchange rates, the website is unreliable, and any changes to the parsing logic would have to be applied across many databases.

Instead, I wrote a Python console application that regularly downloads the published exchange rates into its own database and exposes them through a REST service. We deployed the application on our infrastructure, and I only had to add scheduled requests to the service in FirstBit ERP.

The server-side code is [available](https://github.com/vkostyanetsky/UAExchangeRates) on GitHub.
