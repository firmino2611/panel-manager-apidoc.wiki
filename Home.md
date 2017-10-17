# Iniciando

## Instalação
Instalando via composer
<pre>composer require firmino/apidoc</pre>

Instalando manualmente, adicione a seguinte linha em seu arquivo composer.json:
<pre>"firmino/apidoc": "dev-master"</pre>

Registre o ServiceProvider em config/app.php
<pre>'providers' => [
      Package\Firmino\Apidoc\Providers\ApiDocServiceProvider::class,
]</pre>

Registre também o Facade no mesmo arquivo
<pre>'aliases' => [
      'Doc' => Package\Firmino\Apidoc\Facades\Apidoc::class,
]</pre>

## Publicando arquivos

Execute o comando abaixo para publicar os arquivos necessários para a configuração do painel
<pre>php artisan vendor:publish --provider="Package\Firmino\Apidoc\Providers\ApiDocServiceProvider"</pre>

Rode as migrações

<pre>php artisan migrate</pre>