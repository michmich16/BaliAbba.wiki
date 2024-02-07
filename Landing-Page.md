## createLoadingScreen
Dependencies: create domelement for graphics and texts

## fetchProductData
Dependencies: API url
fetch product data from database (https://dummyjson.com/products), format to readable format and send data to receivedProductData.

## fetchCategoryData
Dependencies: API url
fetch categories from database (https://dummyjson.com/products/categories), format to readable format and send data to receivedCategoryData.

## receivedCategoryData
Dependencies: data
check the received data from database. If error format, send to errorSystem.

## receivedProductData
Dependencies: data
check the received data from database. If error format, send to errorSystem.

## loadingCheck
Dependencies: keep loading page on screen until the fetched data formatted successfully.
if not, redirect to error page.

## errorSystem
Dependencies: display error from console.log on error page.

## 

