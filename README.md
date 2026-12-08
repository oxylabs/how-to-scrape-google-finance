# How to Scrape Google Finance with Python

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/6-scrape-google-finance.png)](https://oxylabs.io/products/scraper-api/serp/google?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-finance&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-finance&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-finance&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-finance&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Follow this Python tutorial to learn how to scrape public data from Google Finance, such as **stock titles**, **pricing**, and **price changes in percentages**. We'll show how you can use Oxylabs' [Web Scraper API](https://oxylabs.io/products/scraper-api/web?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-finance&groupid=877) for this task, which requires a subscription. To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

- [Step 1: Install prerequisite libraries](#step-1-install-prerequisite-libraries)
- [Step 2: Build the core structure](#step-2-build-the-core-structure)
- [Step 3: Create a parsing logic](#step-3-create-a-parsing-logic)
  * [1) Collect prices](#1-collect-prices)
  * [2) Get the stock price change in %](#2-get-the-stock-price-change-in-percentages)
  * [3) Retrieve the stock title](#3-retrieve-the-stock-title)
- [Complete code sample](#complete-code-sample)
- [What is Google Finance scraping?](#what-is-google-finance-scraping)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is Google Finance scraping?

Scraping Google Finance means pulling quoted figures off its ticker pages — the stock title, the
current price and the percentage change — into a format you can store and compare, rather than
reading them one page at a time.

It is a good first scraping project because the data is well structured and the page is simple, and
a poor one to do naively, because the markup changes and repeated automated requests get challenged.
The tutorial below builds the parser step by step, then shows the same job running through an API
that handles access.

> **About this section:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-finance&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-finance&groupid=877) instead.

## Step 1: Install prerequisite libraries

In your terminal, run this `pip` command:

```bash
pip install requests bs4
```
You may skip Beautiful Soup altogether and instead use [Custom Parser](https://oxylabs.io/features/custom-parser?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-finance&groupid=877), which is built into the API.

## Step 2: Build the core structure

Next, let's define the general logic for the finance data scraper. We’ll create functionality for defining multiple Google Finance URLs that we’d like to scrape. Afterwards, we’ll take these URLs one by one, collect the information we need and save it as a JSON file. The following function will return the scraped Google Finance HTML page:

```python
import requests
from bs4 import BeautifulSoup


def get_finance_html(url):
   payload = {
       'source': 'google',
       'render': 'html',
       'url': url,
   }

   response = requests.request(
       'POST',
       'https://realtime.oxylabs.io/v1/queries',
       auth=('username', 'password'), # User your API credentials here.
       json=payload,
   )

   response_json = response.json()

   html = response_json['results'][0]['content']

   return html
```

> [!NOTE]
> Don’t forget to replace the **USERNAME** and **PASSWORD** with your own Oxylabs API credentials.

For the next step, we’ll be creating a function that accepts a `BeautifulSoup` object created from the HTML of the whole page. This function will create and return an object containing stock information. Let’s try to form the function in a way that makes it easy to extend (in case we need to.) 

```python
def extract_finance_information_from_soup(soup_of_the_whole_page):
# Put data extraction here.

   listing = {}

   return listing
```

Since we can now get the HTML and have a function to hold our information extraction, we can combine both of those into one:

```python
def extract_finance_data_from_urls(urls):
   constructed_finance_results = []

   for url in urls:
       html = get_finance_html(url)

       soup = BeautifulSoup(html,'html.parser')
  
       finance = extract_finance_information_from_soup(soup)

       constructed_finance_results.append({
           'url': url,
           'data': finance
       })

   return constructed_finance_results
```

This function will take an array of URLs as a parameter and return an object of extracted financial data.

Last but not least, we need a function that takes this data and saves it as a file: 

```python
def save_results(results, filepath):
    with open(filepath, 'w', encoding='utf-8') as file:
        json.dump(results, file, ensure_ascii=False, indent=4)

    return
```

To wrap this up, we’ll create a simple `main()` function that invokes all that we’ve built so far: 

```python
def main():
   results_file = 'data.json'

   urls = [
       'https://www.google.com/finance/quote/BNP:EPA?hl=en',
       'https://www.google.com/finance/quote/.DJI:INDEXDJX?hl=en',
       'https://www.google.com/finance/quote/.INX:INDEXSP?hl=en'
   ]

   constructed_finance_results = extract_finance_data_from_urls(urls)

   save_results(constructed_finance_results, results_file)
```

We’ve successfully built the core of the application. Now, let’s move on to creating functions for extracting specific data from Google Finance.

## Step 3: Create a parsing logic

### 1) Collect prices

First on the list is the pricing data. Navigating the HTML of Google Finance can get tricky (it seems to be quite dynamic), so let’s see how we can pinpoint the price. 

We can see that most of the information about the stock is located inside a container named `main`.

![](/images/image_1.png)

Then, we’ll specify the `div` with the price itself – `AHmHk`.

![](/images/image_2.png)

Now that we’ve gathered everything, let’s write the function itself:

```python
def get_price(soup_element):
   price = soup_element.find('main').find('div','AHmHk').get_text()

   return price
```

### 2) Get the stock price change in percentages 

Another important piece of information is the historical data for price changes. We’ll begin with the same `main` container that we’ve found earlier and specify an inner `div` that will contain only the price change – `JwB6zf`.

![](/images/image_3.png)

We’ve got all of the needed CSS information, so let’s extract the stock price change.

```python
def get_change(soup_element):
   change = soup_element.find('main').find('div','JwB6zf').get_text()

   return change
```

### 3) Retrieve the stock title

For the last piece of information, we’ll need the **name of the stock**.
Again, we begin with the same `main` container. Then, we can specify an inner `div` that contains the name, which is `zzDege`.

![](/images/image_4.png)

The final step is to put this into a function for extraction.

```python
def get_name(soup_element):
   name = soup_element.find('main').find('div','zzDege').get_text()
  
   return name
```
Having all of these functions for financial data extraction, we just need to add them to the place we designated earlier to finish up our code:

```python
def extract_finance_information_from_soup(soup_of_the_whole_page):
   price = get_price(soup_of_the_whole_page)
   change = get_change(soup_of_the_whole_page)
   name = get_name(soup_of_the_whole_page)

   listing = {
       "name": name,
       "change": change,
       "price": price
   }

   return listing
```

## Complete code sample

```python
from bs4 import BeautifulSoup
import requests
import json

def get_price(soup_element):
   price = soup_element.find('main').find('div','AHmHk').get_text()

   return price


def get_change(soup_element):
   change = soup_element.find('main').find('div','JwB6zf').get_text()

   return change


def get_name(soup_element):
   name = soup_element.find('main').find('div','zzDege').get_text()
  
   return name


def save_results(results, filepath):
   with open(filepath, 'w', encoding='utf-8') as file:
       json.dump(results, file, ensure_ascii=False, indent=4)

   return


def get_finance_html(url):
   payload = {
       'source': 'google',
       'render': 'html',
       'url': url,
   }

   response = requests.request(
       'POST',
       'https://realtime.oxylabs.io/v1/queries',
       auth=('username', 'password'),
       json=payload,
   )

   response_json = response.json()

   html = response_json['results'][0]['content']

   return html


def extract_finance_information_from_soup(soup_of_the_whole_page):
   price = get_price(soup_of_the_whole_page)
   change = get_change(soup_of_the_whole_page)
   name = get_name(soup_of_the_whole_page)

   listing = {
       "name": name,
       "change": change,
       "price": price
   }

   return listing


def extract_finance_data_from_urls(urls):
   constructed_finance_results = []

   for url in urls:
       html = get_finance_html(url)

       soup = BeautifulSoup(html,'html.parser')
  
       finance = extract_finance_information_from_soup(soup)

       constructed_finance_results.append({
           'url': url,
           'data': finance
       })

   return constructed_finance_results


def main():
   results_file = 'data.json'

   urls = [
       'https://www.google.com/finance/quote/BNP:EPA?hl=en',
       'https://www.google.com/finance/quote/.DJI:INDEXDJX?hl=en',
       'https://www.google.com/finance/quote/.INX:INDEXSP?hl=en'
   ]

   constructed_finance_results = extract_finance_data_from_urls(urls)

   save_results(constructed_finance_results, results_file)


if __name__ == "__main__":
   main()
```

Looking to scrape data from other Google sources? [Google Search Results](https://github.com/oxylabs/scrape-google-python), [Google Sheets for Basic Web Scraping](https://github.com/oxylabs/web-scraping-google-sheets), [How to Scrape Google Shopping Results](https://github.com/oxylabs/scrape-google-shopping), [Google Play Scraper](https://github.com/oxylabs/google-play-scraper), [How To Scrape Google Jobs](https://github.com/oxylabs/how-to-scrape-google-jobs), [Google News Scrpaer](https://github.com/oxylabs/google-news-scraper), [How to Scrape Google Scholar](https://github.com/oxylabs/how-to-scrape-google-scholar), [How to Scrape Google Flights with Python](https://github.com/oxylabs/how-to-scrape-google-flights), [Scrape Google Trends](https://github.com/oxylabs/how-to-scrape-google-trends)

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Portfolio tracking | Price and daily change for a list of tickers |
| Threshold alerts | The same tickers on a schedule, compared against a target |
| Sector comparison | Several tickers at once, lined up by percentage change |
| Backfilling a dataset | Daily snapshots, stored for later analysis |
| Dashboards and reports | Structured rows that feed a sheet or a BI tool |
| Model inputs | Clean numeric fields, with no HTML parsing downstream |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-finance&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

## FAQ

### Is scraping Google Finance legal?

Publicly available market data is generally collectable, but the target's terms still apply. Nothing
here involves personal data. For a commercially important project, take legal advice on your case.

### Which fields does this tutorial extract?

Stock title, price and the percentage change — built up one parser at a time, then combined in the
complete code sample.

### Why did my selectors stop working?

Google Finance changes its markup periodically. Print the HTML you actually received before
rewriting selectors: a challenge page and a layout change look the same to a parser.

### Can I track many tickers at once?

Yes. The parsing logic is per page, so a loop over ticker URLs gives you a row per symbol.

### Do I need an API to do this?

Not for a handful of pages. It starts to matter when the job runs unattended or at volume, where
access and retries are the part that breaks.

## Learn more

- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-finance&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-finance&groupid=877)
- [Integrations and code examples](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-finance&groupid=877)
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-finance&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-finance&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
