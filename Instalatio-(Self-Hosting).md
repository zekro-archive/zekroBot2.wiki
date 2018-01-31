### Requirements

- Node.js >= v. 3.6
- MySql Database Server

### Step-By-Step Installation

Just clone the project somewhere on your system

```
$ git clone https://github.com/zekrotja/zekroBot2
```
*If you have forked the project you need your own username and repository name obviously instead of `/zekrotja/zekroBot2`.*

Then, you need to install all npm-packages
```
$ npm install
```

After that, open up the **`config.json`** file. Enter there your bot account credentials, your User ID to set you as the host of the bot, and the MySql credentials.

Then you should set up your MySql Database for the bot.

### MySql Database Setup

Just login to a web interface like PhpMyAdmin and import the [**`zekroBot2.sql`**](https://github.com/zekroTJA/zekroBot2/blob/master/zekroBot2.sql) file you can find in the root directory of the repository, or execute the code in that file.

> Also it is recommendet to create a specific user for the bot to use this database only having permissions accessing this database. Use the following to create such a user:
```sql
GRANT USAGE ON *.* TO 'zekroBot2'@'%' IDENTIFIED BY PASSWORD PASSWORD('USER PASSWORD HERE');

GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER, CREATE TEMPORARY TABLES, EXECUTE, CREATE VIEW, SHOW VIEW, CREATE ROUTINE, ALTER ROUTINE, EVENT, TRIGGER ON `zekroBot2`.* TO 'zekroBot2'@'%';
```

After that, you can start the bot with
```
$ npm start
```