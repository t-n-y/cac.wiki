Pour utiliser Mandrill en local (en attendant un vrai certifical SSL) et si vous obtenez l'erreur : 
API call to messages/send failed: SSL certificate problem: unable to get local issuer certificate

Allez dans vendor/mandrill/src/Mandrill.php

A la ligne 65 vous trouverez :
$this->ch = curl_init();
curl_setopt($this->ch, CURLOPT_USERAGENT, 'Mandrill-PHP/1.0.54');

Ajoutez entre les deux :
curl_setopt($this->ch, CURLOPT_SSL_VERIFYHOST, 0);
curl_setopt($this->ch, CURLOPT_SSL_VERIFYPEER, 0);

Le fichier doit maintenant ressembler à ça :
$this->ch = curl_init();
curl_setopt($this->ch, CURLOPT_SSL_VERIFYHOST, 0);
curl_setopt($this->ch, CURLOPT_SSL_VERIFYPEER, 0);
curl_setopt($this->ch, CURLOPT_USERAGENT, 'Mandrill-PHP/1.0.54');

C'est ok ;) (Mais pas safe du TOUT ! Uniquement en local !)