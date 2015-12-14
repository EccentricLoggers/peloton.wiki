## Prologue 

This page contains information that is intended to help start hacking on Peloton. It covers a wide set of topics related to software development, like development environment, debugging, version control etc. We are only attempting to provide biased suggestions that we think are invaluable for low-level software development. Feel free to deviate from them in case you are comfortable with other tools that solve similar problems. Special thanks to `Florian Funke`. This guide is heavily inspired by a similar one written by him.

## Operating System

We prefer the `Linux` OS for development and testing. You can use any other OS for development as long as your modified source code can be built and run on Linux. 

In case you are a `Mac OS` or `Windows` user, we encourage you to consider using `Virtual Box` and `Vagrant`. `Virtual Box` is a hypervisor for x86 computers, and `Vagrant` is a tool for sharing easy to configure virtual development environments. More information is available [here](https://github.com/cmu-db/peloton/wiki/Installation). 

## Language

We are developing Peloton in `C++`. In particular, we are following the `C++11` standard. C++ provides a lot of leeway in DBMS development compared to other high-level languages. For instance, it supports both manual and automated memory management, varied styles of programming, stronger type checking, different kinds of polymorphism etc. 

Here's a list of useful references : 

1. [CPP Reference](http://en.cppreference.com/w/cpp) is an online reference of the powerful `Standard Template Library` (STL).
2. [C++ FAQ](https://isocpp.org/faq) covers a lots of topics.

Here's a list of C++11 features that you might want to make use of:

1. `auto` type inference
2. Range-based `for` loops
3. Smart pointers, in particular `unique_ptr`.
4. STL data structures, such as `unordered_set`, `unordered_map`, etc.
5. Threads, deleted member functions, lambdas, etc.

## Comments, Formatting, and Libraries

Please **comment** your code. Comment all the class definitions, non-trivial member functions and variables, and all the steps in your algorithms. [Here's](https://github.com/cmu-db/peloton/blob/master/src/backend/storage/tile.h) an example.  

We follow the [Google C++ style guide](https://google.github.io/styleguide/cppguide.html). As they mention in that guide, these rules exist to keep the code base manageable while still allowing coders to use C++ language features productively.
Make sure that you follow the [naming rules](https://google.github.io/styleguide/cppguide.html#General_Naming_Rules). For instance, use `class UpperCaseCamelCase` for type names, `int lower_case_with_underscores` for variable/method/function names.

Please refrain from using any libraries other than the `STL` (and `googletest` for unit testing) without contacting me.
 
## Directory Structure

Organize source code files into relevant folders based on their functionality. Separate binary files from source files, and production code from testing code. 

In general, the `src` directory contains all the production code, the `test` directory contains all the testing code, and the `build` directory contains all the built binary files. Within the `src` directory, the `src/backend` directory contains all the Peloton files, while the `src/postgres` directory contains all the Postgres files. Within the Peloton directory, `src/backend/storage' contains files related to our storage engine, while `src/backend/index` contains files related to the auxiliary access structures.

These tools are installed by the `Vagrantfile`.

 * eclipse-4.4 [Eclipse Luna](http://difusal.blogspot.com/2014/07/how-to-install-eclipse-luna-44-on-ubuntu.html)
 * tmux [Terminal Multiplexer](https://tmux.github.io/)
 * zsh  [Z Shell](http://www.zsh.org/)

### Environment Setup

We use `Eclipse` for development. First, install the [EGit plug-in](https://www.eclipse.org/egit/?gclid) that enables Eclipse to work with Git repositories.

1.  Create a new workspace for Eclipse (if necessary).

2.  Select `File -> Import -> Git -> Projects` from Git.

3.  When the next panel comes up, click the `Clone` button. In the next window, enter the path to the Github repository into the URI field at Location: `git@github.com:cmu-db/peloton.git`. Then, click `Next`.

4.  In the next panel you can select which branches you wish to clone from the remote repository. You most likely only need to clone the `master` branch. Then, click `Next`.
    
5.  Select the location on your local machine where you wish to store your cloned repository. You can leave the other defaults. Then, click `Finish`.
    
6.  It will now begin to pull down the repository. Once it’s finished, select `peloton`. Then, click `Next`.
    
7.  In the next panel, select the `Import Existing Projects` option at the top. Then, click `Next`.
    
8.  In the next page, select the `peloton` checkbox. Click `Finish`. Have fun hacking !
