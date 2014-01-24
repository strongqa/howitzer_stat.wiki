Install dependencies, find commands for desired OS here: https://github.com/sstephenson/ruby-build/wiki

Installing ruby:

    git clone git://github.com/sstephenson/ruby-build.git
    cd ruby-build/
    ./install.sh
    ruby-build -v  <RubyVersion> /opt/ruby-<RubyVersion>/

Where <RubyVersion> - desired Ruby version, for instance 2.0.0-p353.
Full list of version, please see here https://github.com/sstephenson/ruby-build/tree/master/share/ruby-build

Fill /etc/profile.d/ruby.sh with:

    export PATH=$PATH:/opt/ruby-<RubyVersion>/bin