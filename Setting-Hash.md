Laravel 11.x

laravel menggunakan hash bcrypt untuk mengcrypt password, anda bisa mengatur hash dengan membuat file

conf/has.conf

```
<?php

return [

    'driver' => env('HASHING_DRIVER', 'bcrypt'),

    'bcrypt' => [
        'rounds' => 10, // Anda bisa mengubah ini sesuai kebutuhan
    ],

    'argon' => [
        'memory' => 1024,
        'threads' => 2,
        'time' => 2,
    ],

];

```