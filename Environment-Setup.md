### Recommended Tools
 
 * eclipse-4.4 [Eclipse Luna](http://difusal.blogspot.com/2014/07/how-to-install-eclipse-luna-44-on-ubuntu.html)
 * tmux [Terminal Multiplexer](https://tmux.github.io/)
 * zsh  [Z Shell](http://www.zsh.org/)


### Environment Setup

We use `Eclipse` for our development. The following instructions assume that you have installed `EGit plug-in` to enable Eclipse to work with Git repositories and have correctly configured your `SSH keys` in Github to enable passwordless access.

1.  Create a new workspace for Eclipse (if necessary)

2.  Select `File -> Import -> Git -> Projects` from Git.

3.  When the next panel comes up, click the `Clone` button.  
    In the next window, enter the path to the Github repository  
    into the URI field at Location: `git@github.com:cmu-db/peloton.git`.  
    Click Next.

4.  In the next panel you can `select which branches you wish to clone`  
    from the remote repository.  
    You most likely only need to clone master.  
    Click Next.
    
5.  Select the location on your local machine where you wish to store  
    your cloned repository.  
    You can leave the other defaults.  
    Click Finish.
    
6.  It will now begin to pull down the repository.  
    Once it’s finished, `select peloton`.  
    Click Next.
    
7.  In the next panel, select the `Import Existing Projects` option at the top  
    Click Next.
    
8.  In the next page, `check the peloton checkbox`  
    Click Finish.


### Source Code Formatting

The following steps will configure Eclipse to use the default formatting specifications for peloton.

1.  Open the peloton project in Eclipse.

2.  Navigate to `Project -> Properties -> C/C++ General.`

3.  Click the `Formatter` option in the left-hand menu.  
    Select the `Enable project-specific settings` checkbox at the top.  
    Click the Import button.  
    Select the `eclipse-cpp-google-style.xm` file in `third_party/eclipse` directory.


### Remote Access to Peloton

The following will configure Peloton to accept remote access.

1. Add a new rule to `$DB_DIR/pg_hba.conf` to allow remote connection from certain hosts, ex:

   `host all all 192.168.0.0/24 trust`

   The above rule would grant access right to the hosts from `192.168.0.0/24`.

2. Modify one of the connection settings in `postgresql.conf`. 

   `listen_addresses = '*'`
   
   You can find this at Connections and Authentication section.

