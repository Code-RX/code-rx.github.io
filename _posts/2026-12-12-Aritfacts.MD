---
title: Software Engineering Artifacts
description: A collection of software engineering projects demonstrating my competencies in software architecture and design, database design, and data structures and algorithms. These artifacts showcase my ability to develop maintainable applications, implement efficient solutions, and apply secure software engineering principles.
date: 2026-12-12
categories: [Software Engineering, Technical Portfolio]
tags: [software architecture, software design, database design, data structures, algorithms, python, mongodb, secure coding, software development, problem solving]
comments: false
---

This collection of artifacts demonstrates my technical competencies across three fundamental areas of software engineering: software architecture and design, data structures and algorithms, and database design. Each artifact represents work completed during my academic career and has been selected and enhanced to demonstrate my ability to apply software engineering principles to practical development challenges.

Together, these projects showcase my ability to design and develop maintainable software, implement efficient algorithms and data structures, manage database operations, and apply secure coding practices. Each section includes an overview of the original artifact, the rationale behind its selection, and the enhancements made to demonstrate my technical capabilities.

---

## Software Architecture and Design

### The Artifact

This artifact is my Inventory App, an Android inventory management application originally developed in Java using XML layouts and a Room-backed SQLite database. The application was designed to help anyone manage physical inventory, including item quantities, low-stock thresholds, categories, costs, and role-based access for administrators and associates.

The original application used an Android-specific architecture, limiting its functionality to a single platform. For this enhancement, I migrated the Dashboard screen to Kotlin Multiplatform (KMP) and Compose Multiplatform, establishing a shared architecture targeting Android, desktop JVM, and WebAssembly (Wasm). This involved introducing a shared Gradle module, separating presentation logic from platform-specific implementations, and establishing a foundation for future cross-platform development.

### Justification and How the Artifact Was Improved

This artifact was selected for my ePortfolio because it demonstrates my ability to evaluate an existing application, identify architectural limitations, and implement a solution that improves maintainability. The original Java/XML implementation was tightly coupled to Android APIs, making it difficult to extend the application to other platforms without duplicating functionality or rewriting significant portions of the codebase.The enhancement addresses this limitation by introducing a Kotlin Multiplatform shared module with three compilation targets: Android, JVM, and Wasm. I implemented the `expect/actual` abstraction pattern for platform-specific functionality while maintaining a shared codebase.

For the UI migration, I replaced the original `DashboardActivity.java` and `activity_dashboard.xml` implementations with a shared `DashboardScreen.kt` composable. The new implementation passes an immutable `DashboardState` data class into reusable composable components. This separates UI state from presentation logic and prevents the shared UI from depending on Android-specific APIs. The Android Activity now serves as a thin platform host, observing the existing ViewModel and translating its data into the shared dashboard state.

An important consideration during this migration was maintaining application stability while introducing a new architecture. Rather than rewriting the entire application, I implemented the Kotlin Multiplatform architecture through incremental shared compose modules,while keeping the existing Android application buildable and functional. This approach reduced the risk associated with a large architectural change and allowed existing functionality to remain available throughout development.

I also considered the trade-offs associated with cross-platform development. For example, I retained the existing LiveData implementation in the Android layer rather than immediately migrating the data layer. This allowed me to migrate the UI without introducing unnecessary changes to existing functionality.Security and access control were considered during the architectural changes. The dashboard implements the same user role-based access through the user session object and passing permissions into the shared UI through the `DashboardState` object. This enforces seperation of concern for user permission functionality from presentation logic.

These enhancements demonstrate my ability to apply modular architecture, separation of concerns, platform abstraction, and incremental migration strategies to modernize an existing application without sacrificing maintainability or stability.
### Artifact Demonstration

[View Original Source Code on GitHub](https://github.com/Code-RX/Inventory-Tracker/tree/main)

[View Enhanced Source Code on GitHub](https://github.com/Code-RX/Inventory-Tracker/tree/enhancment/x-platform)

---

## Data Structures and Algorithms

### The Artifact

This artifact is the Rescue Pet Manager dashboard, a full-stack animal shelter dashboard developed for CS-340: Client/Server Development. The project consists of two primary modules: `CRUD_Python_Module.py`, which implements the PyMongo API to enable MongoDB operations, and `dashboard.py`, which provides an interactive web application built using the Plotly Dash framework.

### Justification and How the Artifact Was Improved

This artifact was selected for my ePortfolio because it demonstrates my ability to develop a full-stack application, integrating database operations, API functionality, and interactive web application development. It also provides an opportunity to showcase my understanding of data structures and algorithmic efficiency through the enhancements implemented in the application.

The enhancement introduces a Least Recently Used (LRU) cache class that utilizes Python's `collections.OrderedDict` to provide efficient operations for accessing, inserting, and updating cached entries. The cache supports a customizable maximum size and maintains entry ordering to track usage. When the cache reaches its capacity, the least recently used entry is removed using `OrderedDict.popitem(last=False)`.

To prevent outdated information from being returned, I also implemented a Time to Live (TTL) expiration mechanism. This ensures that cached entries are only available for a defined period before they expire and require fresh data from the database.

Additionally, I considered application stability and concurrent execution by implementing `threading.Lock` to provide thread safety. This prevents simultaneous Dash callback executions from modifying the cache in an inconsistent manner.

Finally, I added several status indicators to improve application visibility and provide useful information to the user. These include the database connection status, LRU cache statistics, TTL expiration information, and an indicator identifying whether the most recent data retrieval originated from the database or the cache.

These enhancements demonstrate my ability to select appropriate data structures, consider algorithmic efficiency, and account for application performance and reliability.

### Artifact Demonstration

[View Original Source Code on GitHub](https://github.com/Code-RX/Rescue-Pet-Manager/tree/original)

[View Enhancment Source Code on GitHub](https://github.com/Code-RX/Rescue-Pet-Manager/tree/main)

![Rescue Pet Manager dashboard in a browser, showing animal shelter filters, charts, database connection status, cache statistics, TTL expiration details, and a database-versus-cache data source indicator](assets/lib/img/pet_rescue_dashboard.png){: .shadow}

---

## Database Design

### The Artifact

This artifact is the Rescue Pet Manager dashboard, a full-stack animal shelter dashboard developed for CS-340: Client/Server Development. The project consists of two primary modules: `CRUD_Python_Module.py`, which implements the PyMongo API to enable MongoDB operations, and `dashboard.py`, which provides an interactive web application built using the Plotly Dash framework.

### Justification and How the Artifact Was Improved

This artifact was selected for my ePortfolio because it demonstrates my ability to develop a full-stack application, from database integration and API development to interactive web application functionality. More specifically, it provides an opportunity to demonstrate my understanding of database operations, data integrity, and secure database interaction.

The enhancement focuses on improving the CRUD Python module, which serves as the primary interface between the application and its database. This module enables the filtering, displaying, and management of animal records. Because it is a critical dependency of the application, it must provide reliable, secure, and accurate database operations.

Completing this enhancement demonstrates my ability to implement the full Create, Read, Update, and Delete (CRUD) functionality while understanding how data flows between the dashboard and database. I also focused on protecting users from unintended database modifications, such as preventing update operations from overwriting entire documents when only specific fields should be changed.

Secure development was a major consideration throughout this enhancement. To improve input validation and protect database operations, I implemented two static methods: `_sanitize_document` and `_sanitize_query`. These methods enforce appropriate input types, reject invalid inputs, and prevent potentially dangerous top-level keys beginning with `$` from being passed through unsanitized.

These safeguards help protect against unintended document modifications and potentially malicious database operations.

I also removed hardcoded MongoDB credentials from the original implementation, which violated secure programming best practices. The constructor now retrieves credentials from environment variables managed through `python-dotenv`, while supporting non-sensitive fallback values for local development environments.

To further improve reliability, I implemented a connection timeout to prevent the application from hanging when the database server is unavailable. This enhancement helps ensure that database connectivity issues are handled predictably rather than leaving the application waiting indefinitely.

As a result of these improvements, the CRUD module now supports the full scope of its intended functionality. The Update method was implemented with support for both single-document and bulk updates through a configurable `many` parameter, optional upserts, and sanitization of both query and update data.

The Delete method was implemented using a similar approach to maintain consistency across the module. It also utilizes PyMongo's acknowledgment functionality to validate database operations and return the number of affected documents.

Additionally, I expanded the existing Create and Read methods. The original implementations provided only basic input sanitization and contained duplicated code. They also did not properly handle PyMongo exceptions because of a missing import. Addressing these issues resulted in a more consistent, reliable, and maintainable CRUD module.

These enhancements demonstrate my understanding of database interaction, data integrity, secure programming practices, and the importance of developing reliable database interfaces.

### Artifact Demonstration

[View Original Source Code on GitHub](https://github.com/Code-RX/Rescue-Pet-Manager/blob/original/CRUD_Python_Module.py)

[View Enhancment Source Code on GitHub](https://github.com/Code-RX/Rescue-Pet-Manager/blob/main/CRUD_Python_Module.py)

![A code editor view of CRUD_Python_Module.py, showing a Python class outline with Create, Read, Update, and Delete methods and MongoDB operations](assets/lib/img/crud.png){: .shadow .left .dark}

![A code editor view of CRUD_Python_Module.py, showing a Python class outline with Create, Read, Update, and Delete methods and MongoDB operations](assets/lib/img/crud_light.png){: .shadow .left .light}

![A code editor view of a dotenv configuration file showing the MONGODB_URI variable and MongoDB credential values used by CRUD_Python_Module.py](assets/lib/img/dotenv.png){: .shadow .left .dark}

![A code editor view of a dotenv configuration file showing the MONGODB_URI variable and MongoDB credential values used by CRUD_Python_Module.py](assets/lib/img/dotenv_light.png){: .shadow .left .light}

![A code editor view of CRUD_Python_Module.py showing the _sanitize_document and _sanitize_query methods that validate input types and reject unsafe top-level keys beginning with a dollar sign](assets/lib/img/sanitization.png){: .shadow .left .dark}

![A code editor view of CRUD_Python_Module.py showing the _sanitize_document and _sanitize_query methods that validate input types and reject unsafe top-level keys beginning with a dollar sign](assets/lib/img/sanitization_light.png){: .shadow .left .light}

![A code editor view of CRUD_Python_Module.py showing the Update method with query and update sanitization, a many parameter, optional upsert support, and an affected-document count](assets/lib/img/update.png){: .shadow .left .dark}

![A code editor view of CRUD_Python_Module.py showing the Update method with query and update sanitization, a many parameter, optional upsert support, and an affected-document count](assets/lib/img/update_light.png){: .shadow .left .light}

![A code editor view of CRUD_Python_Module.py showing the Delete method with query sanitization, a many parameter, and an affected-document count](assets/lib/img/delete.png){: .shadow .left .dark}

![A code editor view of CRUD_Python_Module.py showing the Delete method with query sanitization, a many parameter, and an affected-document count](assets/lib/img/delete_light.png){: .shadow .left .light}

<div style="clear: both;"></div>
---

## Conclusion

These three artifacts collectively demonstrate my development as a software engineer and my ability to apply fundamental engineering principles to practical software development challenges.

Through these projects, I have demonstrated my understanding of software architecture and design, the implementation of data structures and algorithms, and the development of reliable database solutions. More importantly, the enhancements illustrate my ability to evaluate existing implementations, identify areas for improvement, and apply appropriate engineering practices to produce more efficient, maintainable, and secure software.

I intend for these artifacts to represent not only what I have learned throughout my academic career but also the technical foundation I bring to future professional software engineering opportunities.
