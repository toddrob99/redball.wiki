Before running redball, ensure you have Python 3 installed, preferably Python 3.6+. Python 2.7 support is ending soon, and redball is only tested and expected to work with Python 3.

Install apscheduler via pip for database backup and other scheduled task support (`pip install apscheduler`).

Also install praw and requests via pip if you'll be using the built-in bot types or reddit authorization management (`pip install praw`, `pip install requests`).

Install pyOpenSSL (`pip install pyOpenSSL`) if you will be enabling HTTPS. This is highly recommended if you plan to make the web interface internet-facing. You will need to provide the SSL certificate, private key, and certificate chain if applicable in System Config.

Download redball from [GitHub](https://github.com/toddrob99/redball/) and run `redball.py` from the root directory of the code.

Application startup will be logged to logs\redball.log by default. To enable debug logging in the console, use the `-v` or `--verbose` command line argument (`redball.py -v`). 
To disable console logging during startup, use the `-q` or `--quiet` command line argument (`redball.py -q`). To manage logging settings outside the startup process, go to the System Config page of the web interface.