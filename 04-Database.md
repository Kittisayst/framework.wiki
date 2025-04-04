**IV. ການເຮັດວຽກກັບຖານຂໍ້ມູນ**

**1. ການຕັ້ງຄ່າຖານຂໍ້ມູນ**

ເພື່ອໃຫ້ເຟຣມເວີກສາມາດເຊື່ອມຕໍ່ກັບຖານຂໍ້ມູນຂອງເຈົ້າໄດ້, ເຈົ້າຕ້ອງຕັ້ງຄ່າຂໍ້ມູນການເຊື່ອມຕໍ່ໃນໄຟລ໌ການຕັ້ງຄ່າ. ໂດຍປົກກະຕິແລ້ວ, ຂໍ້ມູນເຫຼົ່ານີ້ຈະປະກອບມີ:

* **Host:** ທີ່ຢູ່ຂອງ Server ຖານຂໍ້ມູນ.
* **Username:** ຊື່ຜູ້ໃຊ້ສຳລັບຖານຂໍ້ມູນ.
* **Password:** ລະຫັດຜ່ານສຳລັບຖານຂໍ້ມູນ.
* **Database Name:** ຊື່ຂອງຖານຂໍ້ມູນທີ່ເຈົ້າຕ້ອງການໃຊ້.

ເຟຣມເວີກນີ້ອາດຈະມີໄຟລ໌ຕັ້ງຄ່າແຍກຕ່າງຫາກສຳລັບຖານຂໍ້ມູນ, ຫຼື ຂໍ້ມູນການເຊື່ອມຕໍ່ອາດຈະຖືກເກັບໄວ້ໃນໄຟລ໌ການຕັ້ງຄ່າທົ່ວໄປ.

**2. ການສ້າງໂມເດລ (Model)**

Model ແມ່ນ Class ທີ່ເປັນຕົວແທນຂອງຕາຕະລາງໃນຖານຂໍ້ມູນຂອງເຈົ້າ. Model ຈັດການກັບການດຶງຂໍ້ມູນ, ການເພີ່ມຂໍ້ມູນ, ການແກ້ໄຂຂໍ້ມູນ, ແລະ ການລຶບຂໍ້ມູນ.

ຕົວຢ່າງ: `UserModel.php`

```php
<?php

namespace Models;

use Core\Model;

class UserModel extends Model {

    protected $table = 'users';

    public function getAllUsers() {
        return $this->all();
    }

    public function getUserById($id) {
        return $this->find($id);
    }

    public function createUser($data) {
        return $this->create($data);
    }

    public function updateUser($id, $data) {
        return $this->update($id, $data);
    }

    public function deleteUser($id) {
        return $this->delete($id);
    }
}
```

* `$table` ແມ່ນຕົວແປທີ່ກຳນົດຊື່ຂອງຕາຕະລາງໃນຖານຂໍ້ມູນ.
* `$this->all()`, `$this->find()`, `$this->create()`, `$this->update()`, ແລະ `$this->delete()` ແມ່ນ Methods ທີ່ເຟຣມເວີກສະໜອງໃຫ້ເພື່ອເຮັດວຽກກັບຖານຂໍ້ມູນ.

**3. ການດຶງຂໍ້ມູນຈາກຖານຂໍ້ມູນ**

Model ສາມາດໃຊ້ເພື່ອດຶງຂໍ້ມູນຈາກຖານຂໍ້ມູນໄດ້.

ຕົວຢ່າງ (ໃນ Controller):

```php
<?php

namespace Controllers;

use Core\Controller;
use Models\UserModel;

class UserController extends Controller {

    public function index() {
        $userModel = new UserModel();
        $users = $userModel->getAllUsers();
        $this->view('user/index', ['users' => $users]);
    }

    public function show($id) {
        $userModel = new UserModel();
        $user = $userModel->getUserById($id);
        $this->view('user/show', ['user' => $user]);
    }
}
```

**4. ການເພີ່ມ, ແກ້ໄຂ ແລະ ລຶບຂໍ້ມູນ**

Model ຍັງສາມາດໃຊ້ເພື່ອເພີ່ມ, ແກ້ໄຂ, ແລະ ລຶບຂໍ້ມູນໃນຖານຂໍ້ມູນໄດ້.

ຕົວຢ່າງ (ໃນ Controller):

```php
public function create() {
    $this->view('user/create');
}

public function store() {
    $userModel = new UserModel();
    $userModel->createUser($_POST);
    $this->redirect('/users');
}

public function edit($id) {
    $userModel = new UserModel();
    $user = $userModel->getUserById($id);
    $this->view('user/edit', ['user' => $user]);
}

public function update($id) {
    $userModel = new UserModel();
    $userModel->updateUser($id, $_POST);
    $this->redirect('/users');
}

public function destroy($id) {
    $userModel = new UserModel();
    $userModel->deleteUser($id);
    $this->redirect('/users');
}
```