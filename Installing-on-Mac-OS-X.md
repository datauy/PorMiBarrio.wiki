Here are the steps taken to get a local copy of FixMyStreet running on Mac OS X, using either MacPorts or HomeBrew.

## 1. Checking out the code

    mkdir FixMyStreet
    cd FixMyStreet
    git clone --recursive https://github.com/mysociety/fixmystreet.git
    cd fixmystreet

## 2 (if using MacPorts). Installing packages and Perl modules

    # Install a couple of things that are much more easily installed with port
    port install gettext p5.12-perlmagick jhead rb-rubygems
    bin/install_perl_modules
      # Optionally, stops error on dev server starting about falling back to different library 
      port install gmp
      cpanm Math::BigInt::GMP

## 2 (if using HomeBrew). Installing packages and Perl modules

    brew install gettext imagemagick jhead
    bin/install_perl_modules
    # You'll also need to be able to install ruby gems.

## 3. Setting up CSS and config:

    # If you want, edit your ~/.gemrc file so that gems are installed in your
    # homedir rather than in a systemwide gem directory. Then:
    gem install compass
    bin/make-css
    # Oh, and this for the All Reports page
    bin/cron-wrapper update-all-reports

    cp conf/general.yml-example conf/general.yml
    # Edit conf/general.yml, changing BASE_URL to 'http://localhost:3000/'
    # and MAPIT_URL to 'http://localhost:3000/fakemapit/'

## 4. Running the development server

    bin/cron-wrapper ./script/fixmystreet_app_server.pl --fork
    # The fork is needed so that we can make requests to our fake mapit easily.
