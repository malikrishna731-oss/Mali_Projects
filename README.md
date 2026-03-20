<!DOCTYPE html>
<html>
<head>
    <title>Login Page</title>
    <style>
        body {
            font-family: Arial;
            background-color: #f2f2f2;
        }
        .login-box {
            width: 300px;
            margin: 100px auto;
            padding: 20px;
            background: white;
            border-radius: 10px;
            box-shadow: 0px 0px 10px gray;
            text-align: center;
        }
        input {
            width: 90%;
            padding: 10px;
            margin: 10px 0;
        }
        button {
            padding: 10px 20px;
            background: blue;
            color: white;
            border: none;
            cursor: pointer;
        }
        .show-pass {
            font-size: 12px;
            color: gray;
        }
    </style>
</head>

<body>

<div class="login-box">
    <h2>Login</h2>
    
    <input type="text" id="username" placeholder="Username"><br>
    <input type="password" id="password" placeholder="Password"><br>
    
    <button onclick="login()">Login</button>

    <p class="show-pass">Admin Password: <b id="adminPass">admin123</b></p>
    <p id="result"></p>
</div>

<script>
    function login() {
        let user = document.getElementById("username").value;
        let pass = document.getElementById("password").value;

        let adminUser = "admin";
        let adminPass = "admin123";

        if(user === adminUser && pass === adminPass) {
            document.getElementById("result").innerHTML = "✅ Login Successful!";
        } else {
            document.getElementById("result").innerHTML = "❌ Invalid Credentials";
        }
    }
</script>

</body>
</html>
