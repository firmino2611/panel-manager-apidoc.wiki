# Iniciando

## Instalação
Instalando via composer
```javascript
composer require firmino/apidoc
```
Instalando manualmente, adicione a seguinte linha em seu arquivo composer.json:
```javascript
"firmino/apidoc": "dev-master"
```

Registre o ServiceProvider em config/app.php
```php
'providers' => [
      Package\Firmino\Apidoc\Providers\ApiDocServiceProvider::class,
]
```
Registre também o Facade no mesmo arquivo
```php
'aliases' => [
      'Doc' => Package\Firmino\Apidoc\Facades\Apidoc::class,
]
```

## Publicando arquivos

Execute o comando abaixo para publicar os arquivos necessários para a configuração do painel

<pre>$ php artisan vendor:publish --provider="Package\Firmino\Apidoc\Providers\ApiDocServiceProvider"</pre>

**Rode as migrações**

<pre>$ php artisan migrate</pre>