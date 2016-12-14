Welcome to the Reddit-bot-Sidebar-updater wiki!

To make it run when a Raspberry boots:

Put main.py, config.py and config.json in /home/pi (or other username).

Edit /etc/rc.local, and add:
    cd /home/pi
    python3 main.py &>bot.log &
Before "exit 0".