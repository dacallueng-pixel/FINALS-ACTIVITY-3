# FINALS-ACTIVITY-3

Lab 2: Using POST Method

<!DOCTYPE html>
<html>
<body>

<form method="post" action="">
    Name: <input type="text" name="name">
    <input type="submit">
</form>

<?php
if(isset($_POST['name'])) {
    echo "Hello, " . $_POST['name'];
}
?>

</body>
</html>

Lab 3: Multiple Inputs

<!DOCTYPE html>
<html>
<body>

<form method="post" action="">
    Name: <input type="text" name="name"><br><br>

    Email: <input type="email" name="email"><br><br>

    <input type="submit">
</form>

<?php
if(isset($_POST['name']) && isset($_POST['email'])) {

    echo "Name: " . $_POST['name'] . "<br>";
    echo "Email: " . $_POST['email'];

}
?>

</body>
</html>

Lab 4: Form Validation (Required Fields)

<!DOCTYPE html>
<html>
<body>

<form method="post" action="">
    Name: <input type="text" name="name"><br><br>

    Email: <input type="email" name="email"><br><br>

    <input type="submit">
</form>

<?php

if($_SERVER["REQUEST_METHOD"] == "POST") {

    if(empty($_POST['name'])) {
        echo "Name is required<br>";
    }

    if(empty($_POST['email'])) {
        echo "Email is required<br>";
    }

    if(!empty($_POST['name']) && !empty($_POST['email'])) {
        echo "Form submitted successfully!";
    }

}

?>

</body>
</html>

Lab 5: Prevent XSS

<!DOCTYPE html>
<html>
<body>

<form method="post" action="">
    Name: <input type="text" name="name"><br><br>

    Email: <input type="email" name="email"><br><br>

    <input type="submit">
</form>

<?php

if($_SERVER["REQUEST_METHOD"] == "POST") {

    $name = htmlspecialchars($_POST['name']);
    $email = htmlspecialchars($_POST['email']);

    echo "Name: " . $name . "<br>";
    echo "Email: " . $email;
}

?>

</body>
</html>

<script>alert('XSS')</script>
