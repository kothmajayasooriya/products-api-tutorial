```mermaid
classDiagram
    class Product {
        <<abstract>>
        -Long id
        -String name
        -double price
        +getSummary()* String
        +getId() Long
        +getName() String
        +getPrice() double
    }
    class Discountable {
        <<interface>>
        +applyDiscount(double rate) void
        +getDiscountedPrice() double
    }
    class DigitalProduct {
        -String downloadUrl
        -double fileSizeMB
        -double discountedPrice
        +getSummary() String
        +applyDiscount(double rate) void
    }
    class PhysicalProduct {
        -double weightKg
        -String dimensions
        -double discountedPrice
        +getSummary() String
        +applyDiscount(double rate) void
    }
    class ProductController {
        -ProductService productService
        +getAllProducts() List~Product~
    }
    class ProductService {
        -ProductRepository repository
        +getProductById(Long id) Optional~Product~
    }
    class ProductRepository {
        <<interface>>
        +findAll() List~Product~
        +findById(Long id) Optional~Product~
        +save(Product product) Product
        +delete(Long id) void
    }
    class InMemoryProductRepository {
        -Map~Long, Product~ store
        -Long nextId
    }
    Product <|-- DigitalProduct
    Product <|-- PhysicalProduct
    Discountable <|.. DigitalProduct
    Discountable <|.. PhysicalProduct
    ProductRepository <|.. InMemoryProductRepository
    ProductController ..> ProductService
    ProductService ..> ProductRepository
```