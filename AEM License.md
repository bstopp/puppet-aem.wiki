
The `aem::license` resource definition is used to create and manage an AEM license file.

## Default License Example

This is an example for defining an AEM instance, and a license.

~~~ puppet
aem::instance { 'aem' :
  source         => '/path/to/aem-quickstart.jar',
}

aem::license { 'aem' :
  customer    => 'Customer Name',
  home        => '/opt/aem',
  license_key => 'enter-your-key-here',
  version     => '6.1.0',
}

# Ensure the service doesn't start before license is available

Aem::License['aem'] ~> Aem::Service['aem-aem']
~~~

*The default service definition created for AEM is pre-pended with 'aem-', to ensure uniqueness, thus the service reference is 'aem-aem'.*

## Custom User/Group License Example

In the event you changed the default AEM user/group.

~~~ puppet
aem::instance { 'aem' :
  source  => '/path/to/aem-quickstart.jar',
  service => 'unmanaged',
  user    => 'vagrant',
  group   => 'vagrant',
}

aem::license { 'aem' :
  customer    => 'Customer Name',
  home        => '/opt/aem',
  license_key => 'enter-your-key-here',
  version     => '6.1.0',
  user    => 'vagrant',
  group   => 'vagrant',
}

Aem::License['aem'] ~> Aem::Service['aem-aem']
~~~

## Custom Home Directory Example

In the event you changed the default AEM installation folder:

~~~ puppet
aem::instance { 'aem' :
  source => '/path/to/aem-quickstart.jar',
  home   => '/opt/aem/author',
}

aem::license { 'aem' :
  customer    => 'Customer Name',
  home        => '/opt/aem/author',
  license_key => 'enter-your-key-here',
  version     => '6.1.0',
}

Aem::License['aem'] ~> Aem::Service['aem-aem']
~~~
