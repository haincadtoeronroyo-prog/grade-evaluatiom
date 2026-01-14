practice.php
<!DOCTYPE html>
<html>
<head>
    <title>Grade Result</title>
</head>
<body>

<?php
$name = $_POST["student_name"];
$program = $_POST["student_program"];
$student_num = $_POST["student_number"];
$raw_grade = $_POST["raw_grade"];

$grade = (int)$raw_grade;

if ($grade < 0 || $grade > 100) {

    echo "Hi, Student $name with number $student_num of $program<br>";
    echo "You're not yet enrolled.<br><br>";
    echo "<img src='images/sad.png' width='100'>";

} else {

    if ($grade >= 98 && $grade <= 100) {
        $equivalent = "1.0";
        $message = "Congrats Excellent";
        $emoji = "happy.png";
    } elseif ($grade >= 95 && $grade <= 97) {
        $equivalent = "1.5";
        $message = "Perfect";
        $emoji = "happy.png";
    } elseif ($grade >= 90 && $grade <= 94) {
        $equivalent = "1.75";
        $message = "Very Good";
        $emoji = "happy.png";
    } elseif ($grade >= 86 && $grade <= 89) {
        $equivalent = "2.0";
        $message = "Good";
        $emoji = "happy.png";
    } elseif ($grade >= 75 && $grade <= 84) {
        $equivalent = "3.0";
        $message = "Passed";
        $emoji = "happy.png";
    } else {
        $equivalent = "5.0";
        $message = "Failed";
        $emoji = "sad.png";
    }

    echo "Hi, Student $name with number $student_num of $program your Grade is $grade<br>";
    echo "Equivalent to $equivalent<br>";
    echo "$message<br><br>";
    echo "<img src='images/$emoji' width='100'>";
}
?>

</body>
</html>



<!DOCTYPE html>
<html>
<head>
    <title>Grade Evaluation System</title>
</head>
<body>

<h2>Grade Evaluation System</h2>

<form action="practice.php" method="POST">
    Name: <br>
    <input type="text" name="student_name" required><br><br>

    Program: <br>
    <input type="text" name="student_program" required><br><br>

    Student Number: <br>
    <input type="text" name="student_number" required><br><br>

    Grade: <br>
    <input type="number" name="raw_grade" required><br><br>

    <input type="submit" value="ENTER">
</form>

</body>
</html>
