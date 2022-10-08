# Code Explanation

Request (`APIService`) ---Success--> Handle (`DataCrawler.updateDataWhenSuccess()`) -> Request (`APIService`)

Request (`APIService`) ---Error--> Handle (`DataCrawler.getDataError()`)

## Structure

- APIService
- ItemModel
- GetData