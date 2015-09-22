##Generic

1. Generics is the capability to parameterize types. With it you can define a class or a
method with generic types that can be replaced with concrete types by the compiler.
2. The key benefit of generics is to enable errors to be detected at compile time rather
than at runtime.
3. A generic class or method permits you to specify allowable types of objects that the
class or method may work with. If you attempt to use the class or method with an
incompatible object, the compiler can detect the errors.
4. A generic type defined in a class, interface, or a static method is called a formal
generic type, which can be replaced later with an actual concrete type. Replacing a
generic type is called a generic instantiation.
5. A generic class such as ArrayList used without a type parameter is called a raw
type. Use of raw type is allowed for backward compatibility with the earlier versions
of Java.
6. A wildcard generic type has three forms: ?, ? extends T, or ? super T, where T is
a generic type. The first form, ?, called an unbounded wildcard, is the same as ?
extends Object. The second form, ? extends T, called a bounded wildcard, represents
T or an unknown subtype of T. The third form, ? super T, called a lower
bound wildcard, denotes T or an unknown supertype of T.
7. Generics are implemented using an approach called type erasure. The compiler uses
the generic type information to compile the code but erases it afterward. So the
generic information is not available at runtime. This approach enables the generic
code to be backward compatible with the legacy code that uses raw types.
8. You cannot create an instance using a generic type parameter.
9. You cannot create an array using a generic type parameter.
10. You cannot use a generic type parameter of a class in a static context.
11. Generic type parameters cannot be used in exception classes.