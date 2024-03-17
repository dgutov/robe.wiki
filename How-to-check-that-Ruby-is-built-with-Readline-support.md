Try this in the terminal:

```sh
ruby -r readline -e "puts defined?(Readline) && Readline.name == 'Readline' && !/editline/i.match?(Readline::VERSION)"
```

It should output `true`. If not:

* When your Ruby is 3.3 or newer, ensure the gem `readline-ext` is installed (and is in `Gemfile`).
* Make sure your distribution's package corresponding to `libreadline-dev` is installed and rebuild Ruby (possibly [with additional options](https://github.com/dgutov/robe/issues/148#issuecomment-2002563538)).