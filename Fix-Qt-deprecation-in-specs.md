`brew uninstall qt`

`brew install qt5`

`brew link --force qt5`

Running 
`which qmake`

Should return `/usr/local/bin/qmake`

At this point I can rebuild the gem against the new qt5.

`gem pristine capybara-webkit`


This fix was found at [http://stackoverflow.com/questions/31736214/capybara-webkit-and-qt5-on-yosemite](http://stackoverflow.com/questions/31736214/capybara-webkit-and-qt5-on-yosemite)

