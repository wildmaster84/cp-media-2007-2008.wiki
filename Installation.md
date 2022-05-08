Welcome to the cp-media-2007-2008 wiki!

This is a 2008 media server for club penguin.
To first start off assets from the 2009-2017 media servers will not work due to major differences with the game shell and other things.
If you have access to a media server that is higher than 2008 then please let me know!


## Warning: You NEED Adobe Flash to run the game and play on the server!
I am currently looking for alternatives.



Requirements:
- Adobe Flash
- Chrome or outdated browser with Adobe Flash support.
- python3 (Linux: "sudo apt install pip"  |  Windows: Type "python" into the Command Prompt and the Microsoft Store will direct to download)
- NodeJS (Used for Register Server | Windows/Linux: "https://nodejs.org/en/download/")
- MariaDB (Windows/Linux: "https://mariadb.org/download/")
- Apache2/Xampp/Nginx (Google your preferred web server)
- Register Server ("https://github.com/d3spi/ClubPenguin-JS") [Note: There is a world/login server included, but are not supported]
- Slippers Login+World Server ("https://github.com/wizguin/slippers")


# Installation Setup
1. Download this repository and place it in your web server.
2. Import slippers.sql into your database(Insure 'id' table is AUTO_INCREMENT[A_I])
3. Go to "php/edit.php, php/join.php, php/login.php" and import database info.
4. Download Register server and unzip it anywhere out side of your web server.
5. Go to run.js and replace "`new serverBase('login', xxxx), new serverBase('world', xxxx)`" with "`new serverBase('register', 6113);`"
6. While in the server directory open a console and type "npm install dejavu & npm install xml2js"
7. Run the Register server using "node run.js"
8. Go to the slippers server you downloaded it and open config/config.json, then insert your database
9. After looking at the world config below, type "pip install -r requirments.txt". then "python3 World.py 1" to start it
10. Finally go to http://127.0.0.1 and register an account and enjoy.

config/config.json:
![image](https://user-images.githubusercontent.com/46942741/167280288-16baee55-8161-4626-8db8-8ed2d321c07d.png)

run.js(Register Server):
![image](https://user-images.githubusercontent.com/46942741/167280322-5af6d847-28e1-409c-aa23-bbba3d4184be.png)
