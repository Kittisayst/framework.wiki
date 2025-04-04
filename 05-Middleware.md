ໂອເຄ, ຕໍ່ໄປເຮົາຈະໄປທີ່ພາກສ່ວນທີຫ້າ:

**V. Middleware**

**1. ຄຳອະທິບາຍກ່ຽວກັບ Middleware**

Middleware ແມ່ນຊັ້ນລະຫວ່າງກາງທີ່ສາມາດຈັດການຄຳຮ້ອງຂໍ HTTP ກ່ອນທີ່ມັນຈະໄປຮອດ Controller ຫຼື ຫຼັງຈາກທີ່ Controller ໄດ້ປະມວນຜົນການຕອບສະໜອງ. Middleware ສາມາດໃຊ້ເພື່ອ:

* ກວດສອບສິດທິ (Authentication)
* ກວດສອບການອະນຸຍາດ (Authorization)
* ບັນທຶກຂໍ້ມູນ (Logging)
* ແກ້ໄຂຄຳຮ້ອງຂໍ ຫຼື ການຕອບສະໜອງ
* ແລະອື່ນໆ

**2. ການສ້າງ Middleware**

ເພື່ອສ້າງ Middleware ໃໝ່, ເຈົ້າຕ້ອງສ້າງ Class ໃໝ່ທີ່ Implement Interface ຫຼື ມີ Method ທີ່ເຟຣມເວີກກຳນົດ. ໂດຍທົ່ວໄປ, Middleware ຈະມີ Method `handle()` ທີ່ຮັບ `Request` ແລະ `Closure` ເປັນ Parameter. `Closure` ນີ້ແມ່ນ Callback ທີ່ຈະຖືກເອີ້ນເພື່ອສົ່ງຄຳຮ້ອງຂໍໄປຫາ Middleware ຕໍ່ໄປ ຫຼື ໄປຫາ Controller.

ຕົວຢ່າງ: `AuthMiddleware.php` ([contentFetchId: uploaded:framework.zip/middlewares/AuthMiddleware.php])

```php
<?php

namespace Middlewares;

use Core\Middleware;
use Core\Request;

class AuthMiddleware extends Middleware {

    public function handle(Request $request, $next) {
        if (!isset($_SESSION['user_id'])) {
            // Redirect to login page
            header("Location: /login");
            exit;
        }

        return $next($request);
    }
}
```

**3. ການນຳໃຊ້ Middleware**

ເຟຣມເວີກອາດຈະມີວິທີການກຳນົດວ່າ Middleware ໃດທີ່ຈະຖືກນຳໃຊ້ກັບເສັ້ນທາງ (Route) ໃດ. ນີ້ອາດຈະເຮັດໄດ້ໂດຍການແກ້ໄຂໄຟລ໌ກຳນົດເສັ້ນທາງ (`routes/web.php` ([contentFetchId: uploaded:framework.zip/routes/web.php])) ຫຼື ໄຟລ໌ຕັ້ງຄ່າອື່ນໆ.

ຕົວຢ່າງ (ໃນ `routes/web.php`):

```php
<?php

use Core\Router;

// Apply AuthMiddleware to these routes
Router::add('GET', '/', ['HomeController@index', 'middleware' => AuthMiddleware::class]);
Router::add('GET', '/about', ['HomeController@about', 'middleware' => AuthMiddleware::class]);
Router::add('GET', '/profile', ['UserController@profile', 'middleware' => AuthMiddleware::class]);

// Other routes
Router::add('GET', '/login', 'AuthController@login');
Router::add('POST', '/login', 'AuthController@doLogin');
```