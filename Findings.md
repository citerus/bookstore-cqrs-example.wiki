Here are some findings from the upgrade initiative, in order of appearance 🙂

## 2017-12-29
### Does not compile using Java 9
Does not compile per default using Java 9. This seems to be caused JAXB files not being present in the java.se module but rather in the java.ee module, which is not loaded by default: https://stackoverflow.com/questions/43574426/how-to-resolve-java-lang-noclassdeffounderror-javax-xml-bind-jaxbexception-in-j

Solutions for now: use Java 1.8.

## 2018-02-20
### Modules
* [Order Service Context](https://github.com/citerus/bookstore-cqrs-example/tree/master/order-context-parent):8070 the main CQRS demo context for order management.
  * Eventbus contract
  * Order Application
  * Order Command
  * Order Query
  * Publisher Contract Command
  * Sagas
* [Product Catalog Context](https://github.com/citerus/bookstore-cqrs-example/tree/master/product-catalog-context):8090 product catalog, simple CRUD service to hold a list of products (books). Initiated on startup with [TestProductDataImporter](https://github.com/citerus/bookstore-cqrs-example/blob/master/product-catalog-context/src/test/java/se/citerus/cqrs/bookstore/productcatalog/resource/ProductResourceTest.java) and [test-products.json](https://github.com/citerus/bookstore-cqrs-example/blob/master/product-catalog-context/src/test/resources/test-products.json)
* [Shopping Service Context](https://github.com/citerus/bookstore-cqrs-example/tree/master/shopping-context):8080 maintains a memory persistent carts for the client, mapped using a cart identifier stored as a cookie wit the client.