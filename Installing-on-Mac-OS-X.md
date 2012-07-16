Here are the steps taken to get a local copy of FixMyStreet running on Mac OS X, using either MacPorts or HomeBrew:

    # Check it out
    mkdir FixMyStreet
    cd FixMyStreet
    git clone https://github.com/mysociety/fixmystreet.git
    cd fixmystreet
    # Install some things using port/brew
    port install gettext p5.12-perlmagick OR brew install gettext imagemagick
    bin/install_perl_modules
      # Optionally, stops error on dev server starting about falling back to different library 
      port install gmp OR brew install ???
      cpanm Math::BigInt::GMP
    # We need SASS and Compass for the stylesheet compiling
    gem install compass
    bin/make-css
    # Oh, and this for the All Reports page
    bin/cron-wrapper update-all-reports
    # And jhead for photo manipulation
    port install jhead OR brew install jhead

    # Run FixMyStreet
    bin/cron-wrapper ./script/fixmystreet_app_server.pl --fork
