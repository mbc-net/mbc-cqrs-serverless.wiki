## TypeScript Naming Conventions
### Variables (variable/property)
Use `camelCase` for variables.

```typescript
let someData = { fileName: 'ABC.pdf'}

class SomeClass {
  let someData = { fileName: 'ABC.pdf'}
}
```

### Functions
Use `camelCase` for functions.

```typescript
function someFunction(firstParameter: string) {}

class SomeClass {
  function someFunction(firstParameter: string) {}
}
```

### Classes
Use PascalCase for classes.

```typescript
class SomeClass {}
```

### Interfaces
Use `PascalCase` for interface

```typescript
interface SomeFunction{
  someValue: string
}
```


### Namespaces
Use PascalCase for namespace

```typescript
namespace SomeSpace
```

### Types
Use PascalCase for Type
```typescript
type SomeType
```

### Enums
Use PascalCase for Enum
```typescript
enum SomeType {}
```

### Enum Members
Use `UPPER_SNAKE_CASE` for enum members.

```typescript
enum SomeType {
  FIRST_VALUE = 'first value',
  SECOND_VALUE = 'second value',
}
```

### Global Variables
Use `UPPER_SNAKE_CASE` for global variables.

```typescript
const APPLICATION_NAME = 'MyApplication'
```

### File Names

Use `camelCase` for file names.

```myApplication.ts```

### General guidelines:
* **Descriptive Names**: Methods should have descriptive names that clearly communicate what they do. Use action verbs to describe the method's behavior.
* **Use of `CamelCase`**: method names should be written in `camelCase`.
* **Avoiding Abbreviations**: Avoid abbreviating method names unless the abbreviation is widely known and accepted.
* **Consistency**: Consistently follow the same naming pattern throughout the codebase.
* **Use of Meaningful Prefixes**: Methods that perform specific actions can use prefixes likes get, set, update, ...
* **Boolean Methods**: For methods that return a boolean value, use prefixes like is, has, or can to indicate the boolean nature (e.g., `isValid()`, `hasPermission()`, `canEdit()`).
* **Avoid Negative Naming**: Avoid using negative names for methods. For example, use `isValid()` instead of `isNotValid()`.
* **Action-Oriented**: Methods should be named after the action they perform. For instance, methods that modify data should use action verbs such as `create()`, `update()`, `delete()`, `add()`, `remove()`.
### High-Level (User-Facing) Functions: These are functions or features that directly interact with the end user.
* **Simple & Intuitive**: These functions are designed to be easy to understand and use for the end user.
* **Less technical**: They abstract away the complexity of the underlying system, showing the user only what's necessary.
* **Focused on Business Goals**: High-level functions often map directly to business goals
* Ex:
  - `getProfile()`: Allows a user to view their personal profile.
  - `updateProfile()`: Allows a user to update their profile details.
  - `getTenantSettings()`: Lets the user view and edit basic tenant settings.
### Low-Level (Admin-Facing) Functions: These are more technical, administrative functions aimed at managing the system. These functions tend to focus on operations like monitoring, configuring, or maintaining the application and its data.
* **Admin-focused**: These functions are typically used by internal users, such as administrators, or systems.
* **Technical or Complex**: Low-level functions are more technical and may expose more complex features for managing and configuring the system.
* **Limited Access**: These functions are not meant for general users but are instead restricted to specific user roles (e.g., admins or superusers).
* Ex:
  - `createTenant()`: Allows admins to create a new tenant in the system.
  - `createSetting()`: Lets admins update the settingsAdmin-Facing) Functions: These are more technical, administrative functions aimed at managing the system. These functions tend to focus on operations like monitoring, configuring, or maintaining the application and its data.
* **Admin-focused**: These functions are typically used by internal users, such as administrators, or systems.
* **Technical or Complex**: Low-level functions are more technical and may expose more complex features for managing and configuring the system.
* **Limited Access**: These functions are not meant for general users but are instead restricted to specific user roles (e.g., admins or superusers).
* Ex:
  - `createTenant()`: Allows admins to create a new tenant in the system.
  - `createSetting()`: Lets admins update the settings