# Web Scraping and Data Parsing Using Beautiful Soup

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=web-scraping-data-parsing-beautiful-soup&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-data-parsing-beautiful-soup&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-data-parsing-beautiful-soup&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-data-parsing-beautiful-soup&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

[<img src="https://img.shields.io/static/v1?label=&message=python&color=brightgreen" />](https://github.com/topics/python)
[<img src="https://img.shields.io/static/v1?label=&message=beautifulsoup&color=yellow" />](https://github.com/topics/beautifulsoup)
[<img src="https://img.shields.io/static/v1?label=&message=Web%20Scraping&color=important" />](https://github.com/topics/web-scraping)

This project provides a clear and concise example of how to fetch content from a website using the [Requests](https://pypi.org/project/requests/) module and then parse it using [BeautifulSoup](https://pypi.org/project/beautifulsoup4/).

- [What is Beautiful Soup?](#what-is-beautiful-soup)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is Beautiful Soup?

[Beautiful Soup](https://pypi.org/project/beautifulsoup4/) is a Python library for pulling
data out of HTML and XML. It takes a document — however malformed — builds a parse tree, and
gives you `find` and `find_all` to search that tree by tag, class, id or any attribute.

It does not fetch anything. That is the division of labour this project demonstrates:
[Requests](https://pypi.org/project/requests/) retrieves the page, Beautiful Soup turns it into
a structure you can query, and pandas writes the result to CSV. For pages that build their
content with JavaScript, or for collection at volume, the fetching step is where a managed
service such as [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-data-parsing-beautiful-soup&groupid=877) replaces `requests`.

## Setting Up

To run this example you will need Python 3. We recommend [setting up a virtual environment](https://docs.python.org/3/library/venv.html)

Install dependencies by running
```bash
$ pip install requests
$ pip install BeautifulSoup4
$ pip install pandas
```

**Note**: You can also install them by using the [requirements.txt](src/requirements.txt) file included in this repository.

```bash
$ pip install -r src/requirements.txt
```

## Web Scraping

A mock bookstore website called https://books.toscrape.com is our scraping target.

Use the `requests` module to fetch a page from it

```python
response = requests.get('https://books.toscrape.com')
```

Once the response is retrieved, check whether the request was successful or not by verifying the `status_code` property

```python
if response.status_code != 200:
    print('Page not found')
    exit(1)

print('Successfully fetched the page')
```

Save the script as `src/scrape.py` and run it. 

```bash
$ python3 src/scrape.py

Successfully fetched the page
```

The `requests` module has successfully retrieved the html content from the website and now all that's left is to parse it.

A working example can be found [here](src/scrape.py)

## Parse HTML

Take a look at the structure of the HTML that you're trying to scrape.

```html
<article class="product_pod">
    ...
    <h3>
        <a href="catalogue/a-light-in-the-attic_1000/index.html" title="A Light in the Attic">A Light in the ...</a>
    </h3>
    ...
</article>
```

The book info is neatly wrapped in an `article` tag. Inside the article, there's a heading (`h3`) that contains an anchor (`a`), which contains the title of the book inside an attribute.

```html
<a ... title="A Light in the Attic">...</a>
```

To parse this HTML content use the BeautifulSoup4 library.

Firstly, import BeautifulSoup
```python
from bs4 import BeautifulSoup
```

Then, create an instance of the `BeautifulSoup` class and load the HTML content that has been retrieved from the web page previously.

```python
soup = BeautifulSoup(response.content, 'html.parser')
```

Retrieve all the article tags

```python
articles = soup.find_all('article')
```

Define a `titles` array that will hold all the book titles extracted from the current HTML

```python
titles = []
```

Iterate through every article to extract the title attribute of the anchor tag. You may want to print the title as well, just to see whether the script works as expected

```python
for article in articles:
    title = article.h3.a.attrs['title']
    titles.append(title)
    print(title)
```

Save the script as `src/parse.py` and run it

```python
$ python3 src/parse.py                                              
Successfully fetched the page         
A Light in the Attic       
Tipping the Velvet
Soumission
...
```

All the book titles have been parsed successfully!

A working example can be found [here](src/parse.py)

## Save to csv

Printing everything to standard output can become messy at times. Instead, it is a good idea to save the results into a CSV file. 

Start by deleting the `print` function.
```python
print(title) # delete this!
```

Next, create a data frame object by using the `pandas` library. In the constructor, pass a dictionary that contains the name of the column ("Title") and an array of titles that was parsed previously.

```python
data_frame = pandas.DataFrame({'Title': titles})
```

Finally, save the data frame to a file by using the `to_csv` method

```python
data_frame.to_csv('books.csv', index=False, encoding='utf-8')
```

Save the script as `src/save.py` and execute it.

```bash
$ cd src
$ python3 save.py
Successfully fetched the page
```

Use the `cat` Unix utility to print the csv file. 

```bash
$ cat books.csv
Title
A Light in the Attic       
Tipping the Velvet
Soumission
...
```

The newly created file now contains all the book titles from the web page.

The final version of the script can be found [here](src/save.py)

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Fetching a page | `requests` against a target, and checking the response before parsing it |
| Building the soup | Handing the response body to Beautiful Soup and choosing a parser |
| Finding elements | `find` and `find_all` by tag, class and attribute |
| Extracting text | Pulling clean strings out of matched elements rather than raw markup |
| Structuring results | Rows assembled into a list of records ready for a DataFrame |
| Saving to CSV | pandas writing the parsed data to a file you can open elsewhere |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-scraping-data-parsing-beautiful-soup&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which parser should I use?

`html.parser` ships with Python and is used in the examples. `lxml` is faster and more forgiving on broken markup — see the [lxml tutorial](https://github.com/oxylabs/lxml-tutorial) — and `html5lib` parses the way a browser does, at a cost in speed.

### What is the difference between `find` and `find_all`?

`find` returns the first match or `None`; `find_all` returns a list of every match. Calling `.text` on the result of `find_all` is a common error — iterate the list first.

### Why does my scraped page not contain the data I see in the browser?

Because the browser ran JavaScript and `requests` did not. Either drive a real browser, or have [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-data-parsing-beautiful-soup&groupid=877) render the page and return the finished HTML for Beautiful Soup to parse.

### How do I select by CSS selector instead?

`soup.select('div.price > span')` takes a CSS selector and returns a list, which is often shorter than the equivalent chain of `find` calls.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-data-parsing-beautiful-soup&groupid=877) — managed fetching and rendering, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-data-parsing-beautiful-soup&groupid=877)
- [Beautiful Soup parsing tutorial](https://github.com/oxylabs/beautiful-soup-parsing-tutorial)
- [lxml tutorial](https://github.com/oxylabs/lxml-tutorial) — the faster parser, with XPath
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-scraping-data-parsing-beautiful-soup&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-data-parsing-beautiful-soup&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
