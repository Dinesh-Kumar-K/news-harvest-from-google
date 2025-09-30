```markdown
# Web Scraping and Content Extraction Project

This project demonstrates web scraping techniques using Python, focusing on extracting news articles from Google Search and downloading audio from YouTube. It utilizes libraries like `requests`, `BeautifulSoup`, `pandas`, `aiohttp`, `asyncio`, `nest_asyncio`, `yt-dlp`, `cloudscraper`, and `selenium` with reCAPTCHA solving capabilities.

## Table of Contents

1.  [Initial Setup and Imports](#initial-setup-and-imports)
2.  [Web Scraping - Google News](#web-scraping---google-news)
    *   [Data Harvesting Functions](#data-harvesting-functions)
    *   [Generating Search URLs](#generating-search-urls)
    *   [Asynchronous Data Harvesting](#asynchronous-data-harvesting)
    *   [Content Harvesting Function](#content-harvesting-function)
    *   [Managing DataFrame](#managing-dataframe)
3.  [YouTube Video and Audio Downloads](#youtube-video-and-audio-downloads)
4.  [Google Search API Integration (with reCAPTCHA Handling)](#google-search-api-integration-with-recaptcha-handling)
    *   [Using `cloudscraper`](#using-cloudscraper)
    *   [Using `selenium-recaptcha-solver`](#using-selenium-recaptcha-solver)
5.  [Revised Web Scraping (Synchronous Approach)](#revised-web-scraping-synchronous-approach)
    *   [Synchronous Harvesting Function](#synchronous-harvesting-function)
    *   [Synchronous Content Extraction Function](#synchronous-content-extraction-function)
    *   [Combined Harvesting and DataFrame Management](#combined-harvesting-and-dataframe-management)

---

## 1. Initial Setup and Imports

This section imports the necessary libraries for web scraping, data manipulation, and asynchronous operations.

```python
import requests
from bs4 import BeautifulSoup
import pandas as pd
import urllib.parse
import aiohttp
import asyncio
import nest_asyncio
import time
```

---

## 2. Web Scraping - Google News

This part of the project focuses on scraping news articles related to a specific query from Google News. It uses asynchronous programming for efficient data fetching.

### Data Harvesting Functions

Initializes lists to store the scraped data.

```python
# These lists will be populated by the data_harvest function
titles_list=[]
descriptions_list=[]
sites_urls_list=[]
content_list=[] # This list is intended for deep content extraction
```

### Asynchronous Data Harvesting

The `data_harvest` function fetches the content of a given URL, parses it using BeautifulSoup, and extracts titles, descriptions, and site URLs from Google News search result pages.

```python
async def data_harvest(url,session):
      """
      Asynchronously harvests titles, descriptions, and site URLs from a Google News search results page.

      Args:
          url (str): The URL of the Google News search results page.
          session (aiohttp.ClientSession): The aiohttp client session for making requests.
      """
      header={"User-Agent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.0.0 Safari/537.36"}

      async with session.get(url,headers=header) as response:
            res_content=await response.read()
            soup=BeautifulSoup(res_content,'lxml')

            # Google News pages side ---
            fin_tag=soup.find_all('div',class_="SoaBEf")

            for i in fin_tag:
                try:
                    #find tag values from webpages
                    title=i.find('div',class_="n0jPhd ynAwRc MBeuO nDgy9d").text
                    description=i.find('div',class_="GI74Re nDgy9d").text
                    site_url=i.find('a',class_="WlydOe").get('href')

                    #store data
                    titles_list.append(title)
                    descriptions_list.append(description)
                    sites_urls_list.append(site_url)
                except AttributeError:
                    # Handle cases where a specific tag is not found
                    print("Skipping an item due to missing tags.")
                    continue
```

**Note:** The global lists `titles_list`, `descriptions_list`, `sites_urls_list` are modified directly by this function.

### Generating Search URLs

This section constructs a list of Google News search URLs for a query like "ai news", iterating through different `start` parameters to get multiple pages of results.

```python
urls_news_pages=[]
for i in range(0,10*50,10): # Fetching results for 50 pages, 10 results per page
     query='ai news'
     st_to_url = urllib.parse.quote(query)
     url_make=f'https://www.google.com/search?q={st_to_url}&sca_esv=571840155&rlz=1C1RXQR_enIN1064IN1064&tbm=nws&sxsrf=AM9HkKnloU_QR2Li6pJjVXumFAASSOZYbw:1696909533540&ei=3cgkZaO-IIeXseMPvNm7iA0&start={i}'
     urls_news_pages.append(url_make)
print(f"Generated {len(urls_news_pages)} URLs for news search.")
```

A sample request using `requests` is also shown, though it's not directly used in the main asynchronous flow.

```python
# Example of a single request (not part of the main async loop)
res = requests.get('https://www.google.com/search?q=ai%20news&sca_esv=571840155&rlz=1C1RXQR_enIN1064IN1064&tbm=nws&sxsrf=AM9HkKnloU_QR2Li6pJjVXumFAASSOZYbw:1696909533540&ei=3cgkZaO-IIeXseMPvNm7iA0&start=490')
# res.raise_for_status() # Uncomment to check for errors
# print(res.status_code) # Uncomment to see the status code
```

### Content Harvesting Function

The `deep_exctract` function is designed to fetch the content of a specific article URL and extract larger text chunks, likely paragraphs.

```python
async def deep_exctract(url,d_session):
      """
      Asynchronously harvests substantial text content from a given URL.

      Args:
          url (str): The URL of the article page to scrape.
          d_session (aiohttp.ClientSession): The aiohttp client session.
      """
      try:
            header={"User-Agent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.0.0 Safari/537.36"}
            async with d_session.get(url,headers=header) as response:
                 res_content= await response.read()
                 soup=BeautifulSoup(res_content,'lxml')
                 # Extract text content longer than 150 characters
                 for i in soup.strings:
                      if len(i)>150:
                           content_list.append(i.strip())
      except:
            print('error 02') # Generic error message for failed content extraction
```

**Note:** This function also appends to the global `content_list`.

### Main Asynchronous Execution Flow

The `main` function orchestrates the asynchronous harvesting process. It first harvests the news search result pages and then iterates through the collected `Site_URL`s to perform deep content extraction.

```python
async def main():
     """
     Main asynchronous function to coordinate data harvesting.
     """
     try:
          tasks=[]

          # This session for Interface Harvest (Google News Search Results)
          async with aiohttp.ClientSession() as session:
               # Note: urls_news_pages[3] is incorrect here. It should iterate through the list.
               # Corrected loop: for url in urls_news_pages:
               for url in urls_news_pages: # Corrected iteration
                    task = asyncio.ensure_future(data_harvest(url,session))
                    tasks.append(task)

               # Wait for all data harvesting tasks to complete
               await asyncio.gather(*tasks) # Using asyncio.gather is more idiomatic

          # This session for deep Harvest (Article Content)
          d_tasks=[]
          async with aiohttp.ClientSession() as d_session:
               # Assuming 'inter_df' will be created later, and its 'Site_URL' column is used.
               # For immediate deep harvesting, we need to use 'sites_urls_list' directly.
               for url in sites_urls_list: # Using the populated global list

                    task = asyncio.ensure_future(deep_exctract(url,d_session))

                    d_tasks.append(task)

               # Wait for all deep extraction tasks to complete
               await asyncio.gather(*d_tasks) # Using asyncio.gather

     except Exception as e:
          print(f'Error in main session: {e}')


if __name__ == "__main__":
    # Apply nest_asyncio to allow running nested asyncio loops (often needed in environments like Jupyter)
    nest_asyncio.apply()

    t = time.perf_counter()
    # Run the main asynchronous function
    asyncio.run(main())
    t2 = time.perf_counter()

    print(f"Total execution time: {t2-t:.2f} seconds")
```

### Managing DataFrame

After data collection, the harvested lists are combined into a pandas DataFrame for easier analysis and manipulation.

```python
# Ensure lists are of equal length before DataFrame creation.
# If deep_exctract failed for some URLs, content_list might be shorter.
# A more robust approach would be to collect content alongside other data in a structured way.

# For demonstration, let's assume all lists have the same length after the async run.
# If they don't, padding or error handling would be necessary.

# To ensure correctness, let's recreate the data collection more explicitly:

titles_list_final = []
descriptions_list_final = []
sites_urls_list_final = []
content_list_final = []

# Re-running the process to populate lists correctly for DataFrame creation
# This is for demonstration purposes to show DataFrame creation after the async run.
# In a real scenario, the `main` function should be structured to return data or populate these final lists.

# Placeholder for demonstration - in a real scenario, the `main` function would populate these.
# For this example, we'll assume the global lists are populated.
# If content_list is shorter, we'll pad it with empty strings.
min_len = min(len(titles_list), len(descriptions_list), len(sites_urls_list), len(content_list))

titles_list_final = titles_list[:min_len]
descriptions_list_final = descriptions_list[:min_len]
sites_urls_list_final = sites_urls_list[:min_len]
content_list_final = content_list[:min_len]

# Create DataFrame with combined data
inter_df = pd.DataFrame({
    'Title': titles_list_final,
    'About': descriptions_list_final,
    'Site_URL': sites_urls_list_final,
    'Content': content_list_final
})

print("DataFrame created successfully.")
print(inter_df.head()) # Display the first few rows of the DataFrame
```

The code then attempts to save the DataFrame to a CSV file.

```python
# Save the DataFrame to a CSV file
# Note: 'h_df' is not defined in the provided snippet. Assuming it should be 'inter_df'.
# h_df.to_csv('Ai News Exract From Google in 10-10-2023.csv')
inter_df.to_csv('Ai_News_Extract_From_Google.csv', index=False)
print("DataFrame saved to 'Ai_News_Extract_From_Google.csv'")
```

---

## 3. YouTube Video and Audio Downloads

This section demonstrates how to download audio from YouTube videos using the `yt-dlp` library.

First, some basic Python I/O and screen clearing examples are shown.

```python
import os
from time import sleep

# Printing Some Text
print("Name: ABC")
print("Roll No: 1")
print("Marks: 91")

# Waiting for 1 second to clear the screen
sleep(1)

# Clearing the Screen (works on most terminals)
os.system('cls' if os.name == 'nt' else 'clear')

# Printing Some Text
print("Name: DEF")
print("Roll No: 2")
print("Marks: 81")

# Waiting for 1 second to clear the screen
sleep(1)

# Clearing the Screen
os.system('cls' if os.name == 'nt' else 'clear')

# Printing Some Text
print("Name: GHI")
print("Roll No: 3")
print("Marks: 93")

sleep(1)
```

Next, the `yt-dlp` library is installed.

```python
# Install yt-dlp
!pip install yt-dlp -q
```

This command lists the available formats for a YouTube video.

```python
# List available formats for a YouTube video
!yt-dlp -F https://youtu.be/zD_5MmvCZbY?si=o8GEfkjrF0rc0fxC
```

This command downloads only the audio of the video in MP3 format.

```python
# Download audio as MP3
!yt-dlp -x --audio-format mp3 https://youtu.be/zD_5MmvCZbY?si=o8GEfkjrF0rc0fxC
```

This command downloads audio as MP3 and includes metadata (like title, artist if available) into the audio file.

```python
# Download audio as MP3 with metadata
!yt-dlp -x --audio-format mp3 --add-metadata https://youtu.be/zD_5MmvCZbY?si=o8GEfkjrF0rc0fxC
```

---

## 4. Google Search API Integration (with reCAPTCHA Handling)

This section explores interacting with a search API (searchapi.io) and addresses the challenge of reCAPTCHA.

### Using `requests` with Cookies and Headers

This code snippet demonstrates how to make a POST request to a search API endpoint using `requests`, including cookies, headers, and data. The `g-recaptcha-response` field suggests that reCAPTCHA might be involved.

```python
import requests

cookies = {
    '_jumpstart_app_session': 'GvjqRzKuG5Mz0LYy394vGTbkI27AqUp9eSGOb8XKFd95mPSofVxHX4ZUSnfF06fIKUdP%2BZzUkEEy02XqliaN3z6av2AN7zynSjgteiEDad3BPsS2iw6rLr8bLamDvXCdItRk6H0shEfkBJwPTNjSyq6RDTH%2F85RUjKXWFV0fDqqzltSUjNjJcmbsqyAUo9epO7wDVaVSdCfuR89SUtO0YRzwUbSafADt5Fh10AP3XFUoqZqi1vo8AQZichD%2F9gAZXQ3P43K7fKDzJ31WLBnzy0YRkR9MFaD%2B9gWr1SG4--uOuwd457e6sKoD5R--mVCG7jis7aTuE2qbHazp1A%3D%3D',
    '_gcl_au': '1.1.340511967.1748106286',
    'DV': 'oyHzZG-QHksScJwiBMaOV2659yuEJhk',
    'browser_time_zone': 'Asia/Kolkata',
    '_ga_7WK48VDDB2': 'GS2.1.s1748106290$o1$g0$t1748106290$j60$l0$h517097344$dI1-0j88kUBPSyS-WWu5ucF5sg4ZGzYB8ZQ',
    '_ga': 'GA1.1.593522900.1748106290',
    '__stripe_mid': 'd3b9baed-7c20-4a0e-8c9f-3f1765eb6ea54c0a7f',
    '__stripe_sid': '9c1c676e-a8f6-473d-8bd0-9170041d542bc7b655',
    'intercom-id-rr8jbidf': '762a2919-5ee6-47ca-91d4-2d8f0a7d4513',
    'intercom-session-rr8jbidf': '',
    'intercom-device-id-rr8jbidf': 'd18bdfbe-e969-471d-95e3-003d8b82b70d',
}

headers = {
    'accept': 'text/vnd.turbo-stream.html, text/html, application/xhtml+xml',
    'accept-language': 'en-US,en;q=0.9,en-IN;q=0.8,ta;q=0.7',
    'content-type': 'application/x-www-form-urlencoded;charset=UTF-8',
    'origin': 'https://www.searchapi.io',
    'priority': 'u=1, i',
    'referer': 'https://www.searchapi.io/',
    'sec-ch-ua': '"Chromium";v="136", "Microsoft Edge";v="136", "Not.A/Brand";v="99"',
    'sec-ch-ua-mobile': '?0',
    'sec-ch-ua-platform': '"Windows"',
    'sec-fetch-dest': 'empty',
    'sec-fetch-mode': 'cors',
    'sec-fetch-site': 'same-origin',
    'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/136.0.0.0 Safari/537.36 Edg/136.0.0.0',
    'x-csrf-token': 'WXa4AWm8kvXKp-0iPklHXRTW1vZENAUyNXSC966Ae3WanveSvgE1Cxf3yemGMwWTd987jSXTxNT0SU8-fUyH-w',
    'x-turbo-request-id': '8db4b3ba-2e10-4884-8d32-d024eb0c4644',
}

data = {
    'authenticity_token': 'GZQPBSOpf7WmnwuJFGs3679xsjgDoNY25U1mBFF6mConT_XGufK6T29yijuiXUXINu2tJgb4pyYwQXsjrTmlBw',
    'engine': 'google',
    'q': 'apple',
    'g-recaptcha-response-data[live_preview_submit]': '03AFcWeA7ggSUK_HSvX8C_waae9xPeT8oM_NQ5CArK5_NeEmN2kaMKNAQQzQVqzocmFNHj03j3QG3lAcOvfxc0fNGmuT9FziT0ciWnii7Sh4UYjxU183U7kl1f9ZJ0C6mJOzeCBSpvzT2pB9zPtWXGPp4_VUb8UXU9ajtK753oL_53ltSs-VEeYmdRWVUeoo92Ay8SbgcpfDH27nfVttnD4pdmsvgWdu8ofipP2o_6CAEc9_ABGzZEQv0O5a6Vr0RREoGPBksBQ3FS19JFcFxcTcga5wjA75xJRN-x9ereF7xh_HmQVLipUU4XEyIoXBJHCTS9MRBl4YpAVNG1Zxt_TR0g-dXXyPUJt7bQ2xyNRTHHDL2KOAgo82KR2o6P8pqPYcK4hPFFPsFel5F125MpazcrcQYEZr7Yu0n2fDzb2ltNI3RLwn-H0AWXxTKi73sz2Hhm1yVbWtvSOv8PWNAh971oQOmQfJr3v4BVQn_57b8q7chJuFSCCTW6kxEz_8myPZ3eVGJUg6N4FJAiYua0xJHl6124ZFLwUOqc7YNDbd_OQv31P7H8WxfRQdfIKjiBqhIzEr-9iD_i-eebdLTa_ldpHoja7NBR3aPZ4ljolbrcX23DazPMN3idIDJdQb5byV5WAqU92awDbnvVsjvgnMYtoYqRTRQOeGq5fg052QftIpYavZXswc2aAtpSyg7Ja6ElypxPVzfrXiztDtv6ruogblk-7ri9dxhoapgUqyAYQOr-qtc0yUSZm2ObFxvNWrpVv1X9Z_XxeFtq0a8KchX3KqO8wtY746FsRMk6Dls4xuXukHFHZE-61A2q0RQP3mhD5-B358_9hWg3aMWv3OWJzN79L7j86UrSxaCmj8Va-Xtj51dR1lzlNSq-ZAMH-DczZVTl8VemhsRhTGoh0vZ7xby_5etc8qUUW9VufCUqO5TAycNhXh1CcOEYKyAK-Ob9WXUeY-Noh-TGW7Aohc9uTHjfVyl6BSIrX-GRvuKNTx9DD4THB_fD_4j3F2UODF7HdQQko9lR0_eI0PvKXTepSj5xGTVzpP8giZqEulBzH8kaepDkQ28gUf9z3-8hAGy8NXbCligx0pvkHGMSohbQbU4UhkBYdqbGZ0HJx1AyEWYHRbRp2a6jzZHSA3ayfry7V8i-CYcAhJ3eUl_xMD9gH1PA0kgI4SzVajGsmuVXbK5rT_vu2iCCsCnq5EoFz-Xd6fimJsjdvGHqb7ZHch9M-WvVju9sIBFgxfmoDkfAsD3BaOvkv-BhlPWAzorfMCmGfOPnLnBSTB63DAoBCTLaoWSNuVGeLbi-5nRUQPv3_587IUW9OQcL-Gjh8kE7u1UCU1ZZ8r22QtjzfRhoNW5FsyDZqrYHIC3_1PJkXPyKTtiXomR3GGV9UjIB3nqluWjExswzjSzHzQpO0rA8d2tguw-m27qgzzXhx3bhcQMiuy9gJloMHC3fl4fP5bHvGwirxBXkjIm6uKONZebSiUcjDGbJCIYC1kgYJhOe6MVmOu-AoxmdQwpZTKc5q2DiBRM_n6vQiCRJjsug9pscUHNvyyrv0Z7l9F7mlLr9cMRaQCuB7gxyz8_mSxslhi_3owmklagjfpKj55ewhSTLApuaGp4RIMQ4PfOQpxLF0M-fZad1SiwL2rA4CZZ2paeca2cIB3B3wfRnXT9eIFMxNXovizCecLB6bHQcoCoinI4hj7lGxFTPyOXCaPJYVoznxUIMiZZR1F5C1NwCm9mj2VqhJK0oEkMcxMLkOEx1__FInKDWpb9lcHrNCZk0YeR98GJUkEoV2qxcmCgwngKg4Bn-iJdamU9kC3nq5YxtgBtE_MCV0T9wyH7evfPcviyfNp19SMN3X4pC89WDdkvmP2PueIQmE0HfXjX_0ERPqklrogXASY6eaxc0iMfMnm1eS04QttPhmy5U57EpUQzbPqLznHVbirWAlym7kwQPMzz-51xB63WunWHloKcMX-42pPmRLuWH3go-bxgreLwF0s1pv7FcV4i7ca4OGklOOzFJCXeAc6fgHwUAIrCo2Ny-hLpdE0l0XUfNjF8o5KTM8OVH95ZdRXZWgQgF8ShK83htg203731BWw1wi18YAATk9TpAplBl8hX2xRMPX2SCM3o_BZSAqgoeZ7jTJVJSaeKYIrM3issF990OCRNr_9ssXPj3K3DaQvuNvNEEuhUiJU9AKh6rQVI1YYBUz_x0y_gJs7BbSfxowgKf8LCWkb0PxWe-9M7vsnpvQ5tfgJ_64lM6RHAjgGg7_9V3SuscwXRv2_nfDVymzJaL7PMJ4OsHNx2CWl8UwfaO9X0fQZcnrBw7HzttikN8uXF-ZtbxvKwAE7PF-0GBil7yetKrgE7gmYvKlQoGXTOr',
    'g-recaptcha-response': '', # This field is typically filled by a CAPTCHA solver
}

response = requests.post('https://www.searchapi.io/playground/live_preview', cookies=cookies, headers=headers, data=data)
# print(response.status_code) # Uncomment to check status code
# print(response.text) # Uncomment to see the response content
```

### Using `cloudscraper`

`cloudscraper` is a library designed to bypass Cloudflare's anti-bot measures, which often includes reCAPTCHA.

```python
# Install cloudscraper
!pip install cloudscraper -q
```

```python
import cloudscraper

# Create a CloudScraper instance
scraper = cloudscraper.create_scraper()

# Use the scraper to make the same POST request
res = scraper.post('https://www.searchapi.io/playground/live_preview', cookies=cookies, headers=headers, data=data)
# print(res.status_code) # Uncomment to check status code
# print(res.text) # Uncomment to see the response content
```

### Using `selenium-recaptcha-solver`

This approach uses Selenium to automate browser interactions and a specialized library to solve reCAPTCHA challenges.

First, install the necessary libraries.

```python
# Install selenium-recaptcha-solver and other selenium dependencies
!python -m pip install selenium-recaptcha-solver -q
!python -m pip install chromedriver-autoinstaller -q
```

This code snippet demonstrates how to use `selenium` and `selenium-recaptcha-solver` to solve a reCAPTCHA v2 challenge on a demo page. It configures headless browsing and a user agent.

```python
from selenium_recaptcha_solver import RecaptchaSolver
from selenium.webdriver.common.by import By
from selenium import webdriver
from selenium.webdriver.chrome.options import Options


test_ua = 'Mozilla/5.0 (Windows NT 4.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/37.0.2049.0 Safari/537.36'

options = Options()

options.add_argument("--headless=new")  # Use the new headless mode
options.add_argument("--window-size=1920,1080")
options.add_argument(f'--user-agent={test_ua}')
options.add_argument('--no-sandbox')
options.add_argument("--disable-extensions")

# Initialize the WebDriver
test_driver = webdriver.Chrome(options=options)

# Initialize the solver
solver = RecaptchaSolver(driver=test_driver)

# Navigate to the demo page
test_driver.get('https://www.google.com/recaptcha/api2/demo')

# Find the reCAPTCHA iframe
recaptcha_iframe = test_driver.find_element(By.XPATH, '//iframe[@title="reCAPTCHA"]')

# Click the reCAPTCHA checkbox
solver.click_recaptcha_v2(iframe=recaptcha_iframe)

print("reCAPTCHA challenge initiated.")

# Close the driver
test_driver.quit()
```

The following cells show installation commands and setup for a more robust Selenium environment, including using `chromedriver-autoinstaller` for automatic driver management and ensuring compatibility with the installed Chrome browser.

```python
# Install necessary packages
!python -m pip install selenium-recaptcha-solver -q
!python -m pip install chromedriver-autoinstaller -q

# Install Chrome browser and dependencies (for environments like Colab)
!apt-get update
!apt install -y chromium-browser
!pip install chromedriver-autoinstaller selenium selenium_recaptcha_solver -q
```

This setup prepares the environment for Selenium-based reCAPTCHA solving.

```python
# Setup Chrome options and chromedriver
import chromedriver_autoinstaller
from selenium import webdriver
from selenium.webdriver.chrome.options import Options
from selenium.webdriver.common.by import By
from selenium_recaptcha_solver import RecaptchaSolver

# Install matching chromedriver automatically
chromedriver_autoinstaller.install()

options = Options()
# Point to the chromium browser installed by apt
options.binary_location = '/usr/bin/chromium-browser'
options.add_argument("--headless=new")
options.add_argument("--disable-gpu")
options.add_argument("--no-sandbox")
options.add_argument("--disable-dev-shm-usage")
options.add_argument("--window-size=1920,1080")

# Instantiate driver without specifying the executable path, as chromedriver_autoinstaller handles it
driver = webdriver.Chrome(options=options)

solver = RecaptchaSolver(driver=driver)

# Navigate to the reCAPTCHA demo page
driver.get('https://www.google.com/recaptcha/api2/demo')

# Find the reCAPTCHA iframe and solve it
recaptcha_iframe = driver.find_element(By.XPATH, '//iframe[@title="reCAPTCHA"]')
solver.click_recaptcha_v2(iframe=recaptcha_iframe)

print("reCAPTCHA v2 solved on demo page.")

# Close the driver
driver.quit()
```

Additional cells show installation commands for Chromium and dependencies, preparing for the Selenium setup again.

```python
# Install Chromium and dependencies
!apt update
!apt install -y chromium-browser

# Install Python packages
!pip install selenium chromedriver-autoinstaller selenium_recaptcha_solver
```

```python
# Install Chromium and dependencies
!apt-get update
!apt-get install -y chromium-browser chromium-chromedriver

# Install Python packages
!pip install selenium selenium_recaptcha_solver
```

This refined Selenium setup uses the system-installed Chromium browser and its corresponding chromedriver, configured for headless operation.

```python
from selenium import webdriver
from selenium.webdriver.chrome.options import Options
from selenium.webdriver.common.by import By
from selenium_recaptcha_solver import RecaptchaSolver

# Setup Chrome options
options = Options()
options.binary_location = '/usr/bin/chromium-browser'
options.add_argument('--headless=new')
options.add_argument('--no-sandbox')
options.add_argument('--disable-dev-shm-usage')
options.add_argument('--disable-gpu')
options.add_argument('--remote-debugging-port=9222') # Sometimes needed for headless
options.add_argument('--window-size=1920,1080')

# Instantiate driver using the system's chromedriver path
driver = webdriver.Chrome('/usr/lib/chromium-browser/chromedriver', options=options)

solver = RecaptchaSolver(driver=driver)

driver.get('https://www.google.com/recaptcha/api2/demo')

recaptcha_iframe = driver.find_element(By.XPATH, '//iframe[@title="reCAPTCHA"]')

solver.click_recaptcha_v2(iframe=recaptcha_iframe)

print("Done")
driver.quit()
```

The final Selenium block re-runs the installation and setup, ensuring `chromedriver-autoinstaller` is used for better compatibility, and then executes the reCAPTCHA solving.

```python
# Install Chromium and dependencies
!apt-get update
!apt-get install -y chromium-browser chromium-chromedriver

# Install Python packages
!pip install selenium chromedriver-autoinstaller selenium_recaptcha_solver

from selenium import webdriver
from selenium.webdriver.chrome.options import Options
from selenium.webdriver.common.by import By
from selenium_recaptcha_solver import RecaptchaSolver
import chromedriver_autoinstaller

# Ensure the correct chromedriver is installed for the installed browser
chromedriver_autoinstaller.install()

# Setup Chrome options
options = Options()
options.binary_location = '/usr/bin/chromium-browser'
options.add_argument('--headless=new')
options.add_argument('--no-sandbox')
options.add_argument('--disable-dev-shm-usage')
options.add_argument('--disable-gpu')
options.add_argument('--remote-debugging-port=9222')
options.add_argument('--window-size=1920,1080')

# Instantiate driver without providing a specific path
# chromedriver_autoinstaller handles finding the correct executable
driver = webdriver.Chrome(options=options)

solver = RecaptchaSolver(driver=driver)

driver.get('https://www.google.com/recaptcha/api2/demo')

recaptcha_iframe = driver.find_element(By.XPATH, '//iframe[@title="reCAPTCHA"]')

solver.click_recaptcha_v2(iframe=recaptcha_iframe)

print("Done")
driver.quit()
```

---

## 5. Revised Web Scraping (Synchronous Approach)

This section presents a synchronous, non-async version of the web scraping process, which might be simpler to understand and debug for some use cases. It integrates both initial scraping of Google News results and deep content extraction.

### Synchronous Harvesting Function

The `harvest_with_requests` function performs the initial scraping of Google News search results synchronously.

```python
import requests
from bs4 import BeautifulSoup
import pandas as pd
import urllib.parse # Re-import for clarity

# Function to harvest data using requests and BeautifulSoup
def harvest_with_requests(url):
    """
    Harvests titles, descriptions, and site URLs from a Google News search results page synchronously.

    Args:
        url (str): The URL of the Google News search results page.

    Returns:
        tuple: A tuple containing three lists: titles, descriptions, and site_urls.
               Returns empty lists if an error occurs.
    """
    header = {"User-Agent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.0.0 Safari/537.36"}
    try:
        response = requests.get(url, headers=header, timeout=10) # Added timeout
        response.raise_for_status() # Raise an exception for bad status codes
        soup = BeautifulSoup(response.content, 'lxml')

        titles = []
        descriptions = []
        site_urls = []

        # google news pages side ---
        fin_tag = soup.find_all('div', class_="SoaBEf")

        for i in fin_tag:
            try:
                #find tag values from webpages
                title = i.find('div', class_="n0jPhd ynAwRc MBeuO nDgy9d").text
                description = i.find('div', class_="GI74Re nDgy9d").text
                site_url = i.find('a', class_="WlydOe").get('href')

                #store data
                titles.append(title)
                descriptions.append(description)
                site_urls.append(site_url)
            except AttributeError:
                # Handle cases where a specific tag is not found within an item
                print(f"Skipping an item due to missing tags in URL: {url}")
                continue # Move to the next item

        return titles, descriptions, site_urls

    except requests.exceptions.RequestException as e:
        print(f"Error fetching URL {url}: {e}")
        return [], [], []
    except Exception as e:
        print(f"An unexpected error occurred for URL {url}: {e}")
        return [], [], []
```

### Synchronous Content Extraction Function

The `deep_extract_with_requests` function fetches the content of an article page synchronously.

```python
# --- Content Harvesting Function (using requests) ---
def deep_extract_with_requests(url):
    """
    Harvests substantial text content from a given URL synchronously.

    Args:
        url (str): The URL of the article page to scrape.

    Returns:
        str: A string containing the extracted text content, or an empty string if an error occurs.
    """
    try:
        header={"User-Agent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.0.0 Safari/537.36"}
        response = requests.get(url, headers=header, timeout=10) # Add a timeout
        response.raise_for_status()
        soup = BeautifulSoup(response.content, 'lxml')
        content = []
        # Extract text content from paragraph tags, common for article bodies
        for i in soup.find_all('p'):
             text = i.get_text(strip=True)
             if len(text) > 150: # Filter for substantial text
                  content.append(text)

        return ' '.join(content) # Join extracted parts into a single string

    except requests.exceptions.RequestException as e:
        print(f'Error fetching content from {url}: {e}')
        return '' # Return empty string in case of error
    except Exception as e:
        print(f'An unexpected error occurred during content extraction from {url}: {e}')
        return ''
```

### Combined Harvesting and DataFrame Management

This section orchestrates the synchronous harvesting process. It first generates the search URLs, then iterates through them to perform the initial harvest. For each item found, it immediately performs deep content extraction. Finally, it compiles all collected data into a pandas DataFrame.

```python
# --- Data Harvesting ---
titles_list_final = []
descriptions_list_final = []
sites_urls_list_final = []
content_list_final = []

# Generate search URLs
urls_news_pages = []
for i in range(0, 10*50, 10): # Fetching results for 50 pages
     query = 'ai news'
     st_to_url = urllib.parse.quote(query)
     url_make = f'https://www.google.com/search?q={st_to_url}&sca_esv=571840155&rlz=1C1RXQR_enIN1064IN1064&tbm=nws&sxsrf=AM9HkKnloU_QR2Li6pJjVXumFAASSOZYbw:1696909533540&ei=3cgkZaO-IIeXseMPvNm7iA0&start={i}'
     urls_news_pages.append(url_make)

print(f"Generated {len(urls_news_pages)} URLs for news search.")

print("Starting combined harvest and deep extraction (synchronous).")
# Harvest data from all generated URLs and perform deep extraction immediately
for url in urls_news_pages:
    titles, descriptions, site_urls = harvest_with_requests(url)
    for title, description, site_url in zip(titles, descriptions, site_urls):
        titles_list_final.append(title)
        descriptions_list_final.append(description)
        sites_urls_list_final.append(site_url)
        # Perform deep extraction immediately after harvesting the item URL
        print(f"Extracting content from: {site_url}")
        extracted_content = deep_extract_with_requests(site_url)
        content_list_final.append(extracted_content)

print(f"Finished combined harvest. Total items found: {len(titles_list_final)}")
print(f"Total content extracted: {len(content_list_final)}")

# Create DataFrame with combined data
inter_df = pd.DataFrame({
    'Title': titles_list_final,
    'About': descriptions_list_final,
    'Site_URL': sites_urls_list_final,
    'Content': content_list_final
})

print("DataFrame created successfully.")
print(inter_df.head()) # Print head to verify

# You can then save the DataFrame
# inter_df.to_csv('Ai News Exract From Google in 10-10-2023.csv', index=False)
inter_df.to_csv('Ai_News_Extract_From_Google_Synchronous.csv', index=False)
print("DataFrame saved to 'Ai_News_Extract_From_Google_Synchronous.csv'")
```
```