## Database

```
sudo apt-get install postgresql-9.5 postgresql-contrib-9.5
```

```
sudo service postgresql start
```

```
sudo -u postgres createuser --superuser $USER
```

Set up `.env` file based on `.env.example`. If you used the above command to create a user, you will not need a password and the `DB_USER` variable will just be the user name you use to login to your operating system.

```
rails db:create
```