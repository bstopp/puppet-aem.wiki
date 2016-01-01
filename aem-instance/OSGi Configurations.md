
## Specify OSGi Configurations Example

### Single Configuration

You can provide OSGi configurations to be applied prior to the initial AEM Startup. This is necessary for some OSGi settings such as using MongoDB for document node storage or Amazon's S3 Data store. (See [AEM documentation](https://docs.adobe.com/docs/en/aem/6-1/deploy/platform/data-store-config.html))

This parameter creates `aem::osgi::config` resources with *type => file*

~~~

$osgi = {
  'org.apache.jackrabbit.oak.plugins.document.DocumentNodeStoreService' => {
    'mongouri'        => 'mongodb://localhost:27017',
    'db'              => 'aem',
    'customBlobStore' => true,
  },
  'org.apache.jackrabbit.oak.plugins.blob.datastore.S3DataStore' => {
    'accessKey' => 'username',
    'secretKey' => 'password',
    's3Bucket'  => 'bucket-name',
    's3Region'  => 'aws-region',
  }
}

aem::instance { 'aem' :
  source       => '/path/to/aem-quickstart.jar',
  osgi_configs => $osgi,
}
~~~

**AEM will be configured as defined in the [Minimal Example](https://github.com/bstopp/puppet-aem/wiki/Minimal), with the following additions:**

* Use Mongo for the Document Store

### Multiple Configurations

You can provide an array of OSGi configurations to be applied.

~~~

$osgi = [
  {
    'org.apache.jackrabbit.oak.plugins.document.DocumentNodeStoreService' => {
      'mongouri'        => 'mongodb://localhost:27017',
      'db'              => 'aem',
      'customBlobStore' => true,
    },
    'org.apache.jackrabbit.oak.plugins.blob.datastore.S3DataStore' => {
      'accessKey' => 'username',
      'secretKey' => 'password',
      's3Bucket'  => 'bucket-name',
      's3Region'  => 'aws-region',
    }
  }
]

aem::instance { 'aem' :
  source       => '/path/to/aem-quickstart.jar',
  osgi_configs => $osgi,
}
~~~

**AEM will be configured as defined in the [Minimal Example](https://github.com/bstopp/puppet-aem/wiki/Minimal), with the following additions:**

* Use Mongo for the Document Store
* Use Amazon's S3 Bucket for the Blob Data Store

### Factory Service Configuration

OSGi configurations support Factory defintions as well; as is used for configuring the Sling Log Manager:

~~~

$osgi = {
  'org.apache.jackrabbit.oak.plugins.document.DocumentNodeStoreService' => {
    'mongouri'        => 'mongodb://localhost:27017',
    'db'              => 'aem',
    'customBlobStore' => true,
  }
}

aem::instance { 'aem' :
  source       => '/path/to/aem-quickstart.jar',
  osgi_configs => $osgi,
}
~~~

**AEM will be configured as defined in the [Minimal Example](https://github.com/bstopp/puppet-aem/wiki/Minimal), with the following additions:**

* An additional Sling Log configuration, writing to the file *example.log*
