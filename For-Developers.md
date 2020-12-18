
For those who would like to use this code for their own purposes, I will explain what works here and how.
***
### Configuration.json 
To avoid publishing my secret bot token and data to connect to the mysql server, i added a configuration file.json in .gitignore, however here is its JSON structure
```json
{
    "token":"Discord Bot Token",
    "mysql":{
        "host":"host",
        "user":"user",
        "password":"pass",
        "database":"database name"
    },
    "port":8888
}
```
### List of packages used: 
* body-parser 
* discord.js
* express
* multer
* mysql2-async
* socket.io

### Files, Exports, Functions
`./Discord/Process.js` this is a module that helps you establish a more convenient interaction with discord. To connect to Discord, use the apply function, and all the executing code that is associated with YOU will be located in the Callback, as it is done in index.js
* bot - [Discord.JS Client](https://discord.js.org/#/docs/main/stable/class/Client)
* guilds - [Collection](https://discord.js.org/#/docs/collection/master/class/Collection)<[Snowflake](https://discord.js.org/#/docs/main/stable/typedef/Snowflake), [Guild](https://discord.js.org/#/docs/main/stable/class/Guild)>
* users - [Collection](https://discord.js.org/#/docs/collection/master/class/Collection)<[Snowflake](https://discord.js.org/#/docs/main/stable/typedef/Snowflake),[User](https://discord.js.org/#/docs/main/stable/class/User)>
* channels - [Collection](https://discord.js.org/#/docs/collection/master/class/Collection)<[Snowflake](https://discord.js.org/#/docs/main/stable/typedef/Snowflake),[Channel](https://discord.js.org/#/docs/main/stable/class/Channel)>

`./Mysql/ProcessSql.js` A module that establishes communication with the MySQL server. In addition to convenient functions for getting the server ID, a list of server data, or data about one particular server, there are such convenient methods as `query`, which executes a query to the MySQL server, or `format`, a link to a function from __mysql2__ for formatting an SQL query
