**III. ການສ້າງໜ້າເວັບ**

**1. ການກຳນົດເສັ້ນທາງ (Routing)**

Routing ແມ່ນຂະບວນການກຳນົດວ່າ URL ແຕ່ລະອັນໃນເວັບແອັບພລິເຄຊັນຂອງເຈົ້າຈະຖືກສົ່ງໄປຫາ Controller ໃດເພື່ອຈັດການ. ໃນເຟຣມເວີກນີ້, ການກຳນົດເສັ້ນທາງແມ່ນເຮັດໄດ້ໂດຍການແກ້ໄຂໄຟລ໌ `routes/web.php`.

ຕົວຢ່າງ:

```php
<?php

use Core\Router;

Router::add('GET', '/', 'HomeController@index');
Router::add('GET', '/about', 'HomeController@about');
Router::add('GET', '/contact', 'HomeController@contact');
```

* `Router::add()` ແມ່ນຟັງຊັນທີ່ໃຊ້ເພີ່ມເສັ້ນທາງໃໝ່.
* `'GET'` ແມ່ນ HTTP method (ສາມາດເປັນ 'GET', 'POST', 'PUT', 'DELETE', ແລະອື່ນໆ).
* `'/'` ແມ່ນ URL path.
* `'HomeController@index'` ແມ່ນ Controller ແລະ Method ທີ່ຈະຖືກເອີ້ນເມື່ອຜູ້ໃຊ້ເຂົ້າເຖິງ URL ນັ້ນ.

**2. ການສ້າງຄອນໂທລເລີ (Controller)**

Controller ແມ່ນ Class ທີ່ຈັດການຄຳຮ້ອງຂໍຂອງຜູ້ໃຊ້ ແລະ ເຊື່ອມຕໍ່ Model ແລະ View. Controller ຈະດຶງຂໍ້ມູນຈາກ Model, ສົ່ງຂໍ້ມູນໄປຫາ View, ແລະ ຈັດການກັບ Logic ຂອງແອັບພລິເຄຊັນ.

ຕົວຢ່າງ: `HomeController.php`

```php
<?php

namespace Controllers;

use Core\Controller;

class HomeController extends Controller {

    public function index() {
        $this->view('home/index');
    }

    public function about() {
        $this->view('home/about');
    }

    public function contact() {
        $this->view('home/contact');
    }
}
```

* `$this->view()` ແມ່ນຟັງຊັນທີ່ໃຊ້ Load View.

**3. ການສ້າງວິວ (View)**

View ແມ່ນໄຟລ໌ທີ່ໃຊ້ສະແດງຜົນຂໍ້ມູນໃຫ້ຜູ້ໃຊ້. View ສາມາດມີ HTML, CSS, JavaScript, ແລະ PHP code.

ຕົວຢ່າງ: `views/home/index.php`

```php
<!DOCTYPE html>
<html>
<head>
    <title>Home</title>
</head>
<body>
    <h1>Welcome to the Home Page!</h1>
</body>
</html>
```

**4. ການສົ່ງຂໍ້ມູນລະຫວ່າງຄອນໂທລເລີ ແລະ ວິວ**

Controller ສາມາດສົ່ງຂໍ້ມູນໄປຫາ View ໄດ້ໂດຍການສົ່ງ Array ຂອງຂໍ້ມູນເປັນ Parameter ທີສອງຂອງຟັງຊັນ `$this->view()`.

ຕົວຢ່າງ (ໃນ Controller):

```php
public function index() {
    $data = ['name' => 'John Doe', 'age' => 30];
    $this->view('home/index', $data);
}
```

ຕົວຢ່າງ (ໃນ View):

```php
<h1>Welcome, <?php echo $name; ?>!</h1>
<p>You are <?php echo $age; ?> years old.</p>
```