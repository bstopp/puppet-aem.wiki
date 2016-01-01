
The `aem::service` resource allows you can create and manage Puppet service defintion separate from using the `aem::instance` *status* parameter. 


## Enabled Service Example

Enable AEM Service, using separate resource configuration:

~~~
aem::instance { 'aem' :
  source => '/path/to/aem-quickstart.jar',
  service => 'unmanaged',
}

aem::service { 'aem' :
  home   => '/opt/aem,
}

Aem::Instance['aem'] ~> Aem::Service['aem']
~~~

## Disabled Service Example

AEM Service is not running, and not enabled it on boot:

~~~
aem::instance { 'aem' :
  source => '/path/to/aem-quickstart.jar',
  service => 'unmanaged',
}

aem::service { 'aem' :
  home   => '/opt/aem',
  status => 'disabled',
}

Aem::Instance['aem'] ~> Aem::Service['aem']
~~~

## Running Service Example

AEM Service is running, but not enabled it on boot:

~~~
aem::instance { 'aem' :
  source => '/path/to/aem-quickstart.jar',
  service => 'unmanaged',
}

aem::service { 'aem' :
  home   => '/opt/aem',
  status => 'running',
}

Aem::Instance['aem'] ~> Aem::Service['aem']
~~~

## Custom User/Group Service Example

In the event you changed the default AEM user/group.

~~~
aem::instance { 'aem' :
  source  => '/path/to/aem-quickstart.jar',
  service => 'unmanaged',
  user    => 'vagrant',
  group   => 'vagrant',
}

aem::service { 'aem' :
  home   => '/opt/aem,
  user    => 'vagrant',
  group   => 'vagrant',
}

Aem::Instance['aem'] ~> Aem::Service['aem']
~~~

## Custom Home Directory Service Example

In the event you changed the default AEM installation folder:

~~~
aem::instance { 'aem' :
  source  => '/path/to/aem-quickstart.jar',
  service => 'unmanaged',
  home    => '/opt/aem/author',
}

aem::service { 'aem' :
  home    => '/opt/aem/author',
}

Aem::Instance['aem'] ~> Aem::Service['aem']
~~~
