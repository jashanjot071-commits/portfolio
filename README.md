<html>
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>My_Portfolio</title>
        <style>
            body{
                background-image:url("portfolio.png");
                background-repeat: no-repeat;
                background-position: center;
                background-size: cover;
                background-attachment: fixed;
                font-family: Arial, Helvetica, sans-serif;
                text-align: justify;
                margin: 0;
                padding: 0;
            }

            h1{
                text-align: center;
                color: black;
                margin: 0;
            }

            header{
                background-color: transparent;
                color: white;
                padding: 0.1px;
                text-align: center;
            }

            .navbar {
                display: flex;
                background-color: lavenderblush;
                justify-content: flex-end;
                align-items: center;
                padding: 10px 20px;
            }

            .navbar a {
                color: black;
                padding: 14px 20px;
                text-decoration: none;
                margin-left: 10px;          
                transition: 0.3s;
            }

            .navbar a:hover {
                background-color: blue;
                border-radius: 5px;
                color: white;
                padding: 14px 20px;
            }

            .navbar .my{
                margin-right: auto;
                font-weight: bolder;
                font-size: 150%;
            }

            .head{
                display: flex;
                color: rgb(35, 108, 198);
                background-color: transparent;
                margin-left: 10%;
                margin-right: 10%;
                border: 1px;
            }

            .head img{
                width: 150px;
                border-radius: 10px;
                margin-left: 25%;
            }

        </style>
    </head>

    <body>
       <div class="navbar">
        <span class="my" style="color: black;">My_Portfolio</span>
        <a href="portfolio_about.html" class="navbar">💬About</a>
        <a href="portfolio_skills.html" class="navbar">🛠️Skills</a>
        <a href="portfolio_interests.html" class="navbar">🚀Projects / Interests</a>
        <a href="portfolio_contact.html" class="navbar">📞Contact</a>
       </div> 
       
       <h1>👤Header Section</h1>

       <br>
       <br>

       <fieldset class="head">
        <legend style="font-weight: bold; font-size: 200%; color: black;">👤Header</legend>
        <div>
        <br>
        <br>
        <h2>Name:- Jashanjot Singh</h2>
        <h2>Branch:- Computer Science & Engineering</h2>
        <h2>Roll_Number:- 1251</h2>
        </div>
        <img src="pic.png" alt="pic">
       </fieldset>
 
    </body>
</html>
