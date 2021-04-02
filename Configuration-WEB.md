config /usr/local/apache2/conf/apache2.conf<br>
<a href="https://hub.docker.com/_/httpd">Image docker apache</a><br>
<a href="https://www3.ntu.edu.sg/home/ehchua/programming/howto/Apache_HowToConfigure.html">config apache</a><br>
<a href="https://hub.docker.com/_/php/">Image docker PHP</a><br>

```# Listen: Allows you to bind Apache to specific IP addresses and/or ports.
Listen 8000

# ServerName gives the name and port that the server uses to identify itself.
# If your host doesn't have a registered DNS name, enter its IP address here.
ServerName localhost:8000

# ServerRoot: The top of the directory tree under which the server's
# configuration, error, and log files are kept.
# Assume that Apache HTTP server is installed in "d:\myProject\apache2"
ServerRoot "/usr/local/apache2/"

# DocumentRoot: The directory out of which you will serve your documents.
DocumentRoot "/usr/local/apache2/htdocs"
    
# Access Control for the document base directory
<Directory "/usr/local/apache2/htdocs">
    # Show directory listing, and allow symbolic links
    Options Indexes FollowSymLinks
 
    # Cannot override with .htaccess files.
    AllowOverride None
 
    # Controls who can get stuff from this server.
    Order allow,deny
    Allow from all
</Directory>```