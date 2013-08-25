Use on Engine Yard AppCloud
---------------------------

The Unix packages x11-libs/libXext and x11-libs/libXrender are dependencies needed to use PDFKit.
Here are the instructions to get pdfkit up and running in the AppCloud.

1. On Engine Yard's AppCloud, they use gentoo.  Let's install the libs.  Type into your console:

        sudo emerge libXext libXrender

2. After you install the Unix packages, complete the following

        cd /usr/local/bin/

If you have ran the pdfkit --install-wkthmlpdf already and it isn't working do: 

      sudo rm wkhtmltopdf

3. Lastly type into console:

For 32-bit instance:

        curl http://wkhtmltopdf.googlecode.com/files/wkhtmltopdf-0.10.0_beta5-static-i386.tar.lzma | lzcat - | sudo tar xfv -
        sudo mv wkhtmltopdf-i386 wkhtmltopdf

For 64-bit instance:

        curl http://wkhtmltopdf.googlecode.com/files/wkhtmltopdf-0.10.0_rc2-static-amd64.tar.bz2 | bunzip2 - | sudo tar xvf -
        sudo mv wkhtmltopdf-amd64 wkhtmltopdf
