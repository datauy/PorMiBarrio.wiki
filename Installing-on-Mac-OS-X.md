Here are the steps I have taken recently to install FixMyStreet on Lion (with MacPorts) and Snow Leopard (with Homebrew). It predates the carton changes.

    # Check it out
    git clone fixmystreet
    cd fixmystreet
    # Start up local lib environment for FixMyStreet
    port install p5-list-moreutils OR brew install ???
    eval `./setenv.pl`
    # Install some things using port/brew
    port install gettext p5.12-perlmagick OR brew install gettext imagemagick
    # In order to get module-manage.pl to run
    cpanm IPC::Run3 File::Slurp LWP::Simple URI Path::Class
    # During the run of module-manage.pl setup, various missing modules are thrown up
    cpanm Params::Validate YAML DateTime IO::Scalar Mail::Address
    # As ever and as documented, this one needs to be force installed
    cpanm Test::WWW::Mechanize --force
    # Okay, I found out all the above whilst running module-manage.pl but now hopefully we can just run it once to completion
    module-manage.pl setup
    # The above in the Snow Leopard/homebrew setup threw up errors in various modules, but running "cpanm <module>" for each one (so not only using local mirror, and getting latest version) fixed each one of these.
    # After module-manage.pl setup finishes, trying to run the Catalyst dev server gives errors about the following modules that then need to be installed
    cpanm Error Cache::Memcached Regexp::Common XML::Simple FCGI Digest::SHA1 XML::RSS Statistics::Distributions Image::Size
    # Optional, stops error on dev server starting about falling back to different library 
    port install gmp OR brew install ???
    cpanm Math::BigInt::GMP
    # Geography::NationalGrid is no longer on CPAN
    cpanm http://backpan.perl.org/authors/id/P/PK/PKENT/Geography-NationalGrid-1.6.tar.gz
    # We need SASS for the stylesheet compiling
    port install rb-haml OR brew install ????
    # Compile the CSS
    bin/make-css
    # Oh, and this for the All Reports page
    bin/update-all-reports
    # And jhead for photo manipulation
    port install jhead OR brew install ???

At this point CATALYST_DEBUG=1 ./script/fixmystreet_app_server.pl runs, hooray!
