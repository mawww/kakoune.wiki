As stated in the documentation one can run kakoune in deamon mode using the following command:

```sh
kak -d -s <session-name>
```

in order to list all sessions:

```sh
kak -l
```

and to connect to the socket of an existing session:

```sh
kak -c <session-name>
```

personally I like to create a separate deamon process for each code repository / project I'm working on so I created the following binstub that can be placed in your $PATH. The behaviour is pretty straightforward.

```sh
#!/bin/bash 

server_name=$(basename `PWD`)
socket_file=$(kak -l | grep $server_name)

if [[ $socket_file == "" ]]; then        
    # Create new kakoune deamon for current dir
    # and run kakoune (with any arguments passed to the script)
    kak -d -s $server_name
    kak -c $server_name $@
else
    kak -c $server_name $@
fi
```

Once invoked it looks if there is a existing session for the current directory, if there is none then it will run kakoune in daemon mode with the basename of the current working directory as session name. Then it will connect to this session using `kak -c`. 

If there is an existing session for the current working directory, then it will simple connect to the existing instance.