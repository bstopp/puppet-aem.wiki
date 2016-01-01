
## Minimal Example

This is the minimal required `aem::instance` resource definition to install AEM.

~~~
aem::instance { 'aem' :
  source => '/path/to/aem-quickstart.jar',
}
~~~

It configures AEM with the following:

**Home Directory:** /opt/aem
**User:** 'aem'
**Installation group:** 'aem'
**

|   |   |
|---|---|
|   |   |
|   |   |
|   |   |
|   |   |