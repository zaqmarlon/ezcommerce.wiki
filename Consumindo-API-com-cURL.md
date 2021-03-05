```php
<?php
$url = "https://busqueifrn.vercel.app/api/alunos/20171114010037";

$ch = curl_init($url);
curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);
$aluno = json_decode(curl_exec($ch));
```

Vou pesquisar o por quê do CURLOPT_SSL_VERIFYPEER