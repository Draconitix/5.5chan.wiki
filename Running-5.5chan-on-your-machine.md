# What is this?

This is a tutorial for users who want to run 5.5chan on their local machine. This is essential if you are a contributor and are helping to develop the server. Below is a comprehensive tutorial on how to clone the server, install the developer tools needed for the server, and also setup the database service and environment for the server to use.

### Note!!!

When I write something such as _folderName_ or _dbName_, please dont literally use that, replace it with the folder/database-name you will use. 

# Step 0: Development tools installation

### Libraries installation

To run the server as localhost on your computer, you need some libraries installed. These libraries are:

1. [Mongodb](https://fastdl.mongodb.org/win32/mongodb-win32-x86_64-3.0.5.zip), a database service that is noSQL.
2. [Node.js](https://nodejs.org/dist/v6.11.3/node-v6.11.3-win-x86.zip), the runtime used to run the server.
3. NPM(Node Package Manager), a package manager that installs dependencies for the server. *** NPM comes with the node.js installation. ***
4. [Redis](https://github.com/ServiceStack/redis-windows/blob/master/downloads/redis-latest.zip), a temporary cache for sessions and temporary data. This makes things faster for the client.
5. [Github Shell](https://git-scm.com/download/win), a shell used to access and manipulate remote repositories(like ours).
6. [Console 2](https://github.com/Draconitix/5.5chan/tree/master/wikiDist/pg_Running-5.5chan-on-your-machine/Console-1.5.zip), a command prompt alternative that lets you have tabs, so you don't have 5 cmd windows open at once.

After downloading all of the zip files, extract them to there own folder. Then put these folders in a memorable location on your computer. 

### Environment Variables

After installing the libraries, you need to add them to your environment variables, if you don't have any administrator privileges. 

To set your environment variables for the libraries that have been downloaded, open: 

**Control Panel -> User Accounts -> User Accounts -> Change my environment variables.**

Then edit the path variable, and add the path for each libraries executables, make a new entry for each different path. ie:

![Changing of environment vars](https://github.com/Draconitix/5.5chan/blob/master/wikiDist/pg_Running-5.5chan-on-your-machine/envVarWin.png)
![Folder with path](https://github.com/Draconitix/5.5chan/blob/master/wikiDist/pg_Running-5.5chan-on-your-machine/dirEnv.png)

# Step 0.5: Setup Mongodb

Before you can run the server, you need to setup [Mongodb](https://fastdl.mongodb.org/win32/mongodb-win32-x86_64-3.0.5.zip), and make a directory for the data stored by it. Also you have to make a config file to tell Mongodb where that directory is located, whether or not to use db auth, etc. 

### Making directory for Mongodb Database(s)

You can make a new folder somewhere and copy the path to it, or you could use the cmd/shell and run this command:

`mkdir folderName`

if you want to navigate to a certain path(folder) before hand or navigate into a newly created folder, use this command in the cmd/shell:

`cd path/to/folder`

Also, remember that the shell/cmd will display what directory you are in:

![](https://github.com/Draconitix/5.5chan/blob/master/wikiDist/pg_Running-5.5chan-on-your-machine/cmdDir.png)

### Creating configuration file for Mongodb

Once you have created the directory that will store the data from Mongodb, open up **File Explorer**. Then navigate to the directory which you have created and make a new text file.

![](https://github.com/Draconitix/5.5chan/blob/master/wikiDist/pg_Running-5.5chan-on-your-machine/txtDoc.png)

Open the text file in **Notepad** and save it as mongodb.conf.  Then you can start editing the config properties for Mongodb. The code for the config file should look like so:

![](https://github.com/Draconitix/5.5chan/blob/master/wikiDist/pg_Running-5.5chan-on-your-machine/mongodConf.png)

Most likely you won't have admin privileges, so the _dbPath_ would be the path to the directory you made for the Mongodb database(s).

# Step 1: Setting up the server

### Cloning server from repository

To get the files for the server, we need to clone the files from the repository. To do this, we must use the git shell. Open the **Git Bash**. Make sure you are in the directory you want to be in before you clone the repository(example):

![](https://github.com/Draconitix/5.5chan/blob/master/wikiDist/pg_Running-5.5chan-on-your-machine/cmdDir.png)

To clone the repository(server) type in this command in the git shell:

`git clone https://github.com/Draconitix/5.5chan.git`

### Creating server environment

Before we can run the server, we need to make the environment for it. Essentially you are making a _.env_ file in your cloned repository. The server uses 6 different variables from the environment:

`DB_URI = mongodb://localhost:27017/dbName`

`SESSION_KEY = 3ncrypt3dk3y`

`REDIS_HOST = 127.0.0.1`

`REDIS_PORT = 6379`

`COOKIE_MAXAGE = 259200000`

`SECRET_KEY = 99AA22FE33RG43`


