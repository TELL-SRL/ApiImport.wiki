## How do I use ApiImport?

### Access it directly through Magento models

``` php
require_once 'app/Mage.php';

Mage::init();

$api = Mage::getModel('api_import/import_api');
$api->importEntities($anArrayWithYourEntities, $entityType);
```
### Access it through the Magento Webservices API (any SOAP/XMLRPC capable language)

``` php
require_once 'app/Mage.php';

Mage::init();

/*
 * Get an XmlRpc client.
 */
$client = new Zend_XmlRpc_Client(Mage::getBaseUrl(Mage_Core_Model_Store::URL_TYPE_WEB) . 'api/xmlrpc/');

/*
 * Set an infinite time-out.
 */
$client->getHttpClient()->setConfig(array('timeout' => -1));

/*
 * Login to webservices and obtain session.
 */
$session = $client->call('login', array($yourApiUser, $yourApiKey));

/*
 * Do your import.
 */
$client->call('call', array($session, 'import.importEntities', array($anArrayWithYourEntities, $entityType)));

/*
 * Clean up.
 */
$client->call('endSession', array($session));
```

The second parameter to importEntities specifies what kind of entity is imported. By default it will assume you are importing products. If you want to import a different kind of entity, use the return value of any of these methods:

1. ``Mage_ImportExport_Model_Export_Entity_Product::getEntityTypeCode()``
2. ``Mage_ImportExport_Model_Export_Entity_Customer::getEntityTypeCode()``
3. ... in the future, a category entity type.

## What Magento versions are supported?

ApiImport is intentionally only compatible with **Magento 1.6+**.

There were good reasons for not making it compatible with 1.5, but if you absolutely must:

1. Add the following config.xml node: config -> global -> models -> api_import_resource -> deprecatedNode = api_import_mysql4
2. Implement proxy resource classes with the old Mysql4 naming convention and then have them extend from the current resource models.

No bug reports will be considered for 1.5 installs.