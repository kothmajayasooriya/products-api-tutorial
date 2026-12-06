Modularity: I split the storage away from the business logic, because ProductService (src/main/java/org/example/ProductService.java) only uses the ProductRepository interface and does not keep its own list of products.

Testability: I can now test ProductService by giving it a fake repository with new ProductService(fakeRepository), which I couldn't do before because the service created its own ArrayList inside itself.

Swap test: if I moved to a database, I would only write one new class that implements ProductRepository, and ProductService and ProductController would stay exactly the same because they only know about the interface.