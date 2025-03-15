# Wiki Terlang(dev mode)
> This wiki is for those who want to hack Ter/Terlang and implement their own implementations in the language.

---

## Add a new built-in function
Assuming you are going to add a new built-in function named: `helloworld()` that when called in the script displays the message: `Hello, World!` in the terminal.

### 1. Create a new class in the file: `./terlang/src/Builtin.hpp`
> Add the class (with initials in capital letters) and inherit publicly from `Callable` and add the member functions as shown in the example below.
```cpp
class HelloWorld : public Callable {
public:
int arity() override;
std::any call(Interpreter &interpreter, std::vector<std::any> arguments) override;
std::string toString() override;
}; 
```

### 2. Now create the execution in `./terlang/src/Builtin.cpp`
> In `arity()` return the number of arguments that your function needs to receive, in the case of `helloworld()` there are no arguments, therefore, `return 0`:
```cpp
// ------ HelloWorld -----------
int HelloWorld::arity(){
return 0;
}

std::any HelloWorld::call(Interpreter &interpreter, std::vector<std::any> arguments){
if(arguments.size() > (size_t)arity() && interpreter.global != nullptr){
builtinError("exec");
}

std::string hello = "Hello, World!";

return std::any_cast<std::string>(hello); }

std::string HelloWorld::toString(){
return "<function builtin>";
}
```
> Put the logic in `call()` and always return with `std::any_cast`, if there is no return, return empty, example: `return std::any_cast<std::string>(std::string{});`. The other information follows the pattern of this example.

### 3. Now in the file: `./terlang/src/BuiltinFactory.cpp` add to `builtinFactory` and `builtinNames`:
```cpp
// Add to unordered map: builtinFactory
{typeid(std::shared_ptr<HelloWorld>), [](){ return std::make_shared<HelloWorld>(); }}

// Add to unordered map: builtinNames
{"helloworld", typeid(std::shared_ptr<HelloWorld>)}
```

Recompile and test with the generated binary.

After creating a test file, e.g. `helloworld.ter`, add this:
```cpp
auto hello = helloworld()
output(hello)
```
And run: `ter helloworld.ter` you should see the phrase: `Hello, World!`.