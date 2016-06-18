[how to create a secure login](http://www.wikihow.com/Create-a-Secure-Login-Script-in-PHP-and-MySQL)

[ajax search](http://www.w3schools.com/php/php_ajax_livesearch.asp)
Essential to change privileges for cpanel enabled websites
--------------------- 
```
find /home/*/public_html/ -type d -print0 | xargs -0 chmod 0755 # For directories
find /home/*/public_html/ -type f -not -name "*.pl" -not -name "*.cgi" -not -name "*.sh" -print0 | xargs -0 chmod 0644 # For files
find /home/*/public_html/ -type f -name "*.cgi" -print0 -o -name "*.pl" -print0 -o -name "*.sh" -print0 | xargs -0 chmod 0755 # For CGI/Scripts
```