This one tutorial assumes you use Bash. It should not be hard to translate it to other shells.

1. Delete all goat related lines from your `~/.bashrc`. 
2. `cp ~/.goat/shortcuts.goat /tmp/shortcuts.config`.
3. Download goat v1.1.1 with `git clone https://github.com/0mp/goat/`
4. Enter the cloned directory and run `./goatherd target install`.
5. `cp /tmp/shortcuts.config ~/.goat/`
6. `. ~/.bashrc`