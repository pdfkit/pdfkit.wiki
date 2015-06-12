A little bit devops to get a proper resolution 

### First step -   download and installed wkhthtmlto pdf 
this soon-to-be-outdated example is for wkhtmltopdf 0.12 and ubuntu 14.10 and here "just in case":
```bash
wget 'http://downloads.sourceforge.net/project/wkhtmltopdf/0.12.2.1/wkhtmltox-0.12.2.1_linux-trusty-amd64.deb?r=http%3A%2F%2Fwkhtmltopdf.org%2Fdownloads.html&ts=1433963580&use_mirror=jaist' -O wkhtmltox-0.12.2.1_linux-trusty-amd64.deb
sudo apt-get install  xfonts-75dpi xfonts-base libxrender1 fontconfig xfonts-utils libfontenc1 libxfont1 x11-common xfonts-encodings
sudo dpkg -i wkhtmltox-0.12.2.1_linux-trusty-amd64.deb
```
### Next step  - install and setup xvfb.
Origin of the script https://gist.github.com/dloman/8303932 
```bash
sudo wget https://gist.githubusercontent.com/dloman/8303932/raw/946e9bf48ae0df6b2da4d349de18efc62ad2e9af/xvfb > /etc/init.d/xvfb
sudo update-rc.d xvfb defaults
```
Now it's time to edit ```/etc/init.d/xvfb``` and setup desired resolution on the line 12. Personally I prefer to run xvfb on the default 0 display on the sever, because of there will be no any other X processes and that seems convenient. To do that just erase ":1" in the XVFBARGS line.
For deep explanation of the provided options see http://blog.jeffterrace.com/2012/07/xvfb-memory-leak-workaround.html

###Final step - set DISPLAY environment variable
Be sure that it corresponds to the provided in the previous step - this is for the default display. If you left it as is, than change 0 to 1.

```bash
sudo echo DISPLAY=":0" >> /etc/environment
```

without this there will be an "**wkhtmltopdf: cannot connect to X server**" error.