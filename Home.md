# 🌍 Ditto WIKI

## Getting Started
We recommend that you use Docker to setup ditto:

1. Install docker (http://www.docker.com/community-edition)
2. Build the docker image: `docker build --no-cache=true -t dittoImage .` 
3. Create a docker container: `docker run --name ditto -i -v /var/lib/mysql -t -p 8080:80 dittoImage /bin/bash`. This should take you inside the docker container.
4. Change the password for the mysql root user: 
        a.      Log in to MySQL: `mysql` 
        b.      `SET PASSWORD FOR root = newPassword`
        c.      Exit MySQL: `exit`
        d.      Change the ditto configuration file: `cd /home/ditto/resources/`
                Edit line 3 of the config.ini file with your new password.
5. Quit the initial docker session: `exit`



[Apache Settings](https://github.com/FemiAw/ditto/wiki/Apache-Settings) <br>
Go here for instructions on how to set up apache without using Docker <br>
<br>
[Troubleshooting](https://github.com/FemiAw/ditto/wiki/Troubleshooting) <br>
Go here if you are having problems installing using Docker.<br>
