## Knowledge Base

- [Knowledge Base](#knowledge-base)
  - [Catch that API call](#catch-that-api-call)
  - [Delegation Pattern](#delegation-pattern)

### Catch that API call

:warning: Make sure you check robots.txt, the license page,... to not be violent with any rules.

The demonstration is from [this repo](https://github.com/comphilano/ds_final/blob/main/Slide.pdf) (Crawl data section).

Here I demonstrate how to catch Shopee API, you could use the same technique for every other site:

![](https://github.com/Al3927/Delegation-Pattern-In-Python-To-Crawl-Data-With-API/blob/main/img/catch-that-API-call/Slide_ds_final%209.png)
![](https://github.com/Al3927/Delegation-Pattern-In-Python-To-Crawl-Data-With-API/blob/main/img/catch-that-API-call/Slide_ds_final%2010.png) 
![](https://github.com/Al3927/Delegation-Pattern-In-Python-To-Crawl-Data-With-API/blob/main/img/catch-that-API-call/Slide_ds_final%2011.png) 
![](https://github.com/Al3927/Delegation-Pattern-In-Python-To-Crawl-Data-With-API/blob/main/img/catch-that-API-call/Slide_ds_final%2012.png) 
![](https://github.com/Al3927/Delegation-Pattern-In-Python-To-Crawl-Data-With-API/blob/main/img/catch-that-API-call/Slide_ds_final%2013.png) 
![](https://github.com/Al3927/Delegation-Pattern-In-Python-To-Crawl-Data-With-API/blob/main/img/catch-that-API-call/Slide_ds_final%2014.png) 
![](https://github.com/Al3927/Delegation-Pattern-In-Python-To-Crawl-Data-With-API/blob/main/img/catch-that-API-call/Slide_ds_final%2015.png) 
![](https://github.com/Al3927/Delegation-Pattern-In-Python-To-Crawl-Data-With-API/blob/main/img/catch-that-API-call/Slide_ds_final%2016.png) 
![](https://github.com/Al3927/Delegation-Pattern-In-Python-To-Crawl-Data-With-API/blob/main/img/catch-that-API-call/Slide_ds_final%2017.png) 
![](https://github.com/Al3927/Delegation-Pattern-In-Python-To-Crawl-Data-With-API/blob/main/img/catch-that-API-call/Slide_ds_final%2018.png)
![](https://github.com/Al3927/Delegation-Pattern-In-Python-To-Crawl-Data-With-API/blob/main/img/catch-that-API-call/Slide_ds_final%2019.png) 
![](https://github.com/Al3927/Delegation-Pattern-In-Python-To-Crawl-Data-With-API/blob/main/img/catch-that-API-call/Slide_ds_final%2020.png)

### Delegation Pattern

After we know how to make an API request to Shopee (or Artstation, 🔥Tinder,...), we could build the class named `APIService` to make the request. We want the class automatically handle the data after it has been received from the request, even success or not. The problem is where we handle the data and where we make the request should not be in the same class, and the same file. The Delegation pattern is the answer! It helps the code be clear. So the pipeline is:

Request (`APIService`) ---Success--> Handle (`DataCrawler.updateDataWhenSuccess()`) -> Request (`APIService`)

Request (`APIService`) ---Error--> Handle (`DataCrawler.getDataError()`)
