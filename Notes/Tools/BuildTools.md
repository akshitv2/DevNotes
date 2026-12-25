---
icon: hammer
---

# Build Tools

## Gradle

## Maven

## POM VS BOM

| Aspect                      | POM                         | BOM                        |
|-----------------------------|-----------------------------|----------------------------|
| Purpose                     | Build & configure a project | Manage dependency versions |
| Has code                    | Yes                         | Usually no                 |
| Produces artifact           | Yes (jar/war)               | No (pom only)              |
| Uses `dependencyManagement` | Optional                    | Required                   |
| One per project             | Yes                         | Shared across projects     |
