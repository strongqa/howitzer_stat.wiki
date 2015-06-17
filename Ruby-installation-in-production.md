1. Install dependencies. Find commands for the desired OS here: https://github.com/sstephenson/ruby-build/wiki

2. Install Ruby:

```
    git clone git://github.com/sstephenson/ruby-build.git
    cd ruby-build/
    ./install.sh
    ruby-build -v  <RubyVersion> /opt/ruby-<RubyVersion>/
```

    Where <RubyVersion> – is the desired Ruby version, e.g. 2.0.0-p353. For the complete list of versions available,            please refer to: https://github.com/sstephenson/ruby-build/tree/master/share/ruby-build

3. Fill /etc/profile.d/ruby.sh with:

```
    export PATH=$PATH:/opt/ruby-<RubyVersion>/bin
```