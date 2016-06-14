`brew uninstall qt`

`brew install qt55` # not qt5 as it will install 5.6 which drops webkit support, see link below

`brew link --force qt55`

Running 
`which qmake`

Should return `/usr/local/bin/qmake`

At this point I can rebuild the gem against the new qt5.

`gem pristine capybara-webkit`


This fix was found at [https://github.com/thoughtbot/capybara-webkit/wiki/Installing-Qt-and-compiling-capybara-webkit](https://github.com/thoughtbot/capybara-webkit/wiki/Installing-Qt-and-compiling-capybara-webkit)


* FYI - **'gem uninstall capybara-webkit'** followed by **'bundle install'** should clear up any spec failures regarding "capybara webkit_server failed to start".