### **1. Singleton Design Pattern**

#### **How It Works**
The Singleton design pattern ensures that a class has only one instance and provides a global point of access to that instance. In Spring, this is implemented by default for beans (`@Service`, `@Component`, etc.).

#### **When to Use It**
- When only one instance of a class should exist in the application.
- For stateless, reusable services such as `ProductService` and `RestTemplate`.

#### **Why to Use It**
- Ensures resource efficiency by creating only one instance.
- Simplifies dependency injection and management of shared resources.

#### **Other Approaches**
- Manual Singleton implementation with private constructors and static factory methods.
- Using enums for Singleton in Java.

#### **Intent Behind the Concept**
To control object creation and avoid unnecessary instances of classes that represent shared or stateless functionalities.

#### **Example**
In the given code, `ProductService` is annotated with `@Service`, making it a Singleton:
```java
@Service
public class ProductService {
    @Autowired
    private RestTemplate restTemplate;
}
```

---

### **2. Factory Design Pattern**

#### **How It Works**
The Factory design pattern provides a way to create objects without specifying the exact class of the object that will be created. Spring uses factories internally to create beans.

#### **When to Use It**
- When object creation involves complex logic or configurations.
- When you need to encapsulate the instantiation logic of objects.

#### **Why to Use It**
- Simplifies object creation.
- Decouples the creation process from the use of the object.

#### **Other Approaches**
- Manual instantiation using constructors, which increases coupling.

#### **Intent Behind the Concept**
To delegate object creation to a dedicated factory, promoting modularity and reusability.

#### **Example**
Spring’s factory for creating `RestTemplate`:
```java
@Bean
public RestTemplate restTemplate() {
    return new RestTemplate();
}
```

---

### **3. Builder Design Pattern**

#### **How It Works**
The Builder pattern constructs complex objects step-by-step, allowing for detailed customization. Each step sets a property, and the final build method returns the fully constructed object.

#### **When to Use It**
- When objects have many optional properties.
- When constructing objects requires several steps or configurations.

#### **Why to Use It**
- Improves code readability.
- Avoids constructor overloading.

#### **Other Approaches**
- Direct constructor calls with all required properties.
- Setter methods for properties, which may lead to inconsistent states.

#### **Intent Behind the Concept**
To create complex objects incrementally and clearly.

#### **Example**
Constructing `ProductResponseDTO` in `convertToDTO`:
```java
private ProductResponseDTO convertToDTO(Product product) {
    ProductResponseDTO dto = new ProductResponseDTO();
    dto.setId(product.getId());
    dto.setTitle(product.getTitle());
    // Additional setters...
    return dto;
}
```

---

### **4. Template Method Design Pattern**

#### **How It Works**
Defines the skeleton of an algorithm in a method, deferring some steps to subclasses or frameworks. Spring uses this extensively in its annotations.

#### **When to Use It**
- When a series of steps need to be performed in a specific order, with some customizable parts.
- When you want to enforce a structure but allow flexibility for certain steps.

#### **Why to Use It**
- Promotes code reuse.
- Ensures a consistent process flow.

#### **Other Approaches**
- Writing the entire algorithm within the class, leading to duplicated code.

#### **Intent Behind the Concept**
To standardize algorithms while allowing extensions for specific behaviors.

#### **Example**
Spring’s `@Repository` automates common database operations:
```java
List<Product> products = productRepository.findByTitleContainingIgnoreCaseOrDescriptionContainingIgnoreCase(query, query);
```

---

### **5. Data Access Object (DAO) Pattern**

#### **How It Works**
The DAO pattern abstracts data persistence operations by separating database interactions from business logic.

#### **When to Use It**
- When working with relational databases or any persistent storage.
- To decouple the persistence layer from the service layer.

#### **Why to Use It**
- Promotes separation of concerns.
- Simplifies unit testing by mocking DAOs.

#### **Other Approaches**
- Directly embedding SQL queries in the service layer (not recommended).

#### **Intent Behind the Concept**
To encapsulate data access logic, making it reusable and easy to maintain.

#### **Example**
The `ProductRepository` interface in the code:
```java
public interface ProductRepository extends JpaRepository<Product, Long> {
    List<Product> findByTitleContainingIgnoreCaseOrDescriptionContainingIgnoreCase(String title, String description);
}
```

---

### **6. Adapter Design Pattern**

#### **How It Works**
The Adapter converts the interface of a class into another interface expected by clients. Here, the external API response is adapted into Java objects.

#### **When to Use It**
- When integrating with third-party libraries or APIs.
- When the external interface does not match your application's needs.

#### **Why to Use It**
- Bridges compatibility issues between two systems.
- Decouples external systems from your application.

#### **Other Approaches**
- Writing custom parsers for each integration.

#### **Intent Behind the Concept**
To act as a bridge between incompatible interfaces.

#### **Example**
Using `ObjectMapper` to adapt API responses:
```java
List<Product> products = mapper.convertValue(productsNode,
        mapper.getTypeFactory().constructCollectionType(List.class, Product.class));
```

---

### **7. Decorator Design Pattern**

#### **How It Works**
The Decorator adds behavior or responsibilities to an object dynamically without altering its structure. In this code, logging enhances methods without changing the core functionality.

#### **When to Use It**
- To add functionality to objects at runtime.
- When extending a class is impractical.

#### **Why to Use It**
- Promotes open-closed principle (open for extension, closed for modification).
- Improves modularity.

#### **Other Approaches**
- Subclassing, which may lead to class explosion.

#### **Intent Behind the Concept**
To dynamically add responsibilities to objects.

#### **Example**
Using `Logger` to decorate methods:
```java
logger.info("Fetching data from external API...");
```

---

### **8. Strategy Design Pattern**

#### **How It Works**
The Strategy pattern defines a family of algorithms and allows them to be selected at runtime. In exception handling, different strategies are used based on the exception type.

#### **When to Use It**
- When multiple algorithms can solve a problem.
- When you want to select the behavior dynamically.

#### **Why to Use It**
- Promotes flexibility.
- Simplifies code by encapsulating behaviors.

#### **Other Approaches**
- Using conditional logic (if-else, switch statements).

#### **Intent Behind the Concept**
To allow the selection of an algorithm at runtime.

#### **Example**
Different exception handling strategies:
```java
catch (JsonProcessingException e) {
    logger.error("Error parsing JSON response: {}", e.getMessage(), e);
} catch (Exception e) {
    logger.error("Unexpected error occurred: {}", e.getMessage(), e);
}
```

---

### **9. Composite Design Pattern**

#### **How It Works**
The Composite pattern organizes objects into tree-like structures to represent part-whole hierarchies. Complex entities like `Product` aggregate child entities like `Dimensions` and `Reviews`.

#### **When to Use It**
- To represent hierarchical data structures.
- When components and composites should be treated uniformly.

#### **Why to Use It**
- Simplifies code for hierarchical structures.
- Promotes flexibility and scalability.

#### **Other Approaches**
- Using flat structures, which lack hierarchical clarity.

#### **Intent Behind the Concept**
To treat individual objects and compositions uniformly.

#### **Example**
The `Product` entity and its related entities:
```java
public class Product {
    private Dimensions dimensions;
    private List<Review> reviews;
}
```

---

### **10. Proxy Design Pattern**

#### **How It Works**
The Proxy pattern provides a surrogate or placeholder for another object. Spring uses proxies for dependency injection, AOP, and lazy initialization.

#### **When to Use It**
- To control access to objects.
- To add functionalities like logging or caching.

#### **Why to Use It**
- Enables lightweight object representations.
- Enhances extensibility without modifying the actual object.

#### **Other Approaches**
- Directly using the objects, which limits flexibility.

#### **Intent Behind the Concept**
To control access and add extra functionality to objects.

#### **Example**
Spring’s proxy for `ProductRepository`:
```java
@Autowired
private ProductRepository productRepository;
```