## Download source code

Make sure you have git installed.

Clone the repository to your local computer:

```
git clone https://github.com/learn-webdev/lwd_dict
```

Navigate to the new directory:

```
cd lwd_dict
```

## Dependencies

You will need to install Ruby 2.3.1 on your computer. This will be much easier on a Mac or Linux operating system than on Windows, but it is still possible. If you are using Linux, consider using a tool like `rvm` to manage multiple versions of ruby on your machine at the same time.

Install all the libraries this application depends on with this command:

```
bundle install
```

## Database

Make sure you have postgres installed. We use version 9.5, but it's quite likely that earlier versions of postgres will work as well. Here's how to install postgres if you are using Ubuntu:

```
sudo apt-get install postgresql-9.5 postgresql-contrib-9.5
```

Start the postgres server:

```
sudo service postgresql start
```

Create a postgres user with the name of your linux user:

```
sudo -u postgres createuser --superuser $USER
```

Copy the `.env.example` file to a new file called `.env` in the same directory. You can do this using the file explorer on your operating system or with this command:

```
cp .env.example .env
```

Open the file and set the username and password for your postgres user. If you used the above command to create a user, you will not need a password and the `DB_USER` variable will just be the user name you use to login to your operating system.

Now tell rails to create the databases that will be used for development and testing.

```
rails db:create
```

## Rails server

You can start the server with:

```
rails server
```

