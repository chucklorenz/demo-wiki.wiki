##Introduction  
The Adapt authoring tool is a node app that provides a user interface to the Adapt framework.  

This version of instructions contains only the essential details. [A more detailed set of installation instructions is also provided.](Home) If you need assistance troubleshooting, consult the Adapt community's <a href="" target="_blank">Technical Discussion Forum</a>.  

____________


The authoring tool will not run without the following:
* git <a href="http://git-scm.com/downloads" target="_blank">git-scm.com/downloads</a>
* Node.js <a href="http://nodejs.org/" target="_blank">nodejs.org</a>
* grunt-cli <a href="http://gruntjs.com/" target="_blank">gruntjs.com/getting-started</a>
* adapt-cli <a href="https://github.com/adaptlearning/adapt-cli" target="_blank">github.com/adaptlearning/adapt-cli</a>
* MongoDB <a href="http://docs.mongodb.org/manual/" target="_blank">docs.mongodb.org/manual</a>

The following is optional, but can be used to provide thumbnails for image and video assets:
* FFmpeg <a href="https://www.ffmpeg.org/index.html" target="_blank">www.ffmpeg.org/index.html</a>

**The node version required by the authoring tool is v0.10.33.**
It is likely that other versions will be acceptable in the future, but not today. 

Node version managers, such as [nodist (Windows)](https://github.com/marcelklehr/nodist) or [nvm (OS X, Linux)](https://github.com/creationix/nvm), make it easy to switch between versions of node. It is recommended that you use one. Follow their instructions to install and to load node v0.10.33.  

If you prefer not to use a version manager, the <a href="https://github.com/joyent/node/wiki/Community" target="_blank">community wiki of Node.js</a> provides <a href="https://github.com/joyent/node/wiki/Installation" target="_blank">installation instructions for various operating systems</a> and <a href="https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager" target="_blank">various package managers</a>.

##Install Guides  
| software |download  |installation  |
|:---|:---|:---|
|git |<a href="http://git-scm.com/downloads" target="_blank">git-scm.com/downloads</a>  |  |
|<a href="http://nodejs.org/" target="_blank">Node.js</a>|  |<a href="https://github.com/joyent/node/wiki/Installation" target="_blank">installation instructions for various operating systems</a>  |
|<a href="https://github.com/marcelklehr/nodist" target="_blank">Nodist</a>|  |  |
|<a href="https://github.com/creationix/nvm" target="_blank">NVM</a>|  |  |
|npm  |  |  |
|MongoDB  |  |<a href="http://docs.mongodb.org/manual/" target="_blank">docs.mongodb.org/manual</a>  |
|RoboMongo  |  |  |
|FFmpeg  |  |  |
|grunt-cli  |  |<a href="http://gruntjs.com/" target="_blank">gruntjs.com/getting-started</a>  |
|adapt-cli  |<a href="https://github.com/adaptlearning/adapt-cli" target="_blank">github.com/adaptlearning/adapt-cli</a>  |  |
|adapt_authoring  |  |  |

##1. Install Prerequisites  

For convenience...  
`git --version`  
`node -v`  
`nodist -v`  
`nvm --version`  
`npm -v`  
`ffmpeg -version`  
`mongod --version`  
`grunt --version`  
`adapt --version`  


###Install FFmpeg
*Using FFmpeg with the authoring tool is not required, but it will produce nice thumbnails for the images and video assets you upload to the tool.*

[Installing FFmpeg in Windows](installing-ffmpeg#win).  
[Installing FFmpeg in OS X](installing-ffmpeg#mac).  
[Installing FFmpeg in Ubuntu](installing-ffmpeg#ubu).  

###Install the Grunt and Adapt Command Line Tools

To install:  
`npm install -g grunt-cli`  
`npm install -g adapt-cli`  
Including the `-g` tells npm to install the CLI globally. That means you will be able to issue commands to these programs no matter what folder is your current working directory. If the command fails, try [running it again with elevated permissions](Just-Enough-Command-Line-for-Installing#elev-perm). 

###Install MongoDB
*User profiles, course content, etc., is stored in MongoDB.* 

<a href="http://docs.mongodb.org/manual/installation/#installation-guides" target="_blank">MongoDB Installation Guides</a>  
>**Tip:**  
>System administrators might find <a href="" target="_blank">Robomongo</a> helpful. Adapt core developers have.

##<a name="2"></a>2. Clone the Adapt_Authoring Project
  
> **Note:**
> Although it is usual to copy the Master branch of repositories on GitHub, the authoring tool is still in pre-release development and testing. The Develop branch is currently the default branch. That's the branch you want and will get using the `git clone` command below.

 run the following command.  
`git clone https://github.com/adaptlearning/adapt_authoring.git`

##<a name="3"></a>3. Run the Install Script

It is essential that you verify that the MongoDB service has started and is running. Installation will fail if the MongoDB service has stopped.

[Navigate to the folder][cmd-line] where you copied the adapt_authoring project and run the following command:  
`npm install`  
Be patient; it can take a few minutes to complete. If any error occurs, read the output. Determine if you forgot to install one of the prerequisites or if one failed to install properly. If you need assistance troubleshooting, consult the Adapt community's <a href="" target="_blank">Technical Discussion Forum</a>. If this script completes successfully, you get to run the install script. 

The final script will help you configure the authoring tool. Most configuration questions will appear with a default answer already in place. And most times you can just accept the default values by pressing the Enter key. The only input you are required to provide are an email address and password for the super user account. (The questions about the super user account is not the same as the SMTP service or the master tenant.) The super user's email address and password will be used to login to the authoring tool. 
>**Note:**  
>FFmpeg is not used by default. When the question "Will ffmpeg be used?" N for no will appear as the default. If FFmpeg is installed and you want to use it, type Y before pressing the Enter key.

>**Note:**  
>In the future the authoring tool will be able to send notifications via e-mail. Configuration questions will ask about SMTP service, SMTP username, SMTP password, and Sender email address. Because this is not yet functioning, your responses have no impact. Accept the default of "none" for the SMTP service and leave the others blank.  

[Run the following command.][cmd-line]  
`node install`  

If all goes well, you'll receive the following message:  
`Done, without errors.`  
And you'll be instructed to  
`Run the command 'node server' (or 'foreman start' if using heroku toolbelt) to start your instance.`  

##<a name="4"></a>4. Run the Application
First you're going to start the web server that comes with Node; and then you're going to use a browser to access the authoring tool.

1. [Run the following command.][cmd-line] 
`node server`  
As the server starts, it will report in the terminal:  
`Server started listening on port 5000`  
If your server is listening on a different port, take note of it.
(To stop the server, make the terminal the active window, then [press Ctrl+C](Just-Enough-Command-Line-for-Installing#ctrl-c).)

2. Now open your favorite (standards compliant) web browser. In the address bar type:   
`localhost:5000` (If your server is listening on a different port, substitute that number for 5000.)    
Press Enter.

When the login page appears, enter the super user's e-mail address and password. 
