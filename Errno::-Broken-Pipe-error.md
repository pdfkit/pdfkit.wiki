If you see "Errno::EPIPE (Broken pipe)" error in your logs, there is a problem with wkhtmltopdf and how it was installed.

### Bad Linux install

(from https://github.com/pdfkit/pdfkit/issues/232)

This happens when you install wkhtmltopdf via the wkhtmltopdf-binary gem

It's resolved in my case after using the apt-get version on ubuntu 14.10.

### SELinux issues

What to do : login as root or with  `su -`

From your root directory: 

1. Disable SELinux by: 
`echo 0 > /selinux/enforce`
2. Find wkhtmltopdf entries in your audit.log and generate audit file with: 
`grep wkhtmltopdf /var/log/audit/audit.log | audit2allow -M wkhtmltopdf.pp`
3. Add this audit module to your definitions: 
`/usr/sbin/semodule -i wkhtmltopdf.pp`
4. At the end enable SELinux: 
`echo 1 > /selinux/enforce`