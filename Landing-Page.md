## createLoadingScreen
create domelement loading graphics while fetching data.

## removeLoadingScreen
Dependencies: data
if data is as expected remove dom elements
if not as expected then errorSystem

## fetchProductData
Dependencies: API url.
fetch product data from database (https://dummyjson.com/products), format to readable format and send data to receivedProductData.

## fetchCategoryData
Dependencies: API url.
fetch categories from database (https://dummyjson.com/products/categories), format to readable format and send data to receivedCategoryData.

## receivedCategoryData
Dependencies: data.
check the received data from database. If error format, send to errorSystem.

## receivedProductData
Dependencies: data.
check the received data from database. If error format, send to errorSystem.

## errorSystem
display error from console.log on error page.

## createCategoryMenu
Dependencies: data.


