# C++ Examples ⚡

Welcome to the C++ examples directory! C++ is a powerful, performance-oriented programming language.

## Running C++ Code

### Prerequisites
- Install a C++ compiler:
  - **Windows**: Visual Studio or MinGW
  - **macOS**: Xcode command line tools (`xcode-select --install`)
  - **Linux**: GCC (`sudo apt install g++` on Ubuntu)

### How to Run
```bash
# Navigate to this directory
cd examples/cpp

# Compile the C++ file
g++ -o hello-world hello-world.cpp

# Run the compiled executable
./hello-world
```

## Expected Output
```
Hello, World!
Welcome to Open Source Playground! 🎮
```

## More Examples

- `stl_containers.cpp` - shows `vector`, `map`, `set` and `queue` from the standard library

```bash
g++ -std=c++17 -o stl_containers.out stl_containers.cpp
./stl_containers.out
```

## Contributing C++ Examples

Feel free to add more C++ examples! Some ideas:
- Simple calculator with functions
- Basic class and object examples
- Pointer and reference demonstrations
- STL container usage (vector, map, etc.)
- Basic algorithms

### Code Style Guidelines
- Use meaningful variable and function names
- Add comments explaining complex logic
- Use modern C++ features (C++11 and later)
- Follow consistent indentation
- Include necessary headers

### Compilation Tips
- Use `-std=c++17` flag for modern C++ features
- Add `-Wall` for helpful warnings during development

Happy coding! 🎉