I'll be using Arch Linux with KDE DE in this example
- Download the latest `TournamentAssistantCore-linux`. I'd recommend using your home directory, just so you don't have to deal with sudo.
- Make `TournamentAssistantCore-linux` executable using your file manager of choice or using `chmod +x /path/to/TournamentAssistantCore-linux`. (In the screenshot I am using nautilus)
![Screenshot_20210203_092620](https://user-images.githubusercontent.com/44728973/106719154-3f209600-6602-11eb-8dff-9772e295de6a.png)
![Screenshot_20210203_092821](https://user-images.githubusercontent.com/44728973/106719162-40ea5980-6602-11eb-9164-7ebc62a68d1a.png)
- Open terminal and run `./TournamentAssistantCore-linux`. If you saved the executable somewhere else you will have to either specify the path to it `./path/to/TournamentAssistantCore-linux` or cd into the directory and then run `./TournamentAssistantCore-linux`. 

**Do not doubleclick the executable, it will run headless and you won't be able to turn it off without killing the process in the terminal or rebooting.**

*in this example I have TournamentAssistantCore-linux in a subfolder in my home directory*
![Screenshot_20210203_103524](https://user-images.githubusercontent.com/44728973/106727262-9414da00-660b-11eb-8bc5-879103bf80cf.png)
- Now press `ctrl + c` to close TournamentAssistantCore-linux and use your text/code editor of choice to edit the `serverConfig.json` configuration file. (In the screenshots I am using VS Code)
![Screenshot_20210203_105623](https://user-images.githubusercontent.com/44728973/106730110-83b22e80-660e-11eb-97e0-ee0438470075.png)

- In this file, add your server address. It will need to be a domain name, direct IP addresses are not supported. **Don't forget to remove the brackets**.               
![Screenshot_20210203_105340](https://user-images.githubusercontent.com/44728973/106730114-84e35b80-660e-11eb-820a-d04309739443.png)

- You can also add a server name and password.
![Screenshot_20210203_105417](https://user-images.githubusercontent.com/44728973/106730122-86148880-660e-11eb-8b23-d1847085cc0a.png)
![Screenshot_20210203_105453](https://user-images.githubusercontent.com/44728973/106730126-8745b580-660e-11eb-9dd8-8d9d95a5a570.png)

- After you finish configuration, save the file, open terminal and run `./TournamentAssistantCore-linux` again.
![Screenshot_20210203_111845](https://user-images.githubusercontent.com/44728973/106732992-a42fb800-6611-11eb-8479-61404f892eb5.png)

- If the address got verified and port got opened, congratulations, you have just created your own server.
- If the address got verified but port could not be opened, you will need to open the selected port in your router settings manually. 
- If the address failed to verify and port got opened successfully and you made sure that there aren't any spelling mistakes or that the domain is pointed at the correct IP (keep in mind that DNS entries take up to an hour to be created/changed) seek help on discord.