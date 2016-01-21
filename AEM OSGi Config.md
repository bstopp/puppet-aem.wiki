
The `aem::osgi::config` resource allows you can create and manage OSGi configurations for an AEM instance. 

**Note**: OSGi Configuraton Factories are not supported; Felix does not have a mechanism for correctly defining them via a file, and you cannot assign the Service PID via the console.

## File Type Example

If the **type** is set to *file*, a file will be created in the *<home>/crx-quickstart/install* folder.

**Note**: File OSGi Configurations only seem to be ready before the AEM instance starts for the first time. This is a funcion of AEM; not a failure of the module to create the defined file.

This example sets the Referrer Filter to allow the host *author.localhost* and *vagrant.localhost*.

~~~ puppet
$cfgs = {
  'allow.hosts' => ['author.localhost', 'vagrant.localhost']
}

aem::osgi::config { 'org.apache.sling.security.impl.ReferrerFilter' :
  ensure     => 'present',
  properties => $cfgs,
  group      => 'admin',
  home       => '/opt/aem/author',
  type       => 'file',
  user       => 'admin',
}
~~~

## File Type Example w/ PID

If the **type** is set to *file*, a file will be created in the *<home>/crx-quickstart/install* folder.

**Note**: File OSGi Configurations only seem to be ready before the AEM instance starts for the first time. This is a funcion of AEM; not a failure of the module to create the defined file.

This example sets the Referrer Filter to allow the host *author.localhost* and *vagrant.localhost*.

~~~ puppet
$cfgs = {
  'allow.hosts' => ['author.localhost', 'vagrant.localhost']
}

aem::osgi::config { 'org.apache.sling.security.impl.ReferrerFilter-Author' :
  ensure     => 'present',
  pid        => 'org.apache.sling.security.impl.ReferrerFilter',
  properties => $cfgs,
  group      => 'admin',
  home       => '/opt/aem/author',
  type       => 'file',
  user       => 'admin',
}
~~~

## Console Examples

If **type** is set to *console*, the provider will use a API call to the Felix Web Console to update the OSGi configuration

### Remove Existing

Setting the **handle_missing** parameter to *remove* will delete any existing settings and only pass the specified parameters.

By default the Sling Default Get Servlet is configured with:

* aliases => *xml:pdf*
* index.files => *[ 'index', 'index.html' ]*
* enable.json => *true*
* json.maximumresults => *1000*

The following will remove all of the values above and replace it with:

* index.files => *[ 'index', 'index.html', 'index.htm' ]*

~~~ puppet
$cfgs = {
  'index.files' => [ 'index', 'index.html', 'index.htm' ]
}

aem::osgi::config { 'org.apache.sling.security.impl.ReferrerFilter' :
  ensure         => present,
  properties     => \$cfgs,
  handle_missing => \"remove\",
  home           => \"/opt/aem/author\",
  password       => \"admin\",
  type           => \"console\",
  username       => \"admin\",
}
~~~

### Merge Existing 

Setting the **handle_missing** parameter to *merge* will ensure any already existing parameters are still set, even if not specified in the Puppet resource definition.

By default the Sling Default Get Servlet is configured with:

* aliases => *xml:pdf*
* index.files => *[ 'index', 'index.html' ]*
* enable.json => *true*
* json.maximumresults => *1000*

The following will remove all of the values above and replace it with:

* aliases => *xml:pdf*
* index.files => *[ 'index', 'index.html', 'index.htm' ]*
* enable.json => *true*
* json.maximumresults => *1000*

~~~ puppet
$cfgs = {
  'index.files' => [ 'index', 'index.html', 'index.htm' ]
}

aem::osgi::config { 'org.apache.sling.security.impl.ReferrerFilter' :
  ensure         => present,
  properties     => \$cfgs,
  handle_missing => \"merge\",
  home           => \"/opt/aem/author\",
  password       => \"admin\",
  type           => \"console\",
  username       => \"admin\",
}
~~~

### Existing w/ PID

Setting the **handle_missing** parameter to *merge* will ensure any already existing parameters are still set, even if not specified in the Puppet resource definition.

By default the Sling Default Get Servlet is configured with:

* aliases => *xml:pdf*
* index.files => *[ 'index', 'index.html' ]*
* enable.json => *true*
* json.maximumresults => *1000*

The following will remove all of the values above and replace it with:

* aliases => *xml:pdf*
* index.files => *[ 'index', 'index.html', 'index.htm' ]*
* enable.json => *true*
* json.maximumresults => *1000*

~~~ puppet
$cfgs = {
  'index.files' => [ 'index', 'index.html', 'index.htm' ]
}

aem::osgi::config { 'org.apache.sling.security.impl.ReferrerFilter-Author' :
  ensure         => present,
  pid            => 'org.apache.sling.security.impl.ReferrerFilter',
  properties     => \$cfgs,
  handle_missing => \"merge\",
  home           => \"/opt/aem/author\",
  password       => \"admin\",
  type           => \"console\",
  username       => \"admin\",
}
~~~
