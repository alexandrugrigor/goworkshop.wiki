# Setting up your environment.
This page covers the setup on 3 Operating Systems:
* [Ubuntu](#ubuntu)
* [Windows](#windows)
* [Mac](#mac)

If you did the environment setup on any other OS a contribution to this page will be appreciated.

## Ubuntu
### 1. Download & install golang
Golang can be downloaded from the official golang page: https://golang.org/dl/  
Please select the appropriate distribution based on your OS architecture:
   1. x86-64: [go1.9.4.linux-amd64.tar.gz](https://dl.google.com/go/go1.9.4.linux-amd64.tar.gz)
   1. x86: [go1.9.4.linux-386.tar.gz](https://dl.google.com/go/go1.9.4.linux-386.tar.gz)  

After downloading the archive, extract it into `usr/local`. For example (may be required to run this command with sudo): 
```sh
tar -C /usr/local -xzf go1.9.4.linux-amd64.tar.gz
```
After downloading and extracting Go. You will have to add Go to your path. You can do so by editing your `$HOME/.profile` file and add the following line: `export PATH=$PATH:/usr/local/go/bin`.  

Check that Go is installed correctly by running a hello world program.  


### 2. Install Visual Studio Go
### 3. Download git
## Windows
## Mac