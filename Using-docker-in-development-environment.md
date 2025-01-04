Technical Document for Developers:

 

Initial Setup:

 

Install Docker:

Install the Docker desktop app, from: https://www.docker.com/products/docker-desktop/
You do NOT have to create an account if you don’t want to, either way is fine.
Make sure to download the correct version for your Mac (intel or apple chip, etc)
 

 

This section needs to be done for each app you want to use docker for:

Docker Compose Setup:

There is a new “example file” called “docker-compose.yml.example. Create a new file called “docker-compose.yml” based on this example file.
The only things you need to change are the items in brackets, like <this>
It really doesn’t matter at all what choices you make for usernames and passwords, since all of this is local to your Docker container anyways.
It IS important that you pick things that make sense to you, and are self-explanatory. You need to ensure that you correctly reference your choices when setting up other SPARC apps.
Personally, I used things like “sparc_docker” and “password”, to keep it super simple.
 

 

Changes to Existing Config Files:

There are several config files that need changed, the relevant example files have been updated for you.

For SPARC:

database.yml
fulfillment_db.yml
For CWF:

database.yml
sparc_db.yml
 

You should be able to copy and paste exactly from the updated example files, using the section labeled “docker config.”

 

In SPARC, there are some supporting changes you might want to make to your “application.yml” file. These have to do with the api connections between sparc and cwf.

 

research_master_link: 'localhost:5000/'
research_master_api: ‘rmid_web:5000/api/'
remote_service_notifier_host: "cwf_web:4000"
remote_service_notifier_username, and remote_service_notifier_password: These just need to match what you have in your cwf .env file, which they SHOULD already, but good to double check.
host: "localhost:3000"
 

In CWF, you’ll want to update your .env file. Just one line:

SPARC_API_HOST=sparc_web:3000
 

 

Initial Build:

After you’ve setup all your config files, etc, listed above, the only step remaining is to actually build the Docker containers.

 

The command is “docker compose build”

 

You’ll want to run that in each app, assuming the first one works.

 

After that, to start the app(s), just use the “docker compose up” command mentioned below.

 

Development details that DO change:

After setting up SPARC (or CWF, etc) with Docker, several things will change about your daily development routine. These are the most obvious and immediate items that have come up:

 

Running the application: Previously we used “rails s” to start a rails server locally. Now, we instead start up the Docker container, which automatically starts a server for us.

New command: “docker compose up”
This will start the docker container and server, in the current terminal window/tab. The log will output in that terminal, same as before.
 

Running script/commands: Since Docker wraps the application in a container, anytime you want to run a command as though it is inside that container, you need to use a docker command prefacing your original command. The most common is any rails or rake commands. For example:

Rake commands like “rake db:migrate”
Rails commands like “rails c” (rails console)
To run these, you have two different approaches. One command is used if you already have the docker container running (using the “docker compose up” command above), and another is used if you do NOT already have it running. 99% of the time, we will probably already have it running.

 

To run any script inside the container, if the container is already running, you use:

 

“docker compose exec <name_of_docker_service> <your_command>”

The docker service name is specified in your docker-compose.yml file. If you follow my examples, they will be “sparc_web” and “cwf_web” etc.

 

So, to run migrations for sparc, for instance, you would do this:

“docker compose exec sparc_web rake db:migrate”

If however, you do NOT already have the docker container running, for whatever reason, you can still execute a command using:

 

“docker compose run <name_of_docker_service> <your_command>

 

An example of this, is if you just want to use the rails console, and you don’t have a need to run the actual server. Using cwf as an example:

“docker compose run cwf_web rails c”

 

This seems complicated, but in reality, it’s just that you have to append the docker command in front of your command, and it works as normal. Just have to choose which docker command based on if you already have the container running or not.

 

 

Viewing the database with an external app: If you use something like Tables Plus, or Sequel Ace, etc, you will just have to modify your connection details in that app a bit, and it will work fine. You just have to use the username and password specified in your docker-compose file, and the port specified there as well.

 

The only big change here is that the connection will be specific to each app, instead of one shared connection for all “localhost” databases.

 

 

Using the Data Updater Tool:

I’ve pushed a branch to the sparc-suite-data-updater repo that supports docker, called “docker_support”

Once you pull and switch to that branch, you’ll need to update your config file, based on the example file. This is something I will probably have to help each person with, but the short version is:

 

Your “fetch” section stays exactly the same. If it worked before, it should work now.
I would suggest just copying the “update config,” “Docker SPARC,” and “Docker CWF” sections of the example file, and changing what you need to.
The only things that should need changed is the path to your local directories, and the items in brackets, just like the other config files. This info should match whatever you used in your docker-compose.yml files.
 

 

Local Address of each app:

In order to co-exist, each app runs on a different port locally. This isn’t really different from before, but the exact port might be different than whatever you had set up before.

SPARC: localhost:3000
CWF: localhost:4000
RMID: localhost: 5000 (not implemented yet, but in the future this will be where it is)
 

!!Important note!!: In order for CWF to work, SPARC ALSO needs to be running. This is because the database in SPARC is needed for CWF, and it won’t exist unless the SPARC container is running. So you have to run sparc, in order for cwf to work.

 

Development details that do NOT change:

These things do not significantly change when using docker for local development:

 

Stopping the server/application: Just hit “control c” like before, when viewing the terminal where the docker container is running. This applies to any other commands like. “rails c” as well.

 

 

Making code changes and seeing them reflected live: Docker doesn’t cache anything we don’t want it to, so there’s no need to restart the container or anything just to show normal code changes. It’s possible there are edge cases, but I haven’t found any yet. I’ve personally change models, views, controllers, html/haml, CSS and JS, all without having to do any sort of restart of the container/app.