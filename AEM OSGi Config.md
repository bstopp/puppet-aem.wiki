
The `aem::osgi::config` resource allows you can create and manage OSGi configurations for an AEM instance. 

## File Type Example

If the **type** is set to *file*, a file will be created in the *<home>/crx-quickstart/install* folder.

This example sets the Referrer Filter to allow the host *author.localhost* and *vagrant.localhost*.

~~~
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

~~~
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

~~~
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
