## Welcome to the microbin wiki!

This page is still work in progress, but I will try to keep it updated and expand it with instructions and descriptions of features as I add them!

## Command Line Arguments

### --auth-password <AUTH_PASSWORD>

Require password for HTTP Basic Authentication when visiting the service. Will not have any affect unless `--auth-username` is also set. If `--auth-username` is set but `--auth-password ` is not, just leave the password field empty when logging in. You can also just go to https://username:password@yourserver.net or https://username@yourserver.net if password is not set instead of typing into the password prompt.

### --auth-username <AUTH_USERNAME>

Require username for HTTP Basic Authentication when visiting the service. If `--auth-username` is set but `--auth-password ` is not, just leave the password field empty when logging in. You can also just go to https://username:password@yourserver.net or https://username@yourserver.net if password is not set instead of typing into the password 

### -h, --help

Show all commands in the terminal.

### --hide-footer

Hides the footer on every page. 

### --hide-header

Hides the navigation bar on every page. 

### --no-listing

Disables the /pastalist endpoint.

### -p, --port <PORT>

Default value: 8080

Sets the port for the server will be listening on. 

### --pure-html

Disables water.css, just uses a few in-line stylings for the layout.

### -t, --threads <THREADS>

Default value: 1

Number of workers MicroBin is allowed to have. Increase this to the number of CPU cores you have if you want to go beast mode, but for personal use one worker is enough.

### -V, --version

Displays your MicroBin's version information.




