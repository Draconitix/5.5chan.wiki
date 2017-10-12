This is a tutorial for users who want to run 5.5chan on their local machine. This is essential if you are a contributor and are helping to develop the server. Below is a comprehensive tutorial on how to clone the server, install the developer tools needed for the server, and also setup the database service and environment for the server to use.

### Note!!!

When I write something such as _folderName_ or _dbName_, please dont literally use that, replace it with the folder/database-name you will use. 

# Step 0: Development tools installation

To install all of the developer tools for our server, make a folder in which you want the libraries to be installed. Then copy the code for the bat file in the repository. Open a code editor, or notepad. Paste the code and save it as:

`fileName.bat`

In *Windows Explorer* copy the path to the folder which you just created. Run the bat file, and paste the path in the cmd shell and press enter. Then confirm the directory is the directory you want to use.

```bash
What directory would you like to store the libraries in(Do not put slash at end)?
C:/Users/Username/webDevDocs/libraries/

Are you sure C:/Users/Username/webDevDocs/libraries/ is the directory you want to store the libraries in? Type yes or no.
yes
```

Then, the bat file will install the libraries needed for the server, and add them to your path. This allows you to access the cmd window and use the libraries:

```bash
Microsoft Windows [Version 10.0.15063]
(c) 2017 Microsoft Corporation. All rights reserved.

C:\Users\ThatOneGuy>node -v
v8.6.0
C:\Users\ThatOneGuy>|
```

Now all of the libraries are installed.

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

```environment
DB_URI = mongodb://localhost:27017/dbName

SESSION_KEY = 3ncrypt3dk3y

REDIS_HOST = 127.0.0.1

REDIS_PORT = 6379

COOKIE_MAXAGE = 259200000

SECRET_KEY = 99AA22FE33RG43
```


