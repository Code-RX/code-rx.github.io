---
title: Professional Self-Assessment
date: 2026-12-12
categories: [Professional Development, Self-Assessment]
tags: [software engineering, technical communication, problem solving, software architecture, database development, algorithmic efficiency, secure coding, agile development, DevSecOps, career readiness]
---

## Professional Background and Goals

Over the past two years in the Computer Science program at Southern New Hampshire University, I have built on my background in IT management to transition into software engineering, with a clear focus on creating tools and solutions that make a meaningful impact on the people who use them. Rather than tying myself to a single technology stack, I have focused on mastering foundational concepts, including technical requirements analysis, stakeholder communication, and security awareness. These competencies allow me to learn new languages and frameworks quickly and efficiently.

This adaptability is reflected in my capstone work, where I expanded my experience across Java, Kotlin, and Python ecosystems while maintaining a systems-thinking mindset. As I prepare to step into a machine learning engineering role focused on building custom models and analytical dashboards, with long-term goals in product management and technical leadership, these core principles will enable me to bridge business objectives and technical execution.

## Software Engineering and Design

My coursework and capstone work in software engineering and design have reinforced my commitment to clean coding, industry standards, and structured collaboration. In modernizing my CS-360 Inventory App from a single-platform Java/Android application into a cross-platform Kotlin Multiplatform and Compose Multiplatform solution, I refactored the codebase into a modular architecture that separates presentation, business logic, and data persistence across Android, desktop, and web targets.

Throughout this process, I prioritized Don't Repeat Yourself (DRY) principles, consistent naming and typing conventions, and clear documentation. Just as importantly, I apply a collaborative mindset grounded in structured Software Development Life Cycle (SDLC), Agile, and DevSecOps workflows. This includes conducting focused, pre-merge code reviews informed by SmartBear and OWASP best practices.

## Data Structures, Algorithms, and Database Development

Coursework in data structures, algorithms, and database development further sharpened my attention to runtime complexity, scalability, and defensive programming.

While enhancing the CS-340 Rescue Pet Manager dashboard, I identified a performance bottleneck where user filter interactions repeatedly triggered full MongoDB queries and Pandas DataFrame recalculations. By implementing an in-memory Least Recently Used (LRU) cache using `functools.lru_cache` and `OrderedDict`, alongside a Time to Live (TTL) policy, I improved repeat lookup efficiency while ensuring cached data remained current.

On the database side, I completed the full Create, Read, Update, and Delete (CRUD) lifecycle by adding validated `update()` and `delete()` operations with structured error handling. I also introduced `ensure_indexes()` to offload query optimization to MongoDB and enforce separation of concerns. Additionally, I replaced hardcoded credentials with parameterized constructor injection and implemented input sanitization to strengthen database security.

## Professional Readiness and Ethical Development

Taken together, my studies in software design, database development, and data structures and algorithms have instilled a deep dedication to designing and developing secure, efficient, and ethical systems. Anticipating adversarial exploits, protecting user data privacy, and weighing performance trade-offs are key components of my development workflow.

By combining strong algorithmic and engineering fundamentals with team-building skills, clear communication, and disciplined DevSecOps practices, I am prepared to deliver reliable, high-impact software and machine learning solutions that serve both users and organizational goals responsibly.
