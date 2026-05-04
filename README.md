# SPERO
CSIT321 - Capstone Project 2025/2026

#  How to setup and run ( Don't change the directory order and have node.js downloaded.)

Install CoppeliaSim:
 1- Go to "https://www.coppeliarobotics.com/" and click "Download"
 2- click Download on "CoppeliaSim edu"
 3- Once the platform is installed, launch the simulation scene named "NaviBot_scene.ttt"
 4- Don't start simulation.

NOTE: NEVER CLICK ON "Abort Execution" button. Incase you do, restart the backend server. /.env files do not exist here, they are required to run the system

# Running System - all of these in the terminal

 1- run "Set-ExecutionPolicy -Scope Process Bypass"

 2- run "cd backend"

 3- run "python -m venv .venv"

 4- run ".\.venv\Scripts\Activate.ps1"

 5- run "pip install -r requirements.txt"

 6- run "uvicorn app:app --port 8000"

 7- open a new terminal and while keeping the previous one open and run "cd navibot-server"

 8- run "node server.js" or "npm start"

 9- open http://localhost:3000 in ur browser. (to go to the admin flow write "/login" at the end of the url. All links will be shown in terminal)

 10- open a new terminal and run "cd OpenCV" 

 11- run "python -m venv .venv"

 12- run ".\.venv\Scripts\Activate.ps1"

 13- run "pip install -r requirements.txt"

 14- run "python app_camera.py"

 15- open CoppeliaSim , load the scene and play it.
 
 16- After executing a command, make sure to click on "Start/resume simulation".

#  Note: Product scanning feature only works for the following items
Water, Pepsi , Cola, Cheerios, Froot Loops, Lucky Charms

#  Note: Credentials for logging into Admin Dashboard
Username: Omar Morsy
Password: om123
