## Requirements

- Git
- Node.js >= v. 3.6
- NPM
- MySql Database Server
- screen *(recommendet)*

---

## Installation with `start.bash` script

1. Download the [**`start.bash`**](https://github.com/zekroTJA/zekroBot2/blob/dev/start.bash) script and put it in the direction you want to install the bot in:  
```
$ wget https://raw.githubusercontent.com/zekroTJA/zekroBot2/dev/start.bash
```

2. Execute the script with
```
$ bash start.bash
```

Then, the script will automatically download the repository into the scripts folder, checkout into dev branch, install node modules and generate config, which will be opened after setup to enter your preferences and credentials.

After that, you can start the bot with
```
$ bash start.bash
```

The script will look for updates in the dev repository and will automatically download them at each start of the bot.
The bot will be run in an automatically generated loop script running in a screen session, which can be also resumed and stopped with the script.

Get more information using `--help` argument:
```
$ bash start.bash --help
```


## Step-by-step manual installation 

1. Clone the repository with  
```
$ git clone https://github.com/zekroTJA/zekroBot2
```

2. Checkout to dev branch 
```
$ git checkout dev
```

3. Install required node modules
```
$ npm install
```

4. Start the bot for generating config. This will throw an error, that the config file could not be loaded. Just ignore that and edit the config with your editor.  
```
$ npm start && nano config.json
```  
> If you are using an other editor, use this instead of `nano` of course.

5. Start the bot with
```
$ npm start
```

If you want to start the bot in a screen process, you need t oinstall screen first, if not installed:
```
$ apt install screen
```

Then, you should also create a loop script, which restarts the bot if it loses connection or crashes unexpectedly:
> File: `run.sh`
```bash
#!/bin/bash

while true; do
    npm start
done
```
Then, start the script in screen with
```
$ screen -L -S zekroBot bash run.bash
```
> `-L` creates a file named `screenlog.0` which logs the output of the screen and `-S` sets the name of the screen to use for resuming and stopping the screen.

---

## MySql Database Setup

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