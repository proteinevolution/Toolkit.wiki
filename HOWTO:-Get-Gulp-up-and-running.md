This might not be necessary if we choose not to use gulp, but until the decision about which minifier to use is made we can keep this here.

* install node locally via nvm:
    curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.6/install.sh | bash
* install latest node version:
    nvm install stable
    nvm alias default stable
* check versions:
    "node -v" => v8.8.1 or higher
    "npm -v" => 5.4.2 or higher
* go to toolkit/public folder and run "npm install"
* if "gulp" command is not found, run "npm link gulp"
