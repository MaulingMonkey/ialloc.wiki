Competing allocator traits / possible interop targets:
* <code>[core](https://doc.rust-lang.org/core/)::[alloc](https://doc.rust-lang.org/core/alloc/)::[Allocator](https://doc.rust-lang.org/core/alloc/trait.Allocator.html)</code> (nightly!)
* <code>[core](https://doc.rust-lang.org/core/)::[alloc](https://doc.rust-lang.org/core/alloc/)::[GlobalAlloc](https://doc.rust-lang.org/core/alloc/trait.GlobalAlloc.html)</code>
* <code>[loca](https://docs.rs/loca/0.7/)::[Alloc](https://docs.rs/loca/0.7/loca/trait.Alloc.html)</code>

Container stuff:
* <code>[triomphe](https://docs.rs/triomphe/latest/triomphe/struct.ThinArc.html)::{Arc, ThinArc, ...}</code>
