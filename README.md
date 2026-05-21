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

Lab 6: Email Validation

<!DOCTYPE html>
<html>
<body>

<form method="post" action="">
    Email: <input type="text" name="email">
    <input type="submit">
</form>

<?php

if(isset($_POST['email'])) {

    $email = $_POST['email'];

    if(filter_var($email, FILTER_VALIDATE_EMAIL)) {
        echo "Valid Email";
    }
    else {
        echo "Invalid email";
    }
}

?>

</body>
</html>

Lab 7: Radio Buttons

<!DOCTYPE html>
<html>
<body>

<form method="post" action="">

Gender:
<input type="radio" name="gender" value="Male"> Male
<input type="radio" name="gender" value="Female"> Female

<br><br>
<input type="submit">

</form>

<?php

if(isset($_POST['gender'])) {
    echo "Selected Gender: " . $_POST['gender'];
}

?>

</body>
</html>

Lab 8: Dropdown Menu

<!DOCTYPE html>
<html>
<body>

<form method="post" action="">

Select Course:

<select name="course">
    <option value="BSIT">BSIT</option>
    <option value="BSCS">BSCS</option>
    <option value="BSEd">BSEd</option>
</select>

<input type="submit">

</form>

<?php

if(isset($_POST['course'])) {
    echo "Selected Course: " . $_POST['course'];
}

?>

</body>
</html>

Lab 9: Textarea Input

<!DOCTYPE html>
<html>
<body>

<form method="post" action="">

Message:<br>

<textarea name="message" rows="5" cols="30"></textarea>

<br><br>

<input type="submit">

</form>

<?php

if(isset($_POST['message'])) {
    echo "Message: <br>" . $_POST['message'];
}

?>

</body>
</html>

Lab 10: Combined Form

<!DOCTYPE html>
<html>
<body>

<form method="post">

Name:
<input type="text" name="name"><br><br>

Email:
<input type="text" name="email"><br><br>

Gender:
<input type="radio" name="gender" value="Male">Male
<input type="radio" name="gender" value="Female">Female

<br><br>

Course:

<select name="course">
    <option value="BSIT">BSIT</option>
    <option value="BSCS">BSCS</option>
    <option value="BSEd">BSEd</option>
</select>

<br><br>

Message:<br>

<textarea name="message"></textarea>

<br><br>

<input type="submit">

</form>

<?php

if($_SERVER["REQUEST_METHOD"]=="POST"){

$name=htmlspecialchars($_POST['name']);
$email=htmlspecialchars($_POST['email']);
$gender=htmlspecialchars($_POST['gender']);
$course=htmlspecialchars($_POST['course']);
$message=htmlspecialchars($_POST['message']);

if(empty($name)||empty($email)||empty($gender)||empty($message)){

echo "All fields are required";

}
else{

echo "<h3>Submitted Information</h3>";

echo "Name: ".$name."<br>";
echo "Email: ".$email."<br>";
echo "Gender: ".$gender."<br>";
echo "Course: ".$course."<br>";
echo "Message: ".$message;

}

}

?>

</body>
</html>

Lab 11: Self-Processing Form

<!DOCTYPE html>
<html>
<body>

<form method="post"
action="<?php echo htmlspecialchars($_SERVER["PHP_SELF"]); ?>">

Name:
<input type="text" name="name">

<input type="submit">

</form>

<?php

if(isset($_POST['name'])) {

echo "Hello, " . htmlspecialchars($_POST['name']);

}

?>

</body>
</html>

Lab 12: Sticky Form

<!DOCTYPE html>
<html>
<body>

<form method="post">

Name:

<input type="text" name="name"
value="<?php echo isset($_POST['name']) ? $_POST['name'] : ''; ?>">

<br><br>

Email:

<input type="text" name="email"
value="<?php echo isset($_POST['email']) ? $_POST['email'] : ''; ?>">

<br><br>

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

Lab 13: Password Input

<!DOCTYPE html>
<html>
<body>

<form method="post">

Password:
<input type="password" name="password">

<input type="submit">

</form>

<?php

if(isset($_POST['password'])) {

    echo "Password submitted successfully";

}

?>

</body>
</html>

Lab 14: Checkbox Input

<!DOCTYPE html>
<html>
<body>

<form method="post">

Hobbies:<br>

<input type="checkbox" name="hobbies[]" value="Reading"> Reading<br>

<input type="checkbox" name="hobbies[]" value="Gaming"> Gaming<br>

<input type="checkbox" name="hobbies[]" value="Sports"> Sports<br>

<input type="submit">

</form>

<?php

if(isset($_POST['hobbies'])) {

    echo "Selected Hobbies:<br>";

    foreach($_POST['hobbies'] as $hobby){

        echo $hobby . "<br>";

    }
}

?>

</body>
</html>

Lab 15: Form Reset Button

<!DOCTYPE html>
<html>
<body>

<form method="post">

Name:
<input type="text" name="name">

Email:
<input type="text" name="email">

<br><br>

<input type="submit" value="Submit">

<input type="reset" value="Reset">

</form>

</body>
</html>

Lab 16: Number Input Validation

<!DOCTYPE html>
<html>
<body>

<form method="post">

Age:
<input type="number" name="age">

<input type="submit">

</form>

<?php

if(isset($_POST['age'])) {

    $age=$_POST['age'];

    if(is_numeric($age) && $age>=1 && $age<=120){

        echo "Valid age: " . $age;

    }
    else{

        echo "Invalid age";
    }

}

?>

</body>
</html>

Lab 17: Required Attribute (HTML)

<!DOCTYPE html>
<html>
<body>

<form method="post">

Name:
<input type="text" name="name" required>

Email:
<input type="email" name="email" required>

<input type="submit">

</form>

</body>
</html>

Lab 18: GET vs POST Comparison

<!DOCTYPE html>
<html>
<body>

<h3>GET Form</h3>

<form method="get">

Name:
<input type="text" name="getname">

<input type="submit" value="GET Submit">

</form>

<br>

<h3>POST Form</h3>

<form method="post">

Name:
<input type="text" name="postname">

<input type="submit" value="POST Submit">

</form>

<?php

if(isset($_GET['getname'])){

echo "GET Value: " . $_GET['getname'];

}

if(isset($_POST['postname'])){

echo "<br>POST Value: " . $_POST['postname'];

}

?>

</body>
</html>

Lab 19: Form with File Structure

form.php

<!DOCTYPE html>
<html>
<body>

<form method="post" action="process.php">

Name:
<input type="text" name="name">

<input type="submit">

</form>

</body>
</html>

process.php

<?php

if(isset($_POST['name'])){

echo "Hello, " . $_POST['name'];

}

?>

Lab 20: Mini Project – Student Registration Form

<!DOCTYPE html>
<html>
<body>

<h2>Student Registration Form</h2>

<form method="post">

Name:
<input type="text" name="name"><br><br>

Email:
<input type="text" name="email"><br><br>

Gender:
<input type="radio" name="gender" value="Male">Male
<input type="radio" name="gender" value="Female">Female
<br><br>

Course:
<select name="course">
    <option value="">Select Course</option>
    <option value="IT">IT</option>
    <option value="BSCS">BSCS</option>
    <option value="BSEd">BSEd</option>
</select>

<br><br>

Hobbies:<br>

<input type="checkbox" name="hobbies[]" value="Playing Basketball">
Playing Basketball<br>

<input type="checkbox" name="hobbies[]" value="Listening to Music">
Listening to Music<br>

<input type="checkbox" name="hobbies[]" value="Shoot Videos">
Shoot Videos<br>

<input type="checkbox" name="hobbies[]" value="Online Games">
Online Games<br><br>

Message:<br>

<textarea name="message"></textarea>

<br><br>

<input type="submit" value="Register">

</form>

<?php

if($_SERVER["REQUEST_METHOD"]=="POST"){

$name = htmlspecialchars(trim($_POST['name']));
$email = htmlspecialchars(trim($_POST['email']));
$gender = isset($_POST['gender']) ? htmlspecialchars($_POST['gender']) : "";
$course = htmlspecialchars($_POST['course']);
$message = htmlspecialchars(trim($_POST['message']));

$errors = [];

if(empty($name)){
    $errors[] = "Name is required";
}

if(empty($email)){
    $errors[] = "Email is required";
}
elseif(!filter_var($email,FILTER_VALIDATE_EMAIL)){
    $errors[] = "Invalid email";
}

if(empty($gender)){
    $errors[] = "Gender is required";
}

if(empty($course)){
    $errors[] = "Course is required";
}

if(empty($_POST['hobbies'])){
    $errors[] = "Select at least one hobby";
}

if(empty($message)){
    $errors[] = "Message is required";
}

if(count($errors)>0){

    echo "<h3>Errors:</h3>";

    foreach($errors as $error){
        echo $error."<br>";
    }

}
else{

    $hobbies = implode(", ", $_POST['hobbies']);

    echo "<h2>Student Information</h2>";

    echo "Name: ".$name."<br>";
    echo "Email: ".$email."<br>";
    echo "Gender: ".$gender."<br>";
    echo "Course: ".$course."<br>";
    echo "Hobbies: ".$hobbies."<br>";
    echo "Message: ".$message."<br>";
}

}

?>

</body>
</html>
