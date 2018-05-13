Here is a list of commonly encountered problems and how to fix them.

### Uncaught Error: Call to undefined method `mysqli_stmt::get_result()`

**What it means:** the MySQL Native Driver (mysqlnd) is either not installed or not working properly.

**How to fix it:** 
* Install the required package(s). If you don't have root access to your server, contact your hosting company, they might be able to help you. 
* If you are using cPanel then you need these settings to be enabled 

![settings](https://user-images.githubusercontent.com/9097891/39969638-ac2ad05a-56d6-11e8-9597-9bb395431b3e.png)

_Note: workaround for this issue is planned to land in one of the upcoming versions._