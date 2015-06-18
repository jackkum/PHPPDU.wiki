```php
// require composer autoload
require_once dirname(__FILE__).'/../vendor/autoload.php';

// using namespase
use jackkum\PHPPDU\Submit;

// create a new Submit pdu
$pdu = new Submit();
// set recipient phone number
$pdu->setAddress("+1234567890");
// set text message
$pdu->setData("How are you?");
// the max length one message could be different, 
// from 70 in unicode to 160 in compressed 
$parts = $pdu->getParts();

foreach($parts as $part){
  $str = (string) $part;
  // here we can send to modem AT-command 
  // AT+CMGS=((strlen($str)/2)-1)\r
  // and modem answer ' >'
  // then send to modem $str . chr(0x1A);
  // and wait answer like +CMGS: 1\r\n 
  // here is come index of message, saved on modem or sim card
  // it can be usefull for wait status report
  // if from modem came string like /\+CDS\: (\d+)\r\n(\w+)\r\n/
  // match[0] - index on store, match[1] - pdu string with type Report
}
```