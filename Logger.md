## Quick start to logging
##### First log
```c++
#include "zupply.hpp" // as usual, include the header
using namespace zz;
...
int main(int argc, char** argv)
{
    auto logger = log::get_logger("default");
    logger->info("Welcome to zupply logger!");
}
```
##### Output
```
[15/09/14 19:26:56.983][T129][default][INFO] Welcome to zupply logger!
```

##### Log more in one line
Loggers support three logging styles for convenience.

1. c++ stream style
```c++
logger->info() << 1 << ". This is " << "c++ stream style" << "chained log. " << "support not only strings.";
```
```

```

```c++
// c++ stream style variant
logger->debug(2) << ". This is a variant style" << " you can chain lots of stuff " << 2.333 << " directly";
// python style
logger->info("{}. Python style need a format string. For example: {}, {}, {}", 3, -0.5, 999, "{} specifier is used as placeholder");
```



## Story behind the logging module
Logging system is the fundamental module in each project as long as you want to log something, whatever it is.
The more you use it, the stronger feeling you have that basic fprintf() or iostream is not enough.

#### What a logger should do
- Filter logging levels. For instance, You don't want debug messages in release mode. 
- Formatting. Process various kind of data type internally, like int, float, etc...
- Attributing. Add timestamps, logging level, application name, etc.
- Buffering. Using internal buffering techniques to speed up.
- Work as an agent. Should be able to control files, streams without specific instructions.

#### Principles in designing zupply logger in c++
- *Simple*. Users should only care about what to log, loggers take care of the rest.
- *Convenient*. Loggers should support formatting, as well as chain input.
- *Highly configurable*. Easy to config by built-in functions and more importantly, configuration file, such that you can control log output without touching the code.
- *Hit the point*. Loggers should support a basic feature which allow user to log message into multiple outputs simultaneously. Unfortunately, many logging libraries bind each logger to single output.
- *Always available*. Treat loggers as resources, when you need it, go get it.
- *Flexible*. We can have multiple loggers 
- *Thread-safe*. Either using lock or lock-free mechanics to synchronize among threads.

#### Design
