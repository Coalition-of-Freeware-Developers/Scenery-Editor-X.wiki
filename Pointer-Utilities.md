# Scenery Editor X: Pointer Utilities

## Overview
Files: `pointers.h`, `pointers.cpp`

These files provide smart pointer and reference counting utilities for Scenery Editor X, including:

- Reference-counted base class (`RefCounted`)
- Smart pointer templates for unique (`Scope`), shared (`Ref`), and weak references (`WeakRef`)
- Creation helpers for `Scope` and `Ref`
- Internal support for weak reference tracking

---

## File: `pointers.h`

### Namespace

All symbols are under the `SceneryEditorX` namespace.

### **Reference Counting Base**

#### `class RefCounted`

A base class for objects that can be reference-counted. Provides thread-safe reference counting for use by smart pointers.

**Key methods:**
- `uint32_t IncRefCount() const noexcept`: Increments the reference count.
```cpp 
uint32_t IncRefCount() const noexcept { return ++m_RefCount; } 
```
- `uint32_t DecRefCount() const noexcept`: Decrements the reference count (asserts if already 0).
```cpp 
uint32_t DecRefCount() const noexcept
{
    assert(m_RefCount > 0 && "Reference count is already 0");
    return --m_RefCount;
}
```
- `uint32_t GetRefCount() const noexcept`: Gets the current reference count.
```cpp 
uint32_t GetRefCount() const noexcept { return m_RefCount; }
```

**Usage:**  
Derive objects from `RefCounted` to enable use with the `Ref<T>` smart pointer.

### **Unique Pointer Alias**

#### `template <typename T> using Scope = std::unique_ptr<T>;`

An alias for `std::unique_ptr<T>`, used to represent unique (single-owner) ownership.

#### `template <typename T, typename... Args> constexpr Scope<T> CreateScope(Args&&... args);`

A helper to create a `Scope<T>` (unique pointer) with forwarded constructor arguments.


### **Reference-Counted Pointer**

#### `template <typename T> class Ref`

A reference-counted smart pointer, similar in spirit to `std::shared_ptr`, but designed for use with `RefCounted`-derived types.

**Key features:**
- Multiple `Ref<T>` instances can share ownership of an object.
- Reference count is incremented/decremented on construction/destruction and assignment.
- Type-safe conversions via templated constructors and assignment.
- Interoperability with `std::shared_ptr` (via `ToSharedPtr()`).
- Conversion to/from `WeakRef<T>`.
- Type casting helpers: `As<U>()` (static) and `DynamicCast<U>()`.

**Important methods:**
- Constructors: Default, from raw pointer, copy/move (including cross-type), from `std::shared_ptr`, from `WeakRef`.
- Assignment operators: copy/move/cross-type, from nullptr.
- `T& operator*()`, `T* operator->()`, `explicit operator bool()`: Pointer semantics.
- `void Reset(T* ptr = nullptr)`: Reset to a new pointer or null.
- `bool IsUnique() const`: True if the only owner.
- `uint32_t UseCount() const`: Number of `Ref<T>` owners.
- `template <typename U> Ref<U> As() const`: Static type conversion.
- `template <typename U> Ref<U> DynamicCast() const`: Dynamic type conversion.
- `std::shared_ptr<T> ToSharedPtr() const`: Converts to `std::shared_ptr`.
- `void Swap(Ref& other)`: Swaps contents with another `Ref`.
- `bool EqualsObject(const Ref& other) const`: Compares underlying objects (not just pointer identity).


### **Weak Reference**

#### `template <typename T> class WeakRef`

A weak reference to an object managed by `Ref<T>`. Does not extend the object's lifetime; can be used to observe an object without preventing its destruction.

**Key features:**
- Can be constructed from a `Ref<T>` or another `WeakRef`.
- Copy/move constructors and assignment (including cross-type).
- `bool Expired() const`: True if the referenced object is destroyed.
- `Ref<T> Lock() const`: Attempts to promote to a strong reference.
- `void Reset()`: Makes the weak reference empty.
- `uint32_t UseCount() const`: Number of `Ref<T>` owners.
- Equality/inequality operators.

### **Helpers**

#### `template <typename T, typename... Args> Ref<T> CreateRef(Args&&... args)`

Creates a new reference-counted object of type `T` (which must inherit from `RefCounted`), forwarding constructor arguments, and returns a `Ref<T>`.

## File: `pointers.cpp`

This file implements the smart pointer logic, especially for `WeakRef` and the reference counting mechanism.

### **Internal Support for Weak References**

#### `class ControlBlock<T>` (Internal)

- Tracks weak references (`m_WeakCount`) to a pointer `T*`.
- Handles incrementing/decrementing weak counts and deletes itself when no references remain.

#### `class ControlBlockRegistry<T>` (Internal)

- Manages a global mapping from raw pointers to their control blocks.
- Ensures that weak reference tracking is consistent and threadsafe.
- Provides `GetControlBlock(T*)` and `RemoveControlBlock(T*)`.

### **WeakRef<T> Implementation**

- All constructors, assignment operators, and destructor manage the `ControlBlock`'s weak count.
- `Expired()` checks if the referenced object is gone.
- `Lock()` tries to acquire a strong `Ref<T>` if the object still exists.

### **Ref<T> Implementation**

- Manages increment/decrement of the reference count via `InternalAddRef()` and `InternalRelease()`.
- On final release, also updates the `ControlBlockRegistry` (so weak references are notified that the object is gone).
- Implements construction from a `WeakRef<T>`.

### **CreateRef Implementation**

- Implements the helper for creating a new managed object, enforcing that it inherits from `RefCounted`.

---

# Example Usage

```cpp
// Creating a unique pointer
auto scoped = SceneryEditorX::CreateScope<MyType>(arg1, arg2);

// Creating a reference-counted object
auto ref = SceneryEditorX::CreateRef<MyRefCountedType>(arg1, arg2);

// Creating a weak reference to a reference-counted object
SceneryEditorX::WeakRef<MyRefCountedType> weakRef = ref;

// Checking if the weak reference is still valid and locking it
if (!weakRef.Expired()) {
    auto strongRef = weakRef.Lock();
    // Use strongRef...
}
```