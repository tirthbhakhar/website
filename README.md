<!doctype html>
<html>
<head>
<title>My Website</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
*{
  box-sizing:border-box;
  margin:0;
  padding:0;
  font-family: Arial, sans-serif;
}

header{
  background:#333;
  color:white;
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:15px;
  flex-wrap:wrap;
}

._logo{
  font-weight:bold;
}

.h_menu{
  display:flex;
  flex-wrap:wrap;
}

.h_menu a{
  color:white;
  text-decoration:none;
  padding:10px 15px;
  font-weight:bold;
}

.h_menu a:hover{
  background:white;
  color:#333;
}

.container{
  display:flex;
  min-height:100vh;
}

aside{
  width:200px;
  background:#f4f4f4;
  padding:15px;
}

.v_menu{
  padding:10px;
  background:#e9e9e9;
  margin-bottom:8px;
}

.v_menu a{
  text-decoration:none;
  color:#333;
}

main{
  flex:1;
  padding:20px;
}

/* 📱 MOBILE VIEW */
@media (max-width:768px){
  .container{
    flex-direction:column;
  }

  aside{
    width:100%;
    display:flex;
    flex-wrap:wrap;
    gap:10px;
  }

  .v_menu{
    flex:1 1 45%;
    text-align:center;
  }

  .h_menu{
    width:100%;
    justify-content:center;
  }
}
</style>
</head>
<body>
        <header>
            <div class="_logo">My Logo</div>
            <div class="h_menu">
                <a href="website.html">Home</a>
                <a href="service.html">Services</a>
                <a href="about.html">About</a>
		<a href="contact.html">Contact</a>
		</div>
        </header>

        <div class="container">
            <aside>
                <div class="v_menu"><a href="dashboard.html">Dashboard</a></div>
                <div class="v_menu"><a href="reports.html">Reports</a></div>
                <div class="v_menu"><a href="users.html">Users</a></div>
                <div class="v_menu"><a href="settings.html">Settings</a></div>
            </aside>

            <main>
                <h1>Main Content Area</h1>
                <p>Hover a Link</p>
            </main>
        </div>

    </body>
</html>
