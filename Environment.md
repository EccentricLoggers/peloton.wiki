### Prologue 

This page contains information that is intended to help start hacking on Peloton. It covers a wide set of topics related to software development, like development environment, debugging, version control etc. We are only attempting to provide biased suggestions that we think are invaluable for low-level software development. Feel free to deviate from them in case you are comfortable with other tools that solve similar problems.

## Operating System

We prefer the `Linux` OS for development and testing. You can use any other OS for development as long as your modified source code can be built and run on Linux. 

In case you are a `Mac OS` or `Windows` user, we encourage you to consider using `Virtual Box` and `Vagrant`. `Virtual Box` is a hypervisor for x86 computers, and `Vagrant` is a tool for sharing easy to configure virtual development environments. More information is available [here](https://github.com/cmu-db/peloton/wiki/Installation). 

## Language

We are developing Peloton in `C++`. In particular, we are following the `C++11` standard. [Here's](http://en.cppreference.com/w/) a succinct reference for the language. C++ provides a lot of leeway in DBMS development compared to other high-level languages. It has several features that can simplify your life.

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
