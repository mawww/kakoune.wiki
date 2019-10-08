Make use of `$kak_{session,client}` to open files in a client.

The implications are not obvious, but you will be able to open files in the client from where you opened a shell or terminal, using the `:shell` and `:terminal` commands.

[![Kakoune – Open files in specific client](https://img.youtube.com/vi_webp/v_Ffno9wiJ4/maxresdefault.webp)](https://youtu.be/v_Ffno9wiJ4)

See [Kakoune – Open files in specific client (YouTube)](https://youtu.be/v_Ffno9wiJ4).

Extensions
----------

- [shell.kak][]
- [connect.kak][]

Configuration
-------------

Configure your shell.

``` sh
EDITOR=kak-connect
```

``` sh
alias kak=kak-connect
```

[YouTube]: https://youtube.com
[imgur]: http://imgur.com
[shell.kak]: https://github.com/alexherbo2/shell.kak
[connect.kak]: https://github.com/alexherbo2/connect.kak