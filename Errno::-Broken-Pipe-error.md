WKHTMLTOPDF and SELinux (Broken Pipe Error) (Preview)
you will probably experience an "Errno::EPIPE (Broken pipe)" error in your rails logs.

What to do : login as root or with "# su -"

From your root directory: 
1. Disable SELinux by: 
`echo 0 > /selinux/enforce`

2. Find wkhtmltopdf entries in your audit.log and generate audit file with: 
`grep wkhtmltopdf /var/log/audit/audit.log | audit2allow -M wkhtmltopdf.pp`

3. Add this audit module to your definitions: 
`/usr/sbin/semodule -i wkhtmltopdf.pp`

4. At the end enable SELinux: 
`echo 1 > /selinux/enforce`