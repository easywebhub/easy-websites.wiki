EasyWebHub Category is a Metalsmith plugin to define a category hierarchy for websites.
Essential features of this plugin is:
  + Multi-level category,  code syntax  ````category.sub-cate-1.sub-cate-2```
  + Define the category of page in MD file using ```category``` property, e.g ```"category" : "news.technical-news"``` 
  + Handlebar variable to define value of category, e.g  ```{{category.name-cate.name-sub-cate-1}}``` 
  + MD file contains specific data for each category. And corresponding HTML file uses Handlebar Category variable to show list items. e.g  ```technical-news.md``` and ```technical-news.html``` to list of pages those belong the ```news.technical-news``` category
  + Paging for each defined category, access using a Handlebar variable
 