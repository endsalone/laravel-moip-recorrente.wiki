Instale via composer:

    composer require endsalone/laravel-moip-recorrente

Adicione um __Provider__ dentro de **config/app.php**

    /*
    * Moip
    */
    Moip\Recorrente\RecorrenteServiceProvider::class,


Adicione um __Aliases__ dentro de **config/app.php**

    /*
    * Moip
    */
    'MoipRecorrente' => Moip\Recorrente\RecorrenteFacade::class,
    
No terminal na pasta raiz de seu projeto use o comando
   
    php artisan vendor:publish
       