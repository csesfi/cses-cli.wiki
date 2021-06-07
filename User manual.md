# User manual

## Running the program

Download the latest release from the project's [repository](https://github.com/H4m5t3r/cses-cli/releases).

### Available commands

All the program's features are run with separate commands. Every command should start with `./*name of the file*` followed by a blank space and the parameters for each feature. In the following examples `cses-cli` is the name of the file.

- `$ ./cses-cli help`: Lists all the available commands and additional options.

- `$ ./cses-cli login`: Lets the user log in with their CSES account. If a user is already logged in they are asked if they want to overwrite the current login.

- `$ ./cses-cli logout`: The user is logged out if they're logged in.

- `$ ./cses-cli submit *file* -c *course id* -t *task id* -l *language* -o *language option*`: Submits a file to cses.fi. The parameters can be given in any order. The language option flag is optional.
