One of the "libraries" we implemented was a collection of classes which allow for C++-style access to lower level streams (really just sockets) and serialization to and from them.

## Streams

### The `Stream` interface

The main interface is the `Stream` interface, which provides an interface for sending and receiving from a stream.
The functions are:
+ `char* receive(size_t& size, bool force_size=true)`: this receives an (allocated) array of characters from the stream.
If `force_size` is set to true then it ensures that exactly `size` characters are received, and blocks until they are all received.
Otherwise, `size` is altered to reflect the actual number of bytes received.
    + `nullptr` is returned if `force_size` is `false` and the stream receives 0 bytes (usually denoting a disconnection).
    A `std::ios_base::failure` exception is thrown if an error is encountered while receiving or if no bytes are received and `force_size` is set.

+ `char* receive(size_t&& size)`: this is almost equivalent to the `receive` above, but since `size` cannot be altered, `force_size` is implied.

+ `template <typename T> T receive()`: this returns a primitive of type `T` read from the stream.
It is like calling `*(T*)receive(sizeof(T))`, but does no unnecessary allocations.
(In short it just force reads the next `sizeof(T)` bytes from the stream and returns them as a type `T`).

+ `void send(void* data, size_t size)`: sends `size` bytes of the memory pointed to by `data` through the stream.
     + If all goes as expected, the function returns nothing. Otherwise a `std::ios_base::failure` exception is thrown.

+ `void close()`: closes the stream. This is called by the destructor.

### The `TCPSocket` Class

The `TCPSocket` is an implementation of `Stream` which is used for TCP sockets.
It provides the following member functions (all these functions throw `std::ios_base::failure` upon an error):

+ (Constructor) `TCPSocket(const char* ip, int port=0)`: constructs a `TCPSocket` whose IP address and port are the arguments provided.
Instead of a `const char*` a `std::string` can be passed as well.
If `port` is less than or equal to `0`, then the socket is not bound.

+ (Constructor) `TCPSocket(const char* ip, int port, const char* dest_ip, int dest_port)`: constructs a `TCPSocket` whose IP address and port are `ip` and `port` respectively and attempt
s to connect with the TCP socket whose IP and port are `dest_ip` and `dest_port` respectively.
If `port` is less than or equal to `0`, then the socket is not bound.

+ `void listening(int buffer)`: calls C's `listen` function with `buffer`.

+ `TCPSocket accept_connection()`: Accepts an incoming connection and returns a `TCPSocket` which refers to the connected socket.

+ `void connect_to(const char* ip, int port)`: Connects to a remote TCP socket with the respective address (can also pass a `std::string` instead of a `char*`).

## Serialization

The method for serialization is delegated to two type of classes: the `Serializer` class and the "`Serializable`" class. 
The `Serializer` class has the following methods:

+ (Constructor) `Serializer()`: constructs a `Serializer` (you shouldn't have a need for this)

+ `Serializer& operator()(Stream* s)`: This sets the current stream which the `Serializer` outputs to.
The function returns a reference to the calling object, allowing you to chain function calls.

+ `Stream* stream()`: returns a pointer to the current `Stream` in use.

The `Serializable` class is not an actual class but instead refers to a collection of classes which implements the necessary methods to serialize and deserialize.
`Serializable` classes must overload the bitwise shift operators (`<<` and `>>`) between themselves and a `Serializer` instance, that is for a class `SerializableClass` to be considered serializable the following operators must be overloaded:

+ The serialization method: `Serializer& operator<<(Serializer& s, SerializableClass sc)`
+ The deserialization method: `Serializer& operator>>(Serializer& s, SerializableClass& sc)`

The serialization method must somehow serialize the object into the `Stream` stored in `s` in a way that the deserialization can recover.
Fortunately we have already implemented serialization and deserialization for the following datatypes:

+ Primitives: given a primitive `p`, it simply calls `s.stream()->send(&p, sizeof(p))`

+ `misc::array`s: this will serialize by writing the number of elements in the array and then iterating over them and serializing them.

+ `std::vector`s: this does the same as `misc::array`, so you can technically serialize a `misc::array` and deserialize it as a `std::vector`.

+ `std::string`: this writes the length of the string and then the characters, so you can technically serialize a string and then deserialize a `misc::array<char>` (or a vector).

If you attempt to serialize a pointer, it will simply derefence the pointer and attempt to serialize that.
If you attempt to deserialize a pointer, if it is `null` then memory for the pointer is allocated (so if you pass a pointer of type `T*& p`, it will set `p = new T()`, so a `Serializable` object should have a default constructor).
Then it attempts to deserialize into the dereferenced pointer (`s >> *p`).

An issue should be apparent now, let's say you want to serialize/deserialize a `char*`, say you have:

```cpp
char* p = "Hello, world!";
serializer << p;
```

What will happen is `p` will be dereferenced and then serialized, so only the character `H` will be serialized.
This should make sense because unless `serializer` knows how much memory to serialize it can't serialize from a pointer.
So we also provide a struct `SerializablePointer` which has two fields: `pointer` and `size`.
So you can serialize `p` like so:

```cpp
serializer << SerializablePointer(p, strlen(p));
```

Actually a better way would be to serialize like so:

```cpp
serializer << strlen(p) << SerializablePointer(p, strlen(p));
```

Since this serializes the length of the string first and then the string itself, so you can deserialize it like so:

```cpp
char* p;
size_t length;
serializable >> length >> SerializablePointer(p, length).allocate();
```

What this is first deserializes the length of the string, and then deserializes `length` bytes into the pointer `p`.
The member function `.allocate()` sets `p` to point to an array of length `length` (`p = new T[length]`), and then returns a reference to itself.
If you pass `true` to `allocate` it performs a check to check if the pointer is `null` and only allocates if this is the case.
By default this check does not occur and memory is allocated no matter what.

Now, notice the object `serializable`, it is a thread-local global object of type `Serializer` for exactly this purpose.
You shouldn't ever have to create another instance of the `Serializer` class (we didn't make `Serializer` a singleton since there's no real reason to).

Let's create an example class to serialize:

```cpp
struct SerializableClass {
    int array_len;    // The length of the array on the next line
    int* int_array;
    std::vector<std::string> vec;
}
```

We can implement serialization and deserialization like so:

```cpp
Serializer& operator<<(Serializer& s, const SerializableClass sc) {
    return s << sc.array_len << SerializablePointer(sc.int_array, sc.array_len) << sc.vec;
}

Serializer& operator>>(Serializer& s, SerializableClass& sc) {
    return s >> sc.array_len >> SerializablePointer(sc.int_array, sc.array_len).allocate() >> sc.vec;
}
```

So all in all we may have a function that does something like:

```cpp
TCPSocket sock = TCPSocket("127.0.0.1", 0, "127.0.0.1", 6789);    // Create a TCPSocket whose IP is 127.0.0.1 and connects to 127.0.0.1:6789

SerializableClass sc;
serializer(sock) >> sc;    // Binds the serializer object to the sock stream and deserializes into sc
```