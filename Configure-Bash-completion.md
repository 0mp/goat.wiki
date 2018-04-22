You might want to add the following lines to `~/.bash_completion`:

```bash
if ! find ~/.bash_completion.d/. ! -name . -prune -exec false {} +
then
    for f in ~/.bash_completion.d/*
    do
        source "$f"
    done
fi
```

https://serverfault.com/q/506612/291898
