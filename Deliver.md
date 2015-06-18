```php
// require composer autoload
require_once dirname(__FILE__).'/../vendor/autoload.php';

// using namespase
use jackkum\PHPPDU\PDU;

try {
  $pdu = PDU::parse('...');
} catch(Exception $ex){
  // some error, maybe it is not a delivery string or incorrect
}

// not completed... 
```