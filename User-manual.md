## Running the program

Download the latest release from the project's [repository](https://github.com/csesfi/cses-cli/releases/latest). The file can be run from the directory it is in, but if you want to install the program as a part of your system and be able to use it anywhere you can check out the [installation guide](https://github.com/csesfi/cses-cli/wiki/Installation).

### Available commands

All the program's features are run with separate commands. Every command should start with `./<name of the file>` followed by a blank space and the parameters for each feature. In the following examples `cses-cli` is the name of the file. If you have installed the program on your system you should use `cses-cli` instead of `./cses-cli`.

- `$ ./cses-cli help`: Lists all the available commands and additional options.

- `$ ./cses-cli login`: Lets the user log in with their CSES, MOOC or Putka account. The user is given a login link which they can use to log in through a browser of their choice. If a user is already logged in they are asked if they want to overwrite the current login. Login tokens used during sessions are always saved to the same directory on the user's system, so multiple instances of the program can be run from different directories without having to log in again.

- `$ ./cses-cli logout`: The user is logged out if they're logged in.

- `$ ./cses-cli status`: Informs the user of whether they're logged in or not.

- `$ ./cses-cli courses`: Fetches and displays available courses, their course ID and description. Some courses may be hidden from users who are not logged in.

- `$ ./cses-cli course <course ID>`: Lists the content of the specified course. This includes general links and available tasks. The tasks' status (pass/fail/none) based on previous submissions is displayed if the user is logged in. Otherwise it is just displayed as none.

- `$ ./cses-cli submit <file> -c <course id> -t <task id> -l <language> -o <language option>`: Submits a file from the current directory to cses.fi. The parameters can be given in any order.

    **Required arguments**
    - `<file>` This parameter is used to determine what fie in the current directory should be submitted.
    - `-c: <course id>` The name of the course.

    **Optional arguments**
    - `-t <task id>`: The task's ID. If it is not used the server will try to identify the task based on the submitted file's name.
    - `-l <language>`: The programming language used. If it is not used the server will try to identify the task based on the submitted file's file extension.
    - `-o <option>`: Additional option for the programming language used.
