Here are the steps I have taken recently to install FixMyStreet on Lion (with MacPorts) and Snow Leopard (with Homebrew). It predates the carton changes.

    # Check it out
    git clone https://github.com/mysociety/fixmystreet.git
    cd fixmystreet
    # Install some things using port/brew
    port install gettext p5.12-perlmagick OR brew install gettext imagemagick
    bin/install_perl_modules
    (have had to install XML::Parser::Expat and XML::RSS manually, will get those in carton file soon).
    # Optional, stops error on dev server starting about falling back to different library 
    port install gmp OR brew install ???
    cpanm Math::BigInt::GMP
    # We need SASS for the stylesheet compiling
    port install rb-compass OR brew install ????
    bin/make-css
    # Oh, and this for the All Reports page
    bin/update-all-reports
    # And jhead for photo manipulation
    port install jhead OR brew install ???

At this point CATALYST_DEBUG=1 ./script/fixmystreet_app_server.pl runs, hooray!
