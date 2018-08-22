# Happor, The little PHP Package Repository
Is a Composer repository generator.

***

## Step 1
The first step is to clone it from github
composer create-project angelitolm/happor --stability=dev --keep-vcs

## Step 2
Once it is finished we will initialize it so that it creates the configuration file (it could be done manually, too, but take advantage of the tool)

`bin/happor init`

We will assign the name and url of our local repository. The URL must have been previously created in a vhost beforehand.

> Example:
`<VirtualHost *:80>`<br>
    `ServerAdmin admin@happor.example.com`<br>
    `ServerName happor.example.com`<br>
    `ErrorLog /var/log/error-happor.log`<br>
    `LogLevel warn`<br>
    `CustomLog /var/log/access-happor.log combined`<br>
    `DocumentRoot /var/www/html/happor/web`<br>
    `<Directory /var/www/html/happor/web>`<br>
       `DirectoryIndex index.html index.php`<br>
       `Options Indexes FollowSymLinks MultiViews`<br>
       `AllowOverride all`<br>
       `Order deny,allow`<br>
       `Deny from all`<br>
       `Allow from all`<br>
    `</Directory>`<br>
`</VirtualHost>`

When initializing it, a file named happor.json has been created with this content:

`{`
    `"name": "Happor, The little PHP Package Repository",`
    `"homepage": "http://happor.example.com",`
    `"repositories": [],`
    `"require-all": true`
`}`


## Step 3
Now it's time to add modules that are from remote repositories, which are those that will be served from Happor instead of using the original remote repository.

For that, while it can also be done manually, we will continue with the console of Happor. For the example I have created two modules (only the basic structure) that have their private repositories in Github).

`bin/happor add git@github.com:symfony/symfony-standard.git`

> Manual example:
We must edit the file happor.json and add the following:

`{`
    `"type": "vcs",`
    `"url": "git@github.com:symfony/symfony-standard.git"`
`}`

> Staying as follows:

`{`
    `"name": "Happor, The little PHP Package Repository",`
    `"homepage": "http://happor.example.com",`
    `"repositories": [`
        `{`
            `"type": "vcs",`
            `"url": "git@github.com:symfony/symfony-standard.git"`
        `}`
    `],`
    `"require-all": true`
`}`

## Step 4
Assuming we have added all the repositories that we needed, now we have to do our first build. For this, we execute:

`bin/happor build happor.json web -n`

> To understand the command:
`bin/happor: is the console.`
    `build: is the command that we are wanting to execute.`
    `happor.json: the name of the file from which the parameters will be taken.`
    `web: the directory in which the build and the web interface will be created.`
    `-n: we use the parameter to take credentials of the user who is executing the command (the ssh keys, for example, to access the repositories added).`

Now we can navigate with our browser our instance of Happor and we would have the packages that we had added.
http://happor.example.com