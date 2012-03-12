Mac
------

    curl -O http://wkhtmltopdf.googlecode.com/files/wkhtmltopdf-0.9.9-OS-X.i368
    mv wkhtmltopdf-0.9.9-OS-X.i368 /usr/local/bin/wkhtmltopdf
    chmod +x /usr/local/bin/wkhtmltopdf

Mac with Homebrew
------

    # this can take a while, around 90+ minutes
    brew install WKHTMLTOPDF

Linux (ArchLinux)
---------------------

    # Install the wkhtmltopdf package from community
    sudo pacman -Sy wkhtmltopdf

Linux (Ubuntu)
---------------------

    # Install the wkhtmltopdf package
    sudo aptitude install wkhtmltopdf

or...

    # first, installing dependencies
    sudo aptitude install openssl build-essential xorg libssl-dev

    # for 64bits OS
    wget http://wkhtmltopdf.googlecode.com/files/wkhtmltopdf-0.9.9-static-amd64.tar.bz2 
    tar xvjf wkhtmltopdf-0.9.9-static-amd64.tar.bz2
    mv wkhtmltopdf-amd64 /usr/local/bin/wkhtmltopdf
    chmod +x /usr/local/bin/wkhtmltopdf

    # for 32bits OS
    wget http://wkhtmltopdf.googlecode.com/files/wkhtmltopdf-0.9.9-static-i386.tar.bz2 
    tar xvjf wkhtmltopdf-0.9.9-static-i386.tar.bz2
    mv wkhtmltopdf-i386 /usr/local/bin/wkhtmltopdf
    chmod +x /usr/local/bin/wkhtmltopdf


Linux (Gentoo on Rackspace Cloud)
---------------------

    # search for the following first using emerge --search <files here> I've just put the ones i needed.
    # Note that we may find an easier way later, but wkhtmltopdf responded each time needing these pkgs.
    sudo emerge libXext app-admin/eselect-fontconfig x11-libs/libXrender

    # for 64bits OS
    wget http://wkhtmltopdf.googlecode.com/files/wkhtmltopdf-0.9.9-static-amd64.tar.bz2 
    tar xvjf wkhtmltopdf-0.9.9-static-amd64.tar.bz2
    mv wkhtmltopdf-amd64 /usr/local/bin/wkhtmltopdf
    chmod +x /usr/local/bin/wkhtmltopdf

Linux (OpenSUSE)
---------------------

    # For 32bits
    zypper in http://download.opensuse.org/repositories/home:/prusnak/openSUSE_12.1/i586/wkhtmltopdf-0.9.9-2.2.i586.rpm

    # For 64bits
    zypper in http://download.opensuse.org/repositories/home:/prusnak/openSUSE_12.1/x86_64/wkhtmltopdf-0.9.9-2.2.x86_64.rpm
