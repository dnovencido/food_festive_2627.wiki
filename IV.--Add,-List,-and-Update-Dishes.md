# Add, List, and Update Dishes

This page documents the dish management features implemented in the Food Festive PHP application.

## Feature overview

| Feature | Route | Main code |
| --- | --- | --- |
| List dishes | `/dishes` | `src/dishes.php` |
| Add a dish | `/new` | `src/new.php` |
| Update a dish | `/edit?id={dish_id}` | `src/edit.php` |
| Shared database operations | — | `src/models/dish.php` |
| Shared add/edit form | — | `src/layouts/_form-dish.php` |

All dish pages require an authenticated session:

```php
include "session.php";
include "require_login.php";
```

If the user is not logged in, `require_login.php` redirects them:

```php
if (!isset($_SESSION['id'])) {
    header("Location: login");
}
```

## Prerequisite: Database structure

Before using the add, list, or update features, make sure that:

- The `db_food_festive` database has been created.
- The `users` table has been created.
- The `dishes` table has been created using the SQL structure below.
- The PHP application can connect to the MySQL container through `mysql_db`.

The dish model reads and writes the `dishes` table and connects each dish to its creator through `user_id`.

```sql
-- phpMyAdmin SQL Dump
-- version 5.2.1
-- Host: mysql_db
-- Server version: 9.1.0

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
START TRANSACTION;
SET time_zone = "+00:00";

CREATE TABLE `dishes` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `user_id` INT NOT NULL,
  `name` VARCHAR(55) NOT NULL,
  `thumbnail` LONGBLOB NOT NULL,
  `updated_at` DATETIME DEFAULT NULL,
  `created_at` DATETIME NOT NULL,
  PRIMARY KEY (`id`),
  KEY `user_id` (`user_id`),
  CONSTRAINT `dishes_ibfk_1`
    FOREIGN KEY (`user_id`)
    REFERENCES `users` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE
) ENGINE=InnoDB
DEFAULT CHARSET=utf8mb4
COLLATE=utf8mb4_0900_ai_ci;

COMMIT;
```

The application stores the uploaded thumbnail as binary image data in the `thumbnail` column. The foreign key connects each dish to a record in the `users` table. Deleting a user also deletes that user's dishes because the relationship uses `ON DELETE CASCADE`.

> **Schema/code note:** The current PHP code in `src/models/dish.php`, `src/new.php`, and `src/edit.php` reads and writes a `price` column. The SQL structure above does not define `price`, so the current add, list, and update queries will fail unless the PHP code is changed or a `price` column is added to the table.

## 1. Add a dish

### Step 1: Open the add-dish page

From the dish list, select **Add New Dish**, or open `/new` directly.

```php
<a href="/new" class="btn btn-sm btn-rounded">Add New Dish</a>
```

### Step 2: Complete the form

The shared form in `src/layouts/_form-dish.php` collects the dish name, price, and thumbnail:

```php
<form method="post" enctype="multipart/form-data">
    <label for="name">Name:</label>
    <input type="text" name="name" value="<?= $_POST['name'] ?>" />

    <label for="price">Price:</label>
    <input type="number" name="price" value="<?= $_POST['price'] ?>" />

    <label for="thumbnail">Thumbnail</label>
    <input type="file" name="thumbnail" accept="image/*" />

    <input type="submit" name="submit" value="Save" />
</form>
```

The `multipart/form-data` encoding is required for uploading the image file.

### Step 3: Validate the submitted data

`src/new.php` sends the form values and uploaded file to `validate_form_dish()`:

```php
if (isset($_POST['submit'])) {
    $errors = validate_form_dish(
        $_POST['name'],
        $_POST['price'],
        $_POST['thumbnail'],
        $_FILES['thumbnail']['tmp_name']
    );

    if (empty($errors)) {
        // Save the dish after validation succeeds.
    }
}
```

The model checks the required fields:

```php
function validate_form_dish($name, $price, $thumbnail, $thumbnail_tmp_name) {
    $validation_errors = [];

    if (!$name) {
        $validation_errors[] = "Name is required.";
    }

    if (!$price) {
        $validation_errors[] = "Price is required.";
    }

    if (!$thumbnail && !$thumbnail_tmp_name) {
        $validation_errors[] = "The thumbnail of the blog is required.";
    }

    return $validation_errors;
}
```

### Step 4: Save the dish

After validation, the uploaded file is read and passed to `save_dish()` together with the logged-in user's ID:

```php
$save_dish = save_dish(
    $_POST['name'],
    $_SESSION['id'],
    $_POST['price'],
    file_get_contents($_FILES['thumbnail']['tmp_name'])
);
```

When no dish ID is supplied, `save_dish()` inserts a new record:

```php
if ($id == null) {
    $query = "INSERT INTO dishes
        (user_id, name, price, thumbnail, created_at)
        VALUES ('" . $user_id . "', '" . $name . "', '" . $price . "',
                '" . $thumbnail . "', '" . $date_created . "')";
}

if ($conn->query($query)) {
    $flag = true;
}

return $flag;
```

### Step 5: Redirect after saving

```php
if ($save_dish) {
    $_SESSION['flash_message'] = "You have successfully added a dish.";
    header("Location: /dishes");
} else {
    $errors[] = "Could not create a dish. Please try again later.";
}
```

## 2. List dishes

### Step 1: Load the requested page

`src/dishes.php` reads the `page_no` query parameter. If it is not provided, page 1 is used:

```php
$page_no = isset($_GET['page_no']) ? $_GET['page_no'] : 1;
$offset = get_offset($page_no);

$dish_data = get_all_dishes([], [
    'offset' => $offset,
    'total_records_per_page' => TOTAL_RECORDS_PER_PAGE
]);

$dishes = $dish_data['result'] ?? [];
$total_records = $dish_data['total'] ?? 0;
```

The pagination helper displays 10 dishes per page:

```php
define('TOTAL_RECORDS_PER_PAGE', 10);

function get_offset($page_no) {
    return ($page_no - 1) * TOTAL_RECORDS_PER_PAGE;
}
```

### Step 2: Query the dishes

`get_all_dishes()` joins `dishes` with `users` so the list can display the creator's name:

```php
$query = "SELECT d.id, d.name, d.price, d.thumbnail,
                 u.name AS created_by, d.created_at, d.updated_at
          FROM dishes AS d
          INNER JOIN users AS u ON u.id = d.user_id";

$query .= " ORDER BY d.id DESC";
$query .= " LIMIT {$pagination['offset']},
                   {$pagination['total_records_per_page']}";
```

The query result is rendered in a table:

```php
<?php foreach ($dishes as $row) { ?>
    <tr>
        <td>
            <img src="data:image/jpeg;base64,<?= base64_encode($row['thumbnail']) ?>"
                 alt="<?= $row['name'] ?>" />
        </td>
        <td><?= $row['name'] ?></td>
        <td>₱<?= number_format($row['price'], 2, '.', ',') ?></td>
        <td>
            <?= !empty($row['updated_at'])
                ? date('M d, Y @ h:i a', strtotime($row['updated_at']))
                : '-' ?>
        </td>
        <td><?= date('M d, Y @ h:i a', strtotime($row['created_at'])) ?></td>
        <td>
            <a href="/edit?id=<?= $row['id'] ?>">Edit</a>
            <a href="#" class="btn-delete" data-id="<?= $row['id'] ?>">Delete</a>
        </td>
    </tr>
<?php } ?>
```

If there are no results, the page displays **No dishes to be displayed...**.

## 3. Update a dish

### Step 1: Select a dish to edit

The list creates an edit link containing the dish ID:

```php
<a href="/edit?id=<?= $row['id'] ?>">Edit</a>
```

The edit page retrieves the selected dish with `view_dish()`:

```php
if (array_key_exists("id", $_GET)) {
    $dish = view_dish($_GET['id']);
    $dish_id = $dish['id'];
}
```

### Step 2: Pre-fill the form

The existing name, price, and thumbnail are placed into `$_POST` so the shared form can display them:

```php
$_POST = [
    'name' => $dish['name'],
    'price' => $dish['price'],
    'thumbnail' => base64_encode($dish['thumbnail']),
];
```

The thumbnail is previewed using a data URL:

```php
<?php if (!empty($_POST['thumbnail'])) { ?>
    <img src="data:image/jpeg;base64,<?= $_POST['thumbnail'] ?>"
         alt="Current thumbnail" width="300" />
<?php } ?>
```

### Step 3: Submit the changes

If no new thumbnail is selected, the existing image is retained:

```php
$errors = validate_form_dish(
    $_POST['name'],
    $_POST['price'],
    $_POST['thumbnail'],
    $_FILES['thumbnail']['tmp_name']
);

if (empty($errors)) {
    $thumbnail = empty($_FILES['thumbnail']['tmp_name'])
        ? $dish['thumbnail']
        : file_get_contents($_FILES['thumbnail']['tmp_name']);

    $save_dish = save_dish(
        $_POST['name'],
        $_SESSION['id'],
        $_POST['price'],
        $thumbnail,
        $dish_id
    );
}
```

### Step 4: Update the database record

When an ID is provided, `save_dish()` updates the record instead of inserting a new one:

```php
$last_updated = date('Y-m-d H:i:s');

$query = "UPDATE dishes SET
            name = '" . $name . "',
            price = '" . $price . "',
            thumbnail = '" . $thumbnail . "',
            updated_at = '" . $last_updated . "'
          WHERE id = '" . $id . "'";
```

On success, the application returns to the dish list:

```php
if ($save_dish) {
    $_SESSION['flash_message'] = "You have successfully updated a dish.";
    header("Location: /dishes");
} else {
    $errors[] = "Could not update the dish. Please try again later.";
}
```

## Flash messages and errors

Success messages are stored in the session and rendered by `src/layouts/_messages.php`:

```php
<div class="alert alert-success">
    <p>
        <?= $_SESSION['flash_message'] ?>
        <?php unset($_SESSION['flash_message']); ?>
    </p>
</div>
```

Validation errors are rendered by `src/layouts/_errors.php`:

```php
<div class="alert alert-danger">
    <ul>
        <?php foreach ($errors as $row) { ?>
            <li><?= $row ?></li>
        <?php } ?>
    </ul>
</div>
```

## End-to-end test checklist

- [ ] A logged-in user can open `/dishes`.
- [ ] `/new` displays the add-dish form.
- [ ] A dish requires a name, price, and thumbnail.
- [ ] A valid dish is inserted into the `dishes` table.
- [ ] A successful add redirects to `/dishes` and displays a success message.
- [ ] The dish list displays the thumbnail, name, price, and dates.
- [ ] Pagination displays 10 dishes per page.
- [ ] Selecting **Edit** opens `/edit?id={dish_id}` with existing values.
- [ ] Updating without a new thumbnail keeps the existing thumbnail.
- [ ] Updating with a new thumbnail replaces the stored thumbnail.
- [ ] A successful update redirects to `/dishes` and displays a success message.
- [ ] A logged-out user is redirected to login from all dish pages.

## Implementation notes

- The current `validate_form_dish()` code contains a likely length-validation typo: `strlen($name < 20)` compares the name to `20` before calling `strlen()`. If a minimum name length is required, use a condition such as `strlen($name) < 5`.
- The current update query selects a dish by ID but does not restrict the update by `user_id`; add an ownership check if users should only update their own dishes.
- The file upload is accepted based on the browser's `accept="image/*"` attribute. Production code should also validate the file type and size on the server.
