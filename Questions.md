# TCS .NET Developer Interview Preparation

## Resume-based Questions and Model Answers -- Hema Sankari C

**Candidate profile:** B.E. Electronics and Communication Engineering
(2025); .NET Developer Intern at JSDevBrains Digital Pvt.
Ltd. (March--October 2026).

**Resume technologies:** C#, ASP.NET Core MVC, Razor Pages, Web API,
WPF, Windows Forms, .NET MAUI, SQL Server, Entity Framework Core,
ADO.NET, ASP.NET Core Identity, OAuth, SMTP, Azure, Git/GitHub, Swagger,
Postman, MVC, MVVM and Three-Tier Architecture.

**Projects listed in the resume:** 1. Mentor Booking Platform -- ASP.NET
Core MVC, EF Core, Identity, Google/Facebook OAuth, SQL Server and SMTP.
2. Supermarket Billing System -- Windows Forms, C#, SQL Server, ADO.NET
and Entity Framework.

> **Important preparation note:** These are sample answers based on the
> resume and standard .NET interview knowledge. Hema should adjust
> implementation details to match the code she actually wrote. Do not
> claim a feature, tool, design pattern, Azure deployment or testing
> method unless she personally used it and can explain it.

------------------------------------------------------------------------

## Contents

1.  Self-introduction
2.  C# and OOP
3.  C# coding questions
4.  .NET and ASP.NET Core
5.  MVC, Razor Pages and Web API
6.  SQL Server
7.  Entity Framework Core and ADO.NET
8.  Mentor Booking Platform -- project questions
9.  Supermarket Billing System -- project questions
10. Internship and teamwork
11. Architecture, SOLID and testing
12. Azure and deployment
13. HR questions
14. Final revision checklist

------------------------------------------------------------------------

# 1. Self-introduction

### 1. Tell me about yourself.

**Sample answer:**

Good morning, and thank you for this opportunity. My name is Hema
Sankari. I completed my B.E. in Electronics and Communication
Engineering in 2025. I developed an interest in software development and
focused on Microsoft .NET technologies.

I completed a .NET Developer internship at JSDevBrains Digital from
March to October 2026. During this internship, I worked with C#, ASP.NET
Core, WPF, Windows Forms, .NET MAUI and SQL Server. I gained practical
experience in understanding requirements, designing database tables,
developing APIs and user interfaces, testing with Swagger and Postman,
and fixing issues raised during reviews.

I worked on projects including a Mentor Booking Platform using ASP.NET
Core MVC and Entity Framework Core, and a Supermarket Billing System
using Windows Forms and SQL Server. I enjoy learning new technologies,
solving problems and working with a team. I am looking for an
opportunity to contribute as a .NET developer and continue improving my
skills.

### 2. Why did you choose software development after Electronics and Communication Engineering?

**Sample answer:** During my engineering studies, I developed an
interest in programming and problem-solving. I explored software
development and found that I enjoyed building applications and seeing
how code solves practical problems. I then focused on C# and .NET,
completed practical projects and gained internship experience. My ECE
background also helped me develop analytical and troubleshooting skills.

### 3. Why do you want to join TCS?

**Sample answer:** TCS works with clients across industries and provides
opportunities to work on large-scale technology projects. I would like
to learn from experienced teams, strengthen my software engineering
practices and contribute to customer-focused solutions. I am also
interested in the opportunity to build a long-term career while learning
new technologies.

### 4. Why should we hire you?

**Sample answer:** I have a foundation in C# and .NET and practical
exposure to web, desktop and database development. During my internship,
I worked through features from understanding requirements to
implementation and testing. I am willing to learn, accept feedback and
take responsibility for my work. I would bring a positive attitude and a
strong interest in developing reliable software.

### 5. What are your strengths?

**Sample answer:** My strengths are problem-solving, willingness to
learn, patience while debugging and taking feedback positively. I try to
understand a requirement before coding and test my work before handing
it over.

### 6. What is one weakness you are improving?

**Sample answer:** Earlier, I sometimes spent too much time trying to
solve an issue independently. I am improving by time-boxing my
investigation, checking documentation and asking a teammate or mentor
for guidance when appropriate.

### 7. Where do you see yourself in five years?

**Sample answer:** I would like to become a dependable software
developer with strong technical and problem-solving skills. I hope to
take ownership of modules, contribute to design discussions and support
junior team members as I gain experience.

------------------------------------------------------------------------

# 2. C# and OOP

### 8. What is C#?

**Answer:** C# is a modern, strongly typed, object-oriented programming
language from Microsoft. It runs on the .NET runtime and is used to
build web, desktop, cloud, mobile and service applications. It supports
features such as classes, interfaces, generics, LINQ, exception
handling, asynchronous programming and garbage collection.

### 9. What are the four pillars of OOP?

**Answer:** - **Encapsulation:** Bundling data and methods together and
controlling access to internal state. - **Abstraction:** Exposing
essential behavior while hiding implementation details. -
**Inheritance:** Creating a class based on another class to reuse or
extend behavior. - **Polymorphism:** Allowing the same contract or
method call to produce different behavior depending on the
implementation.

### 10. What is the difference between an abstract class and an interface?

**Answer:** An abstract class can contain abstract and implemented
members, fields, constructors and access modifiers. A class can inherit
from only one class. An interface defines a contract that types
implement; a class or struct can implement multiple interfaces. Use an
interface when unrelated types need to share a capability; use an
abstract class when related types share common state or implementation.

### 11. What is method overloading?

**Answer:** Overloading means defining multiple methods with the same
name but different parameter lists in the same type. The compiler
selects the matching overload based on the arguments. Changing only the
return type does not create a valid overload.

### 12. What is method overriding?

**Answer:** Overriding lets a derived class provide a new implementation
of an inherited `virtual` or `abstract` method. The derived method uses
the `override` keyword, and runtime polymorphism selects the
implementation based on the actual object type.

### 13. What is the difference between value types and reference types?

**Answer:** Value-type variables contain their value directly. Examples
include `int`, `bool`, `double`, `struct` and `enum`. Reference-type
variables hold a reference to an object. Examples include classes,
arrays, strings and delegates. Assignment and parameter passing behave
differently for the two categories, although exact copying behavior
depends on the type and context.

### 14. What are boxing and unboxing?

**Answer:** Boxing converts a value type to `object` or an implemented
interface type, creating an object representation. Unboxing explicitly
extracts the value type from that boxed object. Boxing and unboxing can
add overhead, so generics are often preferable for strongly typed
collections.

### 15. Explain `const`, `readonly` and `static`.

**Answer:** - `const` is a compile-time constant and must be assigned at
declaration. - `readonly` can be assigned at declaration or in an
instance constructor; its value cannot be reassigned afterward. -
`static` means a member belongs to the type rather than to an individual
instance. A static field is shared by instances of that type.

### 16. What is the difference between `string` and `StringBuilder`?

**Answer:** `string` is immutable: operations that appear to change it
create another string. `StringBuilder` is mutable and is useful when
repeatedly building or modifying text, especially inside loops. For a
small number of concatenations, ordinary string concatenation is usually
clear and adequate.

### 17. What is the difference between `IEnumerable` and `IQueryable`?

**Answer:** `IEnumerable<T>` represents a sequence that can be iterated
in application code. LINQ operations over it generally execute in .NET
once enumerated. `IQueryable<T>` represents a query with an expression
tree and a provider; EF Core can translate supported expressions into
SQL and execute them in the database. Not every .NET method can be
translated by a provider.

### 18. What is the difference between an array and a List?

**Answer:** An array has a fixed length after creation. `List<T>` is a
resizable collection with methods such as `Add`, `Remove` and `Find`.
Arrays are useful when the size is fixed; lists are convenient when the
number of elements changes.

### 19. What are generics?

**Answer:** Generics allow classes, methods and interfaces to work with
a type parameter while retaining compile-time type safety. Examples
include `List<T>`, `Dictionary<TKey,TValue>` and `Task<T>`. They reduce
casting and can avoid boxing for value types.

### 20. What is a Dictionary?

**Answer:** `Dictionary<TKey,TValue>` stores key-value pairs and
provides efficient average lookup by key. Keys must be unique. It is
useful when an application needs to retrieve a value using a unique
identifier, such as finding a student by student ID.

### 21. What are delegates?

**Answer:** A delegate is a type-safe reference to a method with a
particular signature. It allows methods to be passed as parameters or
stored for later invocation. `Action`, `Func` and `Predicate` are common
built-in generic delegates.

### 22. What are events?

**Answer:** Events provide a publisher-subscriber mechanism built on
delegates. A publisher raises an event when something happens, and
subscribers that have registered handlers respond. Events are commonly
used for UI notifications and decoupled communication.

### 23. What is a lambda expression?

**Answer:** A lambda expression is a concise way to write an anonymous
function. For example, `numbers.Where(n => n > 10)` uses a lambda to
select numbers greater than ten.

### 24. What is LINQ?

**Answer:** Language Integrated Query (LINQ) provides a consistent way
to query collections and data sources using C# syntax or method calls.
Common operators include `Where`, `Select`, `OrderBy`, `GroupBy`,
`Join`, `FirstOrDefault` and `Any`.

### 25. Difference between `FirstOrDefault()` and `SingleOrDefault()`?

**Answer:** `FirstOrDefault()` returns the first matching item or the
default value if there is no match. `SingleOrDefault()` returns the only
matching item or the default value if there is no match, but throws an
exception if more than one item matches. Use `SingleOrDefault` when
uniqueness is an expected rule.

### 26. What is exception handling?

**Answer:** Exception handling manages runtime errors using `try`,
`catch` and `finally`. Code that may fail is placed in `try`; matching
exceptions can be handled in `catch`; `finally` runs whether an
exception occurs or not and is often used for cleanup. `using` is
preferred for many disposable resources.

### 27. Difference between `throw` and `throw ex`?

**Answer:** Inside a catch block, `throw;` rethrows the current
exception while preserving its original stack trace. `throw ex;` throws
it again from the current location and resets the stack trace
information, making debugging harder. Prefer `throw;` when rethrowing.

### 28. What are `async` and `await`?

**Answer:** `async` allows a method to use `await`. `await`
asynchronously waits for a Task to complete without blocking the current
thread while the operation is pending. It is useful for I/O operations
such as database calls and HTTP requests. It does not automatically make
CPU-bound work faster.

### 29. Difference between Task and Thread?

**Answer:** A `Thread` represents an operating-system execution thread.
A `Task` represents an asynchronous operation or unit of work and is
commonly scheduled using the .NET task scheduler and thread pool.
Developers generally use Task-based APIs rather than manually creating
threads for ordinary application work.

------------------------------------------------------------------------

# 3. C# coding questions

The following are short practice solutions. Hema should be able to
explain the logic and test edge cases.

### 30. Reverse a string without using `Reverse()`.

``` csharp
string input = "hello";
char[] chars = input.ToCharArray();

int left = 0, right = chars.Length - 1;
while (left < right)
{
    (chars[left], chars[right]) = (chars[right], chars[left]);
    left++;
    right--;
}

string result = new string(chars);
Console.WriteLine(result); // olleh
```

**Explanation:** Convert the string to a character array and swap
characters from both ends until the pointers meet. This reverses UTF-16
code units; full Unicode text-element reversal needs additional care.

### 31. Find duplicate numbers in an array.

``` csharp
int[] numbers = { 1, 2, 3, 2, 4, 1, 5 };

var duplicates = numbers
    .GroupBy(n => n)
    .Where(g => g.Count() > 1)
    .Select(g => g.Key);

foreach (int number in duplicates)
    Console.WriteLine(number);
```

**Explanation:** Group equal values, retain groups with more than one
item, and select their keys.

### 32. Find the second-largest distinct number.

``` csharp
int[] numbers = { 10, 40, 20, 40, 30 };

var secondLargest = numbers
    .Distinct()
    .OrderByDescending(n => n)
    .Skip(1)
    .FirstOrDefault();

Console.WriteLine(secondLargest); // 30
```

**Explanation:** Remove duplicates, sort descending, skip the largest
and take the next. In production code, check that at least two distinct
values exist rather than relying on the default value.

### 33. Count the frequency of each character.

``` csharp
string input = "programming";

var counts = input
    .GroupBy(c => c)
    .Select(g => new { Character = g.Key, Count = g.Count() });

foreach (var item in counts)
    Console.WriteLine($"{item.Character}: {item.Count}");
```

**Explanation:** Group the characters and count each group. Decide
whether spaces and letter case should be included based on the
requirement.

### 34. Find duplicate characters in a string.

``` csharp
string input = "programming";

var duplicates = input
    .GroupBy(c => c)
    .Where(g => g.Count() > 1)
    .Select(g => g.Key);

foreach (char c in duplicates)
    Console.WriteLine(c);
```

### 35. Check whether a string is a palindrome.

``` csharp
string input = "level";
string value = input.ToLowerInvariant();

bool isPalindrome = true;
for (int i = 0, j = value.Length - 1; i < j; i++, j--)
{
    if (value[i] != value[j])
    {
        isPalindrome = false;
        break;
    }
}

Console.WriteLine(isPalindrome);
```

**Explanation:** Compare characters from the beginning and end, moving
inward. If punctuation and spaces should be ignored, normalize the input
first.

### 36. Sort an array without built-in sorting.

``` csharp
int[] numbers = { 5, 2, 8, 1, 3 };

for (int i = 0; i < numbers.Length - 1; i++)
{
    for (int j = 0; j < numbers.Length - 1 - i; j++)
    {
        if (numbers[j] > numbers[j + 1])
        {
            (numbers[j], numbers[j + 1]) =
                (numbers[j + 1], numbers[j]);
        }
    }
}

Console.WriteLine(string.Join(", ", numbers));
```

**Explanation:** This is bubble sort. Its time complexity is O(n²), so
it is suitable for demonstrating logic, not usually for large production
datasets.

### 37. Find even and odd numbers using LINQ.

``` csharp
int[] numbers = { 1, 2, 3, 4, 5, 6 };

var even = numbers.Where(n => n % 2 == 0);
var odd  = numbers.Where(n => n % 2 != 0);
```

### 38. Find employees earning more than 30,000 using LINQ.

``` csharp
var highSalaryEmployees = employees
    .Where(e => e.Salary > 30000)
    .ToList();
```

**Explanation:** `Where` filters the employee sequence. The `employees`
collection and `Salary` property must be defined in the application.

### 39. Find the highest salary.

``` csharp
decimal highestSalary = employees.Max(e => e.Salary);
```

**Explanation:** `Max` returns the maximum salary. Handle an empty
collection before calling it.

------------------------------------------------------------------------

# 4. .NET and ASP.NET Core

### 40. What is .NET?

**Answer:** .NET is Microsoft's developer platform for building
applications. It includes a runtime, libraries, SDK and tools. Modern
.NET supports web, desktop, cloud, mobile and other application types
across multiple operating systems.

### 41. Difference between .NET Framework and modern .NET?

**Answer:** .NET Framework is the older Windows-focused implementation,
commonly used for existing enterprise applications. Modern .NET is
cross-platform, actively developed and supports current application
workloads. The exact capabilities depend on the target .NET version.

### 42. Explain the .NET application execution process.

**Answer:** C# source code is compiled into Intermediate Language (IL)
and metadata. The .NET runtime loads the assemblies, verifies and
manages execution, and the JIT compiler converts methods to native
machine code when needed. The runtime also provides services such as
garbage collection and exception handling.

### 43. What is CLR?

**Answer:** The Common Language Runtime is the execution environment for
.NET applications. It manages code execution, memory, garbage
collection, exceptions, threading and other runtime services.

### 44. What are CTS and CLS?

**Answer:** CTS (Common Type System) defines how types are declared and
used in .NET so different .NET languages can work together. CLS (Common
Language Specification) is a set of rules that language features follow
to improve cross-language interoperability.

### 45. What is middleware?

**Answer:** Middleware is software assembled into the ASP.NET Core HTTP
request pipeline. Each component can inspect or modify a request and
response, call the next component, or short-circuit the pipeline.
Examples include routing, authentication, authorization and exception
handling middleware.

### 46. Explain the request pipeline.

**Answer:** A request enters the configured middleware pipeline in
order. Middleware can perform work before and after the next component.
Routing identifies an endpoint; authentication establishes the user
identity; authorization checks access; the selected endpoint executes
and produces a response. The exact order is important, especially for
routing, authentication and authorization.

### 47. What is Dependency Injection?

**Answer:** Dependency Injection (DI) supplies a class with the services
it needs instead of having the class create those dependencies itself.
ASP.NET Core includes a built-in DI container. DI improves testability,
loose coupling and maintainability.

### 48. Explain Transient, Scoped and Singleton lifetimes.

**Answer:** - **Transient:** A new instance is created each time the
service is requested. - **Scoped:** One instance is created per scope;
in a typical web request, that means one instance per request. -
**Singleton:** One instance is shared for the lifetime of the
application. A singleton should not directly depend on a scoped service
because that can cause lifetime and state problems.

### 49. How do you register and inject a service?

**Answer:**

``` csharp
builder.Services.AddScoped<IStudentService, StudentService>();
```

Then inject the interface through a constructor:

``` csharp
public class StudentsController : Controller
{
    private readonly IStudentService _service;

    public StudentsController(IStudentService service)
    {
        _service = service;
    }
}
```

The interface and implementation must be defined in the project.

### 50. What is Program.cs?

**Answer:** In a modern ASP.NET Core application, `Program.cs` is the
entry point where the application host is created, services are
registered and the HTTP request pipeline is configured. Older ASP.NET
Core templates also used a separate `Startup` class.

### 51. What is appsettings.json?

**Answer:** It is a configuration file commonly used for application
settings such as logging levels and connection strings.
Environment-specific files and environment variables can override
settings. Secrets should not be committed to source control.

### 52. Difference between authentication and authorization?

**Answer:** Authentication establishes who the user is. Authorization
determines whether that authenticated user is allowed to perform a
particular action or access a resource.

### 53. What is ASP.NET Core Identity?

**Answer:** ASP.NET Core Identity provides user and role management
features such as registration, password hashing, login, roles, claims,
tokens and account management. It can be integrated with external login
providers.

### 54. What is routing?

**Answer:** Routing maps an incoming URL and HTTP method to an endpoint,
such as a controller action or Razor Page. ASP.NET Core supports
conventional and attribute routing.

### 55. What is the difference between IConfiguration and IOptions?

**Answer:** `IConfiguration` provides access to configuration values by
key. The options pattern binds related configuration sections to
strongly typed classes and injects them using `IOptions<T>`,
`IOptionsSnapshot<T>` or `IOptionsMonitor<T>` depending on the required
lifetime and reload behavior.

### 56. What is the Repository Pattern?

**Answer:** The Repository Pattern places data-access operations behind
an abstraction, separating business code from persistence details. It
can be useful when it provides a meaningful boundary, but EF Core's
`DbContext` already provides repository- and unit-of-work-like behavior.
Avoid adding unnecessary abstraction.

------------------------------------------------------------------------

# 5. MVC, Razor Pages and Web API

### 57. Explain MVC architecture.

**Answer:** MVC separates an application into: - **Model:** Application
data and business rules. - **View:** User interface. - **Controller:**
Handles requests, coordinates work and selects a response. This
separation makes applications easier to organize, test and maintain.

### 58. Difference between MVC and Razor Pages?

**Answer:** MVC organizes web applications around controllers and views.
Razor Pages organizes page-focused functionality around a page and its
PageModel, with handlers such as `OnGet` and `OnPost`. Both use ASP.NET
Core and can use services, model binding and validation.

### 59. What is IActionResult?

**Answer:** `IActionResult` is an interface representing the result of
an MVC controller action. It allows an action to return different
response types, such as a view, redirect, not-found result or
status-code result.

### 60. Difference between IActionResult and ActionResult?

**Answer:** `IActionResult` is an interface for action results.
`ActionResult` is a base class that implements it. `ActionResult<T>` is
useful in Web APIs because an action can return either a typed response
body or an action result such as `NotFound()`.

### 61. Difference between ViewBag, ViewData and TempData?

**Answer:** `ViewData` is a dictionary for passing data from a
controller to a view for the current request. `ViewBag` is a dynamic
wrapper over `ViewData`. `TempData` is designed to preserve data for a
subsequent request, commonly across a redirect; its persistence provider
and read behavior matter.

### 62. What is model binding?

**Answer:** Model binding maps values from sources such as route data,
query strings and request bodies to action parameters or model
properties. It reduces the need to manually parse each request value.

### 63. What is model validation?

**Answer:** Model validation checks incoming data against rules, often
defined with Data Annotations such as `[Required]`, `[StringLength]` and
`[Range]`. In an MVC controller, check `ModelState.IsValid` before
processing invalid input. Web APIs using `[ApiController]` can
automatically return validation errors.

### 64. What are action filters?

**Answer:** Action filters run before and after controller action
execution. They can be used for cross-cutting concerns such as logging
or custom validation. Other filter types include authorization,
resource, exception and result filters.

### 65. What is a REST API?

**Answer:** A REST-style API exposes resources through URLs and uses
HTTP methods to perform operations. It commonly uses stateless requests
and representations such as JSON. Good API design uses appropriate HTTP
methods and status codes.

### 66. Explain GET, POST, PUT, PATCH and DELETE.

**Answer:** - `GET`: Retrieve a resource; it should not change server
state. - `POST`: Submit data, commonly to create a resource or trigger
an operation. - `PUT`: Create or replace the state of a resource at a
known URI; it is intended to be idempotent. - `PATCH`: Apply a partial
update. - `DELETE`: Remove a resource; it is intended to be idempotent
in HTTP semantics.

### 67. Explain common HTTP status codes.

**Answer:** - `200 OK`: Request succeeded. - `201 Created`: A resource
was created. - `204 No Content`: Request succeeded with no response
body. - `400 Bad Request`: Invalid request. - `401 Unauthorized`:
Authentication is missing or invalid. - `403 Forbidden`: The user is
authenticated but not allowed. - `404 Not Found`: Resource was not
found. - `409 Conflict`: Request conflicts with current resource
state. - `500 Internal Server Error`: Unexpected server-side failure.

### 68. How do you implement global exception handling?

**Answer:** Use ASP.NET Core exception-handling middleware, such as
`UseExceptionHandler`, and return a consistent error response. Log the
exception with a correlation or trace identifier. Do not expose stack
traces, secrets or internal implementation details to production
clients.

### 69. What is Swagger?

**Answer:** Swagger/OpenAPI describes an HTTP API in a machine-readable
format. Swagger UI can display the endpoints and allow developers to try
requests. It is useful for API documentation and testing.

### 70. How do you test an API using Postman?

**Answer:** Select the HTTP method, enter the endpoint URL, add required
headers and authentication, and provide query parameters or a JSON body.
Send the request and inspect the status code, response body and headers.
Save useful requests in a collection and test success and failure cases.

### 71. What is JWT authentication?

**Answer:** A JSON Web Token is a compact token format that can carry
signed claims. A server issues a token after successful authentication;
the client sends it, commonly in the Authorization Bearer header. The
API validates its signature, issuer, audience and expiry. A signed JWT
is not automatically encrypted, so sensitive information should not be
placed in its payload.

### 72. How do you secure a Web API?

**Answer:** Use HTTPS, authenticate callers, authorize access by role or
policy, validate input, protect secrets, apply least privilege,
configure CORS carefully, rate-limit where appropriate, avoid exposing
sensitive errors and keep dependencies updated. Validate tokens and
enforce resource-level access rules.

------------------------------------------------------------------------

# 6. SQL Server

### 73. What is a Primary Key?

**Answer:** A primary key uniquely identifies each row in a table. It
must be unique and cannot contain NULL values. A table has one
primary-key constraint, which may consist of one or multiple columns.

### 74. What is a Foreign Key?

**Answer:** A foreign key creates a relationship between tables by
requiring values to match a candidate key in the referenced table,
subject to NULL and constraint rules. It helps enforce referential
integrity.

### 75. Difference between DELETE, TRUNCATE and DROP?

**Answer:** - `DELETE` removes selected rows and can use a `WHERE`
clause. - `TRUNCATE TABLE` removes all rows by deallocating data pages;
it does not support a `WHERE` clause and has restrictions. -
`DROP TABLE` removes the table definition and its data. Transaction and
identity behavior should be understood for the SQL Server context.

### 76. Explain SQL joins.

**Answer:** - `INNER JOIN` returns rows with matching join values in
both tables. - `LEFT JOIN` returns all rows from the left table and
matching rows from the right; unmatched right-side columns are NULL. -
`RIGHT JOIN` does the reverse. - `FULL OUTER JOIN` returns matched rows
and unmatched rows from both sides.

### 77. What is a stored procedure?

**Answer:** A stored procedure is a named SQL routine stored in the
database. It can accept parameters, execute SQL statements and return
result sets or output values. It can help centralize database operations
and permissions.

### 78. What is a view?

**Answer:** A view is a saved query that can be queried like a table. A
standard view stores the query definition rather than a separate copy of
its result. Indexed views are a special case with additional rules.

### 79. What is an index?

**Answer:** An index is a data structure that can speed up data
retrieval by helping SQL Server locate rows. Indexes use storage and add
work to inserts, updates and deletes, so they should be designed around
query patterns.

### 80. Clustered versus non-clustered index?

**Answer:** A clustered index defines how the table's data rows are
organized at the leaf level of the index; a table can have only one
clustered index. A non-clustered index is a separate structure
containing index keys and row locators; a table can have multiple
non-clustered indexes.

### 81. What is normalization?

**Answer:** Normalization organizes relational data to reduce
unnecessary duplication and update anomalies. Common introductory forms
are: - **1NF:** Each column holds atomic values and rows are
identifiable. - **2NF:** It is in 1NF and non-key attributes depend on
the whole candidate key, not just part of a composite key. - **3NF:** It
is in 2NF and non-key attributes do not depend transitively on candidate
keys.

### 82. What is a subquery?

**Answer:** A subquery is a query nested inside another SQL statement.
It can return a scalar value, a list of values or a table expression,
depending on its form.

### 83. What is a CTE?

**Answer:** A Common Table Expression is a named temporary result set
defined using `WITH` for a single statement. It can improve query
readability and supports recursive queries.

### 84. What is a temporary table?

**Answer:** A temporary table stores intermediate data in SQL Server's
tempdb. Local temporary tables use a `#` prefix and are scoped to a
session, with additional procedure scope behavior. They are useful for
multi-step queries.

### 85. What is a transaction?

**Answer:** A transaction groups database operations into a unit of
work. It can be committed if all operations succeed or rolled back if
they fail, helping preserve data consistency.

### 86. Explain ACID properties.

**Answer:** - **Atomicity:** All operations in the transaction succeed
or none do. - **Consistency:** The transaction preserves defined
database rules. - **Isolation:** Concurrent transactions are controlled
to avoid unacceptable interference. - **Durability:** Committed changes
persist according to the database's durability guarantees.

### 87. Difference between UNION and UNION ALL?

**Answer:** `UNION` combines result sets and removes duplicate rows.
`UNION ALL` combines them without removing duplicates and is generally
less expensive when duplicate removal is not needed. The SELECT
statements must have compatible column counts and types.

### 88. Difference between WHERE and HAVING?

**Answer:** `WHERE` filters rows before grouping. `HAVING` filters
groups after `GROUP BY`, commonly using aggregate conditions.

### 89. What are aggregate functions?

**Answer:** Aggregate functions calculate a result from multiple rows.
Examples include `COUNT`, `SUM`, `AVG`, `MIN` and `MAX`. They are often
used with `GROUP BY`.

### 90. Difference between ROW_NUMBER, RANK and DENSE_RANK?

**Answer:** `ROW_NUMBER()` assigns a unique sequential number to each
row. `RANK()` gives tied rows the same rank and leaves gaps after ties.
`DENSE_RANK()` gives tied rows the same rank without gaps.

### 91. How do you find duplicate records?

**Answer:**

``` sql
SELECT Email, COUNT(*) AS DuplicateCount
FROM Employees
GROUP BY Email
HAVING COUNT(*) > 1;
```

**Explanation:** Group by the column or combination of columns that
should be unique, then return groups with more than one row. Choose the
correct business key.

### 92. Find the second-highest distinct salary.

**Answer:**

``` sql
SELECT MAX(Salary) AS SecondHighestSalary
FROM Employees
WHERE Salary < (SELECT MAX(Salary) FROM Employees);
```

**Explanation:** First find the maximum salary, then find the maximum
salary below it. If fewer than two distinct salaries exist, the result
is NULL.

### 93. Find the third-highest distinct salary.

**Answer:**

``` sql
WITH SalaryRanks AS
(
    SELECT Salary,
           DENSE_RANK() OVER (ORDER BY Salary DESC) AS SalaryRank
    FROM Employees
)
SELECT DISTINCT Salary
FROM SalaryRanks
WHERE SalaryRank = 3;
```

**Explanation:** `DENSE_RANK` ranks distinct salary values without gaps.

### 94. Find the highest salary in each department.

**Answer:**

``` sql
SELECT DepartmentId, MAX(Salary) AS HighestSalary
FROM Employees
GROUP BY DepartmentId;
```

### 95. Find departments having more than five employees.

**Answer:**

``` sql
SELECT DepartmentId, COUNT(*) AS EmployeeCount
FROM Employees
GROUP BY DepartmentId
HAVING COUNT(*) > 5;
```

### 96. Find employees who do not belong to any department.

**Answer:** If `Employees.DepartmentId` is nullable:

``` sql
SELECT *
FROM Employees
WHERE DepartmentId IS NULL;
```

If the requirement means there is no matching department row:

``` sql
SELECT e.*
FROM Employees e
LEFT JOIN Departments d
    ON e.DepartmentId = d.DepartmentId
WHERE d.DepartmentId IS NULL;
```

### 97. Find employees earning more than the average salary.

**Answer:**

``` sql
SELECT *
FROM Employees
WHERE Salary > (SELECT AVG(Salary) FROM Employees);
```

### 98. Retrieve the latest five records.

**Answer:**

``` sql
SELECT TOP (5) *
FROM Employees
ORDER BY CreatedDate DESC, EmployeeId DESC;
```

**Explanation:** Use a deterministic ordering column. Replace the
example columns with the actual table's columns.

------------------------------------------------------------------------

# 7. Entity Framework Core and ADO.NET

### 99. What is Entity Framework Core?

**Answer:** EF Core is an object-relational mapper (ORM) for .NET. It
allows developers to work with database data through .NET objects and
LINQ while mapping those objects to relational tables.

### 100. What is DbContext?

**Answer:** `DbContext` represents a session with the database. It
manages entity tracking, querying, saving changes and database
configuration. In a web application, it is commonly registered as a
scoped service.

### 101. What is DbSet?

**Answer:** `DbSet<TEntity>` represents a collection of entities of a
given type and provides query and update operations for that entity set.
It commonly maps to a database table or view.

### 102. What is Code First?

**Answer:** In the Code First workflow, developers define entity classes
and a model configuration, then use migrations to create or update the
database schema. Database First starts from an existing database and
scaffolds entity classes and a context.

### 103. What are migrations?

**Answer:** Migrations are versioned changes to the EF Core model and
database schema. Typical commands include:

``` bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

Review generated migrations before applying them, especially in
production.

### 104. Explain eager, lazy and explicit loading.

**Answer:** - **Eager loading:** Load related data as part of the
initial query, often using `Include`. - **Explicit loading:** Load a
relationship later by requesting it through the context. - **Lazy
loading:** Related data is loaded automatically when a navigation
property is accessed, when lazy-loading support is configured. Lazy
loading can cause many database queries if used without care.

### 105. What is Include()?

**Answer:** `Include()` tells EF Core to load related navigation data as
part of a query. `ThenInclude()` can be used to include further related
data.

### 106. Difference between Find() and FirstOrDefault()?

**Answer:** `Find()` searches by primary-key values and first checks
whether the entity is already tracked by the context. `FirstOrDefault()`
executes a LINQ query based on the supplied predicate and returns the
first match or default.

### 107. How do you implement relationships in EF Core?

**Answer:** Define navigation properties and foreign-key properties,
then configure relationships using conventions, Data Annotations or
Fluent API. For example, one mentor can have many availability records,
so `MentorProfile` can have a collection of `MentorAvailabilities`, and
each availability record can contain a `MentorProfileId` foreign key.

### 108. Difference between EF Core and ADO.NET?

**Answer:** EF Core is an ORM that maps database records to objects and
supports LINQ, change tracking and migrations. ADO.NET provides
lower-level database access through connections, commands, readers and
data adapters. ADO.NET offers direct control; EF Core can reduce
repetitive data-access code.

### 109. What is change tracking?

**Answer:** EF Core tracks changes to entities loaded by a context. When
`SaveChanges()` is called, it detects changes and generates the required
database commands.

### 110. What is AsNoTracking()?

**Answer:** `AsNoTracking()` tells EF Core not to track returned
entities. It is useful for read-only queries because it can reduce
tracking overhead. Do not use it when the same context is expected to
track and update those entities.

### 111. How do you improve EF Core query performance?

**Answer:** Select only needed columns, use pagination, use
`AsNoTracking()` for read-only data, avoid unnecessary `Include` calls,
inspect generated SQL, use appropriate indexes and avoid N+1 query
patterns. Measure before optimizing.

------------------------------------------------------------------------

# 8. Project 1 -- Mentor Booking Platform

**Resume description:** A web application where people can find mentors
by skill and book time. The resume lists ASP.NET Core MVC, EF Core,
ASP.NET Core Identity, Google/Facebook OAuth, SQL Server and SMTP. It
mentions user profiles, mentor availability, appointment statuses and
email alerts.

### 112. Explain your Mentor Booking Platform.

**Sample answer:** My Mentor Booking Platform helps users discover
mentors by skill, name or title and request appointments. Users can
register and log in, maintain a profile and enable mentoring when they
want to offer guidance. Mentors can define availability, while mentees
can request a slot. The booking workflow tracks statuses such as
Pending, Confirmed, Rejected, Cancelled and Completed. Email
notifications inform both sides about booking events. The application
uses ASP.NET Core MVC, EF Core, Identity and SQL Server.

### 113. What problem does the application solve?

**Answer:** It provides one place for people seeking technical guidance
to discover mentors and request appointments. It also gives mentors a
way to publish their skills and available times.

### 114. Explain the application workflow.

**Answer:** A user registers or signs in, completes a profile and
searches for mentors. A mentor enables mentoring and configures
availability. A mentee selects a suitable slot and submits a booking
request. The booking is processed through its status workflow, and email
notifications are sent when relevant events occur. Explain the exact
workflow implemented in the project.

### 115. How did you implement registration and login?

**Answer:** The resume states that ASP.NET Core Identity was used for
email/password authentication. Identity manages users and password
hashing. The application uses the Identity sign-in and user-management
services rather than storing plain-text passwords. Hema should be ready
to show the actual registration and login pages, configuration and
database tables.

### 116. What is ASP.NET Core Identity?

**Answer:** It is a framework that provides user, password, role, claim
and token management for ASP.NET Core applications. It can also
integrate external login providers.

### 117. How does Google or Facebook login work?

**Answer:** External authentication is configured with the provider's
client credentials and callback settings. The user is redirected to the
provider, signs in and grants the requested permissions. The provider
redirects back with an authentication result. ASP.NET Core's external
authentication handler validates the response, and the application
associates the external identity with a local Identity account. Never
expose client secrets in source control.

### 118. What is OAuth?

**Answer:** OAuth 2.0 is an authorization framework that allows an
application to obtain limited access to a resource on behalf of a user
or itself. For user sign-in, OpenID Connect is commonly used on top of
OAuth 2.0 to provide an identity layer. Be precise about which protocol
and middleware the project actually used.

### 119. How did you distinguish Mentor and Mentee?

**Answer:** The resume describes a profile switch between mentee and
mentor roles. A suitable implementation is to store the user's mentoring
profile and availability separately from the basic account, then check
permissions on server-side actions. Hiding a button in the UI is not
sufficient security; the server must validate access.

### 120. How did you implement profile photo upload?

**Answer:** A typical safe approach is to validate file size and allowed
image formats, generate a server-side file name, store the file in an
appropriate storage location and save its path or URL in the database.
Do not trust the original file name or content type. Hema should
describe the exact storage approach used in her application.

### 121. How did you store mentor availability?

**Answer:** The resume lists a `MentorAvailabilities` table. A typical
design stores the mentor identifier and the available date/time or
recurring time-slot information. The application checks availability
before accepting a booking. Explain the actual columns, time-zone
handling and recurrence logic used.

### 122. Explain the appointment statuses.

**Answer:** `Pending` means the request is awaiting a decision;
`Confirmed` means it is accepted; `Rejected` means it is declined;
`Cancelled` means it has been cancelled; `Completed` means the
appointment has taken place. The application should enforce valid status
transitions.

### 123. How did you prevent double booking?

**Answer:** The application checks whether a mentor has a conflicting
booking for the requested time and validates the slot before saving.
However, a simple check followed by an insert can still race if two
requests arrive simultaneously. A robust implementation needs
database-level protection, such as a transaction with suitable
isolation/locking or a constraint/design that prevents overlapping
reservations, depending on the data model. I would explain the exact
concurrency protection used in my code rather than claiming a guarantee
that was not implemented.

### 124. How did you prevent a mentor from booking themselves?

**Answer:** Before creating the appointment, compare the authenticated
user's ID with the mentor's user ID. If they are the same, reject the
request on the server. This validation should not rely only on
client-side controls.

### 125. How did you send email notifications?

**Answer:** The resume says SMTP email alerts were added for booking
creation and status changes. A typical implementation uses configured
SMTP host, port and credentials, then sends an email to the relevant
participants. Credentials should be stored securely in configuration or
a secret store, not hard-coded. Explain the actual mail service and
settings used.

### 126. Explain the database tables.

**Answer:** The resume lists: - `Users`: account and identity
information. - `MentorProfiles`: mentor-specific profile information
linked to a user. - `Skills`: skills that can be associated with
mentors. - `MentorAvailabilities`: available dates or time slots for
mentors. - `Appointments`: booking requests, participants, time and
status. Be ready to draw the actual foreign keys and any junction table
used for a many-to-many mentor-skill relationship.

### 127. What relationships exist between these tables?

**Answer:** A user can have a mentor profile; a mentor profile can have
multiple availability records; appointments refer to a mentor and a
mentee; mentors can have multiple skills. If a mentor can have many
skills and a skill can belong to many mentors, a junction table is
normally used. Confirm the actual relationship configuration in the
project.

### 128. What happens if two users book the same slot at the same time?

**Answer:** Both requests may pass an initial availability check if the
check and insert are not protected. The application needs
concurrency-safe database logic. I would use a transaction and suitable
locking or a database constraint that matches the slot model, then
handle a conflict by returning a clear message asking the user to select
another slot.

### 129. What challenges did you face?

**Sample answer:** One challenging area in a booking application is
validating availability and keeping booking status consistent. I
approach this by understanding the data relationships, validating
requests on the server, checking conflicts and testing both successful
and unsuccessful booking scenarios. Hema should replace this with a real
example from her own work.

------------------------------------------------------------------------

# 9. Project 2 -- Supermarket Billing System

**Resume description:** A Windows Forms application for stock, billing,
customers, staff roles and reports, using C#, SQL Server, ADO.NET and
Entity Framework.

### 130. Explain your Supermarket Billing System.

**Sample answer:** The Supermarket Billing System is a desktop
application designed to support day-to-day supermarket operations. It
includes product management, stock tracking, billing, customer
registration, staff roles and reports. Product and sales information is
stored in SQL Server. The application uses Windows Forms for the user
interface and C# for application logic, with ADO.NET and Entity
Framework for data access.

### 131. Why did you choose Windows Forms?

**Answer:** Windows Forms is a .NET desktop UI framework that is
straightforward for building traditional Windows business applications.
It provides visual controls and event-driven development. The choice
should be explained in the context of the project's desktop
requirements.

### 132. How did you connect Windows Forms to SQL Server?

**Answer:** With ADO.NET, a typical flow uses a connection string,
`SqlConnection`, `SqlCommand` and `SqlDataReader` or another suitable
data-access API. With EF, a configured `DbContext` can query and save
entities. Connections and other disposable objects should be disposed
correctly.

### 133. What is ADO.NET?

**Answer:** ADO.NET is a data-access technology for .NET. It provides
classes such as `SqlConnection`, `SqlCommand`, `SqlDataReader` and
`SqlTransaction` to communicate with relational databases.

### 134. How did you implement product management?

**Answer:** The resume says the application supports adding, editing,
removing and categorizing products. A typical flow validates product
fields, performs the database operation and refreshes the product list.
Hema should be prepared to explain the actual form controls, validation
and data-access code.

### 135. How does stock update after a sale?

**Answer:** The billing operation identifies each product and quantity
sold, verifies sufficient stock, records the sale and reduces the
corresponding stock quantity. The sale and stock updates should be
handled in one database transaction so they remain consistent.

### 136. How did you calculate discounts?

**Answer:** A typical calculation is
`discountAmount = subtotal * discountPercentage / 100`, followed by
`netAmount = subtotal - discountAmount + applicableTax`. The actual
project rules determine whether discounts are percentage-based or fixed
and when tax is applied. Validate that discounts cannot exceed allowed
limits.

### 137. How did you generate bills or receipts?

**Answer:** The application calculates line totals, subtotal, discount
and final amount, saves the transaction and displays or prints a
receipt. The receipt should be based on the saved transaction data so
that it matches the database record.

### 138. How did you store transaction details?

**Answer:** A common design uses a sales header table for
transaction-level details and a sales-details table for each product
line. The header can store date, customer and total; detail rows store
product, quantity, unit price and line amount. Explain the actual schema
used.

### 139. How did you implement customer registration?

**Answer:** Collect and validate customer details, check any required
uniqueness rules, save the customer record and make it available to the
billing screen. The resume also mentions customer profiles and order
history.

### 140. How did you manage staff roles?

**Answer:** Staff roles determine which screens and operations a user
can access. Role checks should be performed in the application logic,
not only by hiding UI controls. Explain the actual roles and permissions
implemented.

### 141. How did you generate reports?

**Answer:** The resume mentions sales and inventory reports. A typical
approach is to query sales and stock data for a selected period or
category, aggregate the results and display them in the application.
Explain the actual report filters and presentation used.

### 142. What happens if the application crashes after reducing stock for the first product?

**Answer:** If stock changes and sales records are separate unprotected
operations, the database may become inconsistent. Use a SQL transaction
so the sale header, sale lines and all stock updates commit together. If
any operation fails, roll back the transaction and report the failure.

------------------------------------------------------------------------

# 10. Internship, teamwork and tools

### 143. Tell me about your internship.

**Sample answer:** I worked as a .NET Developer Intern at JSDevBrains
Digital from March to October 2026. I contributed to web, Windows
desktop and cross-platform application features using C#, ASP.NET Core,
WPF, Windows Forms, .NET MAUI and SQL Server. I worked through
requirements, database design, APIs, UI development, testing and bug
fixing, and participated in code reviews and Agile Scrum activities.

### 144. What was your role in the team?

**Answer:** My role was to understand assigned requirements, discuss the
approach with the team, implement the database, API or UI changes
needed, test the feature and address review feedback. I also used Git
and GitHub as part of the team's workflow. Give one specific example
from the internship.

### 145. What applications did you work on?

**Answer:** The resume describes work across web, Windows desktop and
cross-platform applications. It also lists the Mentor Booking Platform
and Supermarket Billing System as projects. Explain which work was
internship work and which was an individual, academic or portfolio
project accurately.

### 146. How did you test APIs?

**Answer:** I used Swagger and Postman to send requests and inspect
responses. I checked successful cases, validation failures, incorrect
IDs, missing data and expected HTTP status codes. I also investigated
issues found during testing and fixed them.

### 147. What is Git?

**Answer:** Git is a distributed version-control system that tracks
source-code changes. It allows developers to create branches, commit
changes, compare versions and collaborate.

### 148. Explain commit, push, pull and merge.

**Answer:** - `commit`: Save a snapshot of staged changes locally. -
`push`: Send local commits to a remote repository. - `pull`: Fetch
remote changes and integrate them into the current branch. - `merge`:
Combine changes from one branch into another.

### 149. What is a pull request?

**Answer:** A pull request proposes merging changes from one branch into
another. Team members can review code, discuss changes, run checks and
request improvements before merging.

### 150. What is Agile Scrum?

**Answer:** Scrum is an Agile framework in which a team works in
time-boxed sprints toward a goal. Common events include Sprint Planning,
Daily Scrum, Sprint Review and Sprint Retrospective. The team also
maintains a product backlog and sprint backlog.

### 151. What happens in a daily Scrum?

**Answer:** The team inspects progress toward the sprint goal and
identifies impediments or coordination needs. It is a short planning and
synchronization meeting, not necessarily a detailed status report to a
manager.

### 152. What did you learn from code reviews?

**Answer:** Code reviews help identify defects, improve readability and
consistency, share knowledge and check whether an implementation meets
the requirement. I learned to consider feedback objectively and make
code easier for others to understand.

### 153. How did you learn .NET MAUI?

**Answer:** The resume says I picked up .NET MAUI during the internship
by reading documentation and comparing approaches with AI tools such as
Claude. I used those tools to explore and debug, then reviewed and
understood the code before using it. Give a real example of a MAUI
feature if asked.

### 154. Difference between WPF, Windows Forms and .NET MAUI?

**Answer:** Windows Forms is a Windows desktop UI framework based on
controls and event-driven development. WPF is also a Windows desktop
framework and uses XAML, data binding, styles and a richer rendering
model; MVVM is commonly used with it. .NET MAUI is a cross-platform UI
framework for building apps for supported platforms such as Android,
iOS, macOS and Windows from a shared .NET codebase.

### 155. How do you use AI coding tools responsibly?

**Answer:** I use AI tools to explore an unfamiliar API, compare
possible approaches or investigate an error. I do not assume generated
code is correct. I check it against official documentation, review each
line, understand the logic, consider security and performance, and run
tests before using it. I remain responsible for the code I submit.

------------------------------------------------------------------------

# 11. Architecture, SOLID and testing

### 156. What is MVVM?

**Answer:** Model--View--ViewModel is an architectural pattern often
used in WPF. The View defines the UI, the ViewModel exposes presentation
state and commands, and the Model represents application data or domain
behavior. Data binding connects the View to the ViewModel and reduces
code-behind dependencies.

### 157. Difference between MVC and MVVM?

**Answer:** MVC commonly uses a controller to handle requests and
coordinate a view response. MVVM uses a ViewModel to expose data and
commands for a view, often through data binding. MVC is common in web
applications; MVVM is common in WPF desktop applications.

### 158. Explain Three-Tier Architecture.

**Answer:** A common three-tier structure separates: - **Presentation
layer:** UI or API endpoints. - **Business logic layer:** Rules and
application operations. - **Data access layer:** Database queries and
persistence. The separation helps organize responsibilities and makes
components easier to maintain and test.

### 159. Why separate business logic from UI?

**Answer:** It avoids putting business rules inside event handlers or
controller code. The same business logic can be reused by different
interfaces, tested independently and changed without rewriting the UI.

### 160. What is SOLID?

**Answer:** SOLID is a set of five object-oriented design principles: -
**S -- Single Responsibility:** A class should have one clear reason to
change. - **O -- Open/Closed:** Software entities should be open to
extension but closed to unnecessary modification. - **L -- Liskov
Substitution:** Derived types should be usable where their base type is
expected without breaking correctness. - **I -- Interface Segregation:**
Prefer focused interfaces over large interfaces that force unused
members. - **D -- Dependency Inversion:** High-level policy should
depend on abstractions rather than concrete low-level details.

### 161. What is the Single Responsibility Principle?

**Answer:** A class should have one responsibility and one primary
reason to change. For example, separate invoice calculation from email
sending rather than placing both responsibilities in one class.

### 162. What is Dependency Inversion?

**Answer:** High-level modules should depend on abstractions, not
concrete implementations. For example, a booking service can depend on
an `IEmailService` interface rather than directly creating an SMTP
client.

### 163. What is TDD?

**Answer:** Test-Driven Development is a workflow in which a developer
writes a failing test for a small behavior, implements the code to pass
it, and refactors while keeping tests passing. This is often summarized
as Red, Green, Refactor. Do not claim TDD was used on a feature unless
that was actually the workflow.

### 164. What is unit testing?

**Answer:** Unit testing verifies a small unit of code in isolation,
such as a method or service. Dependencies are often replaced with test
doubles so the test focuses on the behavior of the unit.

### 165. Unit testing versus integration testing?

**Answer:** Unit tests isolate a component and run quickly. Integration
tests verify that multiple components work together, such as an API
using a database or authentication service. Both are useful and test
different risks.

### 166. What is mocking?

**Answer:** Mocking replaces a dependency with a controlled test object
so a test can specify responses and verify interactions. It is useful
for external services, but excessive mocking can make tests brittle or
test implementation details rather than behavior.

------------------------------------------------------------------------

# 12. Azure and deployment

### 167. What is Microsoft Azure?

**Answer:** Azure is Microsoft's cloud-computing platform. It offers
services for application hosting, databases, storage, networking,
identity, monitoring and more.

### 168. What is Azure App Service?

**Answer:** Azure App Service is a managed platform for hosting web
applications and APIs. Microsoft manages much of the underlying
infrastructure, while developers configure the application, runtime,
deployment and scaling options.

### 169. How do you deploy an ASP.NET Core application to Azure App Service?

**Answer:** A typical workflow is to create an App Service with the
required runtime, publish the application from Visual Studio or a CI/CD
pipeline, configure application settings and connection strings, deploy
the package and verify the application. Check logs and deployment
diagnostics if it fails. Explain only the deployment method personally
used.

### 170. What is Azure SQL Database?

**Answer:** Azure SQL Database is a managed relational database service
based on SQL Server technology. It reduces the need to manage the
underlying database infrastructure and provides features for
availability, security, backups and scaling.

### 171. App Service versus Virtual Machine?

**Answer:** App Service is a managed application-hosting platform where
much of the server management is handled by Azure. A Virtual Machine
provides more control over the operating system and installed software,
but the customer has more administration responsibility.

### 172. How do you configure a connection string in Azure?

**Answer:** Configure the connection string through the App Service
configuration settings or an appropriate secret-management service. The
application reads it through configuration. Do not store production
credentials in source control, and ensure the database firewall and
identity permissions allow the connection.

### 173. What are application settings?

**Answer:** Application settings are environment-specific configuration
values supplied to the application by the hosting environment. In App
Service, they are exposed as environment variables and can override
values from configuration files.

### 174. How do you troubleshoot a failed deployment?

**Answer:** Check the deployment output and logs, confirm the target App
Service and runtime, verify publishing credentials and network access,
inspect application and platform logs, validate configuration and
connection strings, and confirm the deployed artifact contains the
required files. Reproduce the issue with the smallest useful test.

### 175. What is CI/CD?

**Answer:** Continuous Integration (CI) automates integrating code
changes and running builds and tests. Continuous Delivery or Deployment
(CD) automates preparing or releasing validated builds to environments.
Deployment may require approval depending on the team's process.

------------------------------------------------------------------------

# 13. HR and managerial questions

### 176. Are you comfortable working in a team?

**Sample answer:** Yes. During my internship I worked with a mentor and
team members, discussed requirements and received code-review feedback.
I am comfortable sharing progress, asking questions and helping
teammates when I can.

### 177. Are you comfortable relocating?

**Sample answer:** I am open to discussing relocation based on the role,
project location and business requirements. The resume indicates
interest in Coimbatore, Chennai and Bengaluru. Hema should answer
according to her actual availability.

### 178. Are you comfortable working in shifts?

**Sample answer:** I understand that client projects may require
different working hours. I am willing to understand the shift
expectations and discuss them based on the role and project
requirements. Answer honestly about any constraints.

### 179. Are you willing to learn technologies other than .NET?

**Sample answer:** Yes. My core interest is .NET, but I understand that
project requirements can vary. I am willing to learn new languages,
frameworks and tools and apply my programming fundamentals.

### 180. What was your biggest technical challenge?

**Sample answer framework:** Choose one real issue from the internship
or projects. Explain the situation, what you investigated, the options
you considered, the solution you implemented, how you tested it and what
you learned. Avoid inventing a challenge.

### 181. Tell me about a time you solved a difficult problem.

**Sample answer framework:** Use the STAR format: Situation, Task,
Action and Result. Choose a real example such as debugging an API issue,
resolving a data-validation problem or correcting a UI behavior. State
the measurable result only if you know it.

### 182. Do you prefer working independently or in a team?

**Sample answer:** I can work independently on a clearly defined task
and take responsibility for completing it. I also value teamwork because
discussion and code reviews help identify better solutions. I prefer to
communicate early when I need clarification or encounter a blocker.

### 183. Do you have any questions for us?

**Good questions to ask the interviewer:** - What technologies and
application areas does this team work with? - What would be the main
expectations for this role during the first three months? - How does the
team support learning and technical development? - What are the next
steps in the interview process?

------------------------------------------------------------------------

# 14. Final revision checklist

Use this checklist before the interview.

## Technical preparation

-   [ ] Explain all four OOP pillars with C# examples.
-   [ ] Write basic C# programs without copying.
-   [ ] Explain collections, generics, LINQ and async/await.
-   [ ] Explain middleware and Dependency Injection.
-   [ ] Explain MVC, Razor Pages and Web API.
-   [ ] Know HTTP methods and common status codes.
-   [ ] Write SQL joins, grouping and subqueries.
-   [ ] Solve second- and third-highest salary queries.
-   [ ] Explain EF Core, DbContext, migrations and relationships.
-   [ ] Explain ADO.NET and how it differs from EF Core.
-   [ ] Explain the two projects and draw their actual database design.
-   [ ] Explain booking conflicts and transaction handling.
-   [ ] Explain stock updates and billing transactions.
-   [ ] Revise Git, Scrum, Swagger and Postman.
-   [ ] Revise Azure App Service and deployment basics.

## Resume accuracy

-   [ ] Be clear about which work was done during the internship and
    which was a separate project.
-   [ ] Be able to explain every technology listed in the resume.
-   [ ] Know the actual database tables, columns and foreign keys.
-   [ ] Know the actual APIs, request/response models and validation
    rules.
-   [ ] Do not claim production deployment, TDD, concurrency protection
    or security controls unless they were implemented.
-   [ ] Be prepared to explain one real bug and how it was fixed.
-   [ ] Be honest about the level of Python, AI/ML and other additional
    skills.

## Interview communication

-   [ ] Keep the self-introduction to around 60--90 seconds.
-   [ ] Answer the question first, then give a short example.
-   [ ] If unsure, explain what you know and how you would investigate.
-   [ ] Do not memorize answers word for word; understand the concepts.
-   [ ] Ask the interviewer to repeat or clarify a question when needed.

------------------------------------------------------------------------

## Last-minute advice

For this resume, prioritize **C#, OOP, SQL Server, ASP.NET Core, Web
API, EF Core and the two projects**. Project explanations are especially
important because the resume describes practical feature ownership.

For every project feature, prepare to explain: 1. What requirement did
you receive? 2. What did you personally implement? 3. Which classes,
APIs and database tables were involved? 4. What validation and error
handling did you add? 5. How did you test it? 6. What issue did you face
and how did you solve it?

**Remember:** A clear, honest explanation of work you actually completed
is stronger than a memorized answer that you cannot support with code or
examples.
