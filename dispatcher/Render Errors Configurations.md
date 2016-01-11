
## Render Errors Configurations Farm Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Handling%20Render%20Connection%20Errors)

* [Health Check Example](#health-check-example)
* [Page Retry Delay Example](#page-retry-delay-example)
* [Page Retry Count Example](#page-retry-count-example)
* [Failover Example](#failover-example)

### Health Check Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Specifying%20a%20Health%20Check%20Page)

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot          => '/var/www',
  health_check_url => '/path/to/healthcheck',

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

  /health_check { /url "/path/to/healthcheck" }
}
~~~
[back to top](#render-errors-configurations-farm-example)

### Page Retry Delay Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Specifying%20the%20Page%20Retry%20Delay)

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot     => '/var/www',
  retry_delay => '30',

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

  /retryDelay "30"
}
~~~
[back to top](#render-errors-configurations-farm-example)

### Page Retry Count Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Configuring%20the%20Number%20of%20Retries)

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot => '/var/www',
  retries => "5",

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

  /numberOfRetries "5"
}
~~~
[back to top](#render-errors-configurations-farm-example)

### Failover Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Using%20the%20Failover%20Mechanism)

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot  => '/var/www',
  failover => "1",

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

  /failover "1"
}
~~~
[back to top](#render-errors-configurations-farm-example)

