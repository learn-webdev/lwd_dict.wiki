# The Easy Way - Cloud9

There is a Cloud9 instance that has a working copy of the code (as of 11/6/2016). If you have a Cloud9 account you can clone the instance, and you won't have to worry about installing anything on your local computer!

[Click here to see the instance](https://ide.c9.io/etmckay1/lwd-dict).

After you have cloned it, in the Cloud9 terminal type the following commands:

```
cd ~/workspace/lwd_dict/       # This will navigate you to the directory with the code
git checkout develop           # Switch to the develop branch
git pull                       # Pull the latest code changes

sudo service postgresql start  # Start the database server
rails db:migrate               # Apply changes to the database
rails s -b $IP -p $PORT        # Run the rails development server
```

You should see output in the terminal that looks like this:

```
=> Booting Puma
=> Rails 5.0.0.1 application starting in development on http://0.0.0.0:8080
=> Run `rails server -h` for more startup options
Puma starting in single mode...
* Version 3.6.0 (ruby 2.3.1-p112), codename: Sleepy Sunday Serenity
* Min threads: 5, max threads: 5
* Environment: development
* Listening on tcp://0.0.0.0:8080
Use Ctrl-C to stop
```

Now click the "Preview" button at the top of the Cloud9 window and select "Preview Running Application".

A browser window should appear in your workspace with the application! If you want to view the application in its own tab, click on the "Browser" button or enter that URL in your browser.

# The Hard Way (run on your own computer)

These instructions are how I got the application running on my local computer with Ubuntu 16.04.

If you know how to install everything on another operating system, please add it to this wiki!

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

