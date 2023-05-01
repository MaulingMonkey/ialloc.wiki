C, C++, and Rust all treat zero sized allocations differently.

Note that zero-sized types are common in Rust (`()`, `[T; 0]`, etc.) whereas C and C++ mandate `sizeof(T) >= 1`, making zero-sized types much rarer in those languages.  Additionally, Rust zero-sized allocations are typically represented as a non-unique dangling pointer, whereas C++ gives them *unique* (non-dereferenceable, but perhaps memory-consuming) non-null pointers (on success), whereas C might happily `nullptr` even for "success".
