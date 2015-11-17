# Installing a DAV repository on Apache

## Instructions


## Configuration file for simple /DAV repository

```apache
<Location /DAV>
    Order                   Allow,Deny
    AllowOverride           none

    #
    #  Enable mod_dav on this location
    #
    Dav                     on
    DavDepthInfinity        on
    
    #
    #  Disable the rewrite engine as it is known to interfere with DAV
    #
    RewriteEngine           off

    #
    #  Use basic authentication
    #
    AuthType                Basic
    AuthName                WebDAV
    AuthUserFile            /etc/httpd/webdav.user

    #
    #  Set the DAV tree to be private, so all operations require an authenticated user
    #
    #  To make this DAV repository publicly readable, remove the GET and PROPFIND keywords below
    #
    <Limit GET PROPFIND PROPPATCH PUT POST DELETE MKCOL COPY MOVE LOCK UNLOCK>
        Require         valid-user
    </Limit>

    #
    #  Enable CORS to allow cross-side Ajax scripting
    #
    Header always set Access-Control-Allow-Credentials      true
    Header always set Access-Control-Allow-Origin           "*"
    Header always set Access-Control-Allow-Headers          "authorization, origin, x-requested-with, content-type"
    Header always set Access-Control-Allow-Methods          "PUT, GET, POST, DELETE, OPTIONS, PROPFIND"

</Location>
```