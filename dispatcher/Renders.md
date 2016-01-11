
## Renderers Farm Example

[See Documentation](https://docs.adobe.com/docs/en/dispatcher/disp-config.html#Defining%20Page%20Renderers%20-%20/renders)

### Single Renderer

This example creates a Farm defition with custom render defintion:

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot => '/var/www',
  renders => {
    'hostname'       => 'publish.hostname.com',
    'port'           => 8080,
    'timeout'        => 600,
    'receiveTimeout' => 300,
    'ipv4'           => 0,
  },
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
      /hostname "publish.hostname.com"
      /port "8080"
      /timeout "600"
      /receiveTimeout "300"
      /ipv4 "0"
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
}
~~~

### Multiple Renderer

This example creates a Farm defition with multiple render defintion:

~~~ puppet
aem::dispatcher::farm { 'site' :
  docroot => '/var/www',
  renders => [
    {
      'hostname'       => 'publish.hostname.com',
      'port'           => 8080,
      'timeout'        => 600,
      'receiveTimeout' => 300,
      'ipv4'           => 0,
    },
    {
      'hostname'       => 'author.hostname.com',
      'port'           => 9009,
    }
  ]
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
      /hostname "publish.hostname.com"
      /port "9009"
      /timeout "300"
      /receiveTimeout "100"
    }
    /renderer1 { 
      /hostname "author.hostname.com"
      /port "8080"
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
}
~~~
