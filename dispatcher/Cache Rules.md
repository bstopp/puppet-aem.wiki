
## Cache Rules Farm Examples

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Configuring%20the%20Dispatcher%20Cache%20-%20/cache)

**Examples**

* [Docroot](#docroot-example)
* [Statfile](#statfile-example)
* [Serve Stale on Error](#serve-stale-on-error-example)
* [Allow Authorized](#allow-authorized-example)
* [Rules](#rules-example)
* [Stat Files Level](#stat-files-level-example)
* [Auto Invalidate](#auto-invalidate-example)
* [Invalidate Handler](#invalidate-handler-example)
* [Allowed Clients](#allowed-clients-example)
* [Ignore URL Parameters](#ignore-url-parameters-example)
* [Cache Headers](#cache-headers-example)

### Docroot Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Specifying%20the%20Cache%20Directory)

The default defintion requires a docroot:

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot => '/var/www/docroot',
}
~~~

This defintion will create a file *dispatcher.site.any* with the following contents:

~~~
/anothersite {

  /clientheaders {
    "*"
  }

  /virtualhosts {
    "*"
  }

  /renders {
    /renderer0 { 
      /hostname "localhost"
      /port "4503"
    }
  }

  /filter {
    /0 { /type "allow" /glob "*" }
  }

  /cache {

    /docroot "/var/www/docroot"

    /rules {
      /0 { /type "deny" /glob "*" }
    }

    /invalidate {
      /0 { /type "allow" /glob "*" }
    }

    /allowedClients {
      /0 { /type "allow" /glob "*" }
    }
  }
}
~~~
[back to top](#cache-rules-farm-examples)

### Statfile Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Naming%20the%20Statfile)

Custom statfile defintion:

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot   => '/var/www',
  stat_file => '/path/to/statfile',
}
~~~

This defintion will create a file *dispatcher.site.any* with the following contents:

~~~
/anothersite {

  /clientheaders {
    "*"
  }

  /virtualhosts {
    "*"
  }

  /renders {
    /renderer0 { 
      /hostname "localhost"
      /port "4503"
    }
  }

  /filter {
    /0 { /type "allow" /glob "*" }
  }

  /cache {

    /docroot "/var/www"

    /statfile "/path/to/statfile"

    /rules {
      /0 { /type "deny" /glob "*" }
    }

    /invalidate {
      /0 { /type "allow" /glob "*" }
    }

    /allowedClients {
      /0 { /type "allow" /glob "*" }
    }
  }
}
~~~
[back to top](#cache-rules-farm-examples)

### Serve Stale On Error Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Serving%20Stale%20Documents%20When%20Errors%20Occur)

Custom Serve Stale on Error defintion:

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot     => '/var/www',
  serve_stale => "1",
}
~~~

This defintion will create a file *dispatcher.site.any* with the following contents:

~~~
/anothersite {

  /clientheaders {
    "*"
  }

  /virtualhosts {
    "*"
  }

  /renders {
    /renderer0 { 
      /hostname "localhost"
      /port "4503"
    }
  }

  /filter {
    /0 { /type "allow" /glob "*" }
  }

  /cache {

    /docroot "/var/www"

    /serveStaleOnError "1"

    /rules {
      /0 { /type "deny" /glob "*" }
    }

    /invalidate {
      /0 { /type "allow" /glob "*" }
    }

    /allowedClients {
      /0 { /type "allow" /glob "*" }
    }
  }
}
~~~
[back to top](#cache-rules-farm-examples)

### Allow Authorized Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Caching%20When%20Authentication%20is%20Used)

Custom Allow Authorized defintion:

~~~
aem::dispatcher::farm { 'site' :
  docroot          => '/var/www',
  allow_authorized => 1,
}
~~~

This defintion will create a file *dispatcher.site.any* with the following contents:

~~~
/anothersite {

  /clientheaders {
    "*"
  }

  /virtualhosts {
    "*"
  }

  /renders {
    /renderer0 { 
      /hostname "localhost"
      /port "4503"
    }
  }

  /filter {
    /0 { /type "allow" /glob "*" }
  }

  /cache {

    /docroot "/var/www"

    /allowAuthorized "1"

    /rules {
      /0 { /type "deny" /glob "*" }
    }

    /invalidate {
      /0 { /type "allow" /glob "*" }
    }

    /allowedClients {
      /0 { /type "allow" /glob "*" }
    }
  }
}
~~~
[back to top](#cache-rules-farm-examples)

### Rules Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Specifying%20the%20Documents%20to%20Cache)

Specifying the Cache Rules:

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot     => '/var/www',
  cache_rules => [
    {
      'glob' => '*',
      'type' => 'deny'
    },
    {
      'glob' => '*.html',
      'type' => 'allow'
    }
  ],
}
~~~

This defintion will create a file *dispatcher.site.any* with the following contents:

~~~
/anothersite {

  /clientheaders {
    "*"
  }

  /virtualhosts {
    "*"
  }

  /renders {
    /renderer0 { 
      /hostname "localhost"
      /port "4503"
    }
  }

  /filter {
    /0 { /type "allow" /glob "*" }
  }

  /cache {

    /docroot "/var/www"

    /allowAuthorized "1"

    /rules {
      /0 { /type "deny" /glob "*" }
      /1 { /type "allow" /glob "*.html" }
    }

    /invalidate {
      /0 { /type "allow" /glob "*" }
    }

    /allowedClients {
      /0 { /type "allow" /glob "*" }
    }
  }
}
~~~
[back to top](#cache-rules-farm-examples)

### Stat Files Level Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Invalidating%20Files%20by%20Folder%20Level)

Specifying the Stat Files Level:

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot          => '/var/www',
  stat_files_level => "3",
}
~~~

This defintion will create a file *dispatcher.site.any* with the following contents:

~~~
/anothersite {

  /clientheaders {
    "*"
  }

  /virtualhosts {
    "*"
  }

  /renders {
    /renderer0 { 
      /hostname "localhost"
      /port "4503"
    }
  }

  /filter {
    /0 { /type "allow" /glob "*" }
  }

  /cache {

    /docroot "/var/www"

    /allowAuthorized "1"

    /rules {
      /0 { /type "deny" /glob "*" }
    }

    /statfileslevel "3"

    /invalidate {
      /0 { /type "allow" /glob "*" }
    }

    /allowedClients {
      /0 { /type "allow" /glob "*" }
    }
  }
}
~~~
[back to top](#cache-rules-farm-examples)

### Auto Invalidate Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Automatically%20Invalidating%20Cached%20Files)

Specifying the Stat Files Level:

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot    => '/var/www',
  invalidate => [
    {
      'glob' => '*',
      'type' => 'deny'
    },
    {
      'glob' => '*.html',
      'type' => 'allow'
    }
  ],
}
~~~

This defintion will create a file *dispatcher.site.any* with the following contents:

~~~ puppet
/anothersite {

  /clientheaders {
    "*"
  }

  /virtualhosts {
    "*"
  }

  /renders {
    /renderer0 { 
      /hostname "localhost"
      /port "4503"
    }
  }

  /filter {
    /0 { /type "allow" /glob "*" }
  }

  /cache {

    /docroot "/var/www"

    /allowAuthorized "1"

    /rules {
      /0 { /type "deny" /glob "*" }
    }

    /statfileslevel "3"

    /invalidate {
      /0 { /type "deny" /glob "*" }
      /1 { /type "allow" /glob "*.html" }
    }

    /allowedClients {
      /0 { /type "allow" /glob "*" }
    }
  }
}
~~~
[back to top](#cache-rules-farm-examples)

### Invalidate Handler Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Using%20custom%20invalidation%20scripts)

Specifying the Stat Files Level:

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot    => '/var/www',
  invalidate => [
    {
      'glob' => '*',
      'type' => 'deny'
    },
    {
      'glob' => '*.html',
      'type' => 'allow'
    }
  ],
}
~~~

This defintion will create a file *dispatcher.site.any* with the following contents:

~~~
/anothersite {

  /clientheaders {
    "*"
  }

  /virtualhosts {
    "*"
  }

  /renders {
    /renderer0 { 
      /hostname "localhost"
      /port "4503"
    }
  }

  /filter {
    /0 { /type "allow" /glob "*" }
  }

  /cache {

    /docroot "/var/www"

    /allowAuthorized "1"

    /rules {
      /0 { /type "deny" /glob "*" }
    }

    /statfileslevel "3"

    /invalidateHandler "/path/to/handler"

    /allowedClients {
      /0 { /type "allow" /glob "*" }
    }
  }
}
~~~
[back to top](#cache-rules-farm-examples)

### Allowed Clients Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Limiting%20the%20Clients%20That%20Can%20Flush%20the%20Cache)

Specifying the Flush Clients:

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot         => '/var/www',
  allowed_clients => [
    {
      'type' => 'deny',
      'glob' => '*'
    },
    {
      'type' => 'allow',
      'glob' => '127.0.0.1'
    }
  ],
}
~~~

This defintion will create a file *dispatcher.site.any* with the following contents:

~~~
/anothersite {

  /clientheaders {
    "*"
  }

  /virtualhosts {
    "*"
  }

  /renders {
    /renderer0 { 
      /hostname "localhost"
      /port "4503"
    }
  }

  /filter {
    /0 { /type "allow" /glob "*" }
  }

  /cache {

    /docroot "/var/www"

    /allowAuthorized "1"

    /rules {
      /0 { /type "deny" /glob "*" }
    }

    /statfileslevel "3"

    /invalidate {
      /0 { /type "allow" /glob "*" }
    }

    /allowedClients {
      /0 { /type "deny" /glob "*" }
      /1 { /type "allow" /glob "127.0.0.1" }
    }

  }
}
~~~
[back to top](#cache-rules-farm-examples)

### Ignore URL Parameters Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Ignoring%20URL%20Parameters)

Specifying the URL parameters to ignore:

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot           => '/var/www',
  ignore_parameters => [
    {
      'glob' => '*',
      'type' => 'deny'
    },
    {
      'glob' => 'param=*',
      'type' => 'allow'
    }
  ],
}
~~~

This defintion will create a file *dispatcher.site.any* with the following contents:

~~~
/anothersite {

  /clientheaders {
    "*"
  }

  /virtualhosts {
    "*"
  }

  /renders {
    /renderer0 { 
      /hostname "localhost"
      /port "4503"
    }
  }

  /filter {
    /0 { /type "allow" /glob "*" }
  }

  /cache {

    /docroot "/var/www"

    /allowAuthorized "1"

    /rules {
      /0 { /type "deny" /glob "*" }
    }

    /statfileslevel "3"

    /invalidate {
      /0 { /type "allow" /glob "*" }
    }

    /allowedClients {
      /0 { /type "allow" /glob "*" }
    }

    /ignoreUrlParams {
      /0 { /type "deny" /glob "*" }
      /1 { /type "allow" /glob "param=*" }
    }

  }
}
~~~
[back to top](#cache-rules-farm-examples)

### Cache Headers Example

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot       => '/var/www/docroot',
  cache_headers => [
    'A-Cache-Header',
    'Another-Cache-Header'
  ],
}
~~~

This defintion will create a file *dispatcher.site.any* with the following contents:

~~~
/anothersite {

  /clientheaders {
    "*"
  }

  /virtualhosts {
    "*"
  }

  /renders {
    /renderer0 { 
      /hostname "localhost"
      /port "4503"
    }
  }

  /filter {
    /0 { /type "allow" /glob "*" }
  }

  /cache {

    /docroot "/var/www/docroot"

    /rules {
      /0 { /type "deny" /glob "*" }
    }

    /invalidate {
      /0 { /type "allow" /glob "*" }
    }

    /allowedClients {
      /0 { /type "allow" /glob "*" }
    }

    /headers {
      "A-Cache-Header"
      "Another-Cache-Header"
    }

  }
}
~~~
[back to top](#cache-rules-farm-examples)

### Grace Period Example

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot      => '/var/www/docroot',
  grace_period => '1',
}
~~~

This defintion will create a file *dispatcher.site.any* with the following contents:

~~~
/anothersite {

  /clientheaders {
    "*"
  }

  /virtualhosts {
    "*"
  }

  /renders {
    /renderer0 { 
      /hostname "localhost"
      /port "4503"
    }
  }

  /filter {
    /0 { /type "allow" /glob "*" }
  }

  /cache {

    /docroot "/var/www/docroot"

    /rules {
      /0 { /type "deny" /glob "*" }
    }

    /invalidate {
      /0 { /type "allow" /glob "*" }
    }

    /allowedClients {
      /0 { /type "allow" /glob "*" }
    }

    /gracePeriod "1"
  }
}
~~~
[back to top](#cache-rules-farm-examples)

### Enable TTL Example

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot   => '/var/www/docroot',
  cache_ttl => '1',
}
~~~

This defintion will create a file *dispatcher.site.any* with the following contents:

~~~
/anothersite {

  /clientheaders {
    "*"
  }

  /virtualhosts {
    "*"
  }

  /renders {
    /renderer0 { 
      /hostname "localhost"
      /port "4503"
    }
  }

  /filter {
    /0 { /type "allow" /glob "*" }
  }

  /cache {

    /docroot "/var/www/docroot"

    /rules {
      /0 { /type "deny" /glob "*" }
    }

    /invalidate {
      /0 { /type "allow" /glob "*" }
    }

    /allowedClients {
      /0 { /type "allow" /glob "*" }
    }

    /enableTTL "1"
  }
}
~~~
[back to top](#cache-rules-farm-examples)
