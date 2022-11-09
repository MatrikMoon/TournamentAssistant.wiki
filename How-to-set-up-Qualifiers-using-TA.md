## **Setting up a server and checking its ID**

1. To create a new event, you need to first know which server you are hosting it on. To do this you can either:
    * Use the default server
    * [Or host your own server](https://github.com/MatrikMoon/TournamentAssistant/wiki) 

2. To check the host’s ID, use `/list-hosts`. A message will appear showing you the different servers that are currently being hosted:                     
        ![Setting up Qualifiers for TA](https://user-images.githubusercontent.com/83737634/200908308-4221fb14-29eb-4ae7-b6c3-9c5f2ffab467.jpg)

We are going to need the server’s ID for the next steps!
***


## **Creating your Qualifiers**

1. Use `/create-event` to add your own tournament.                                                           
![Setting up Qualifiers for TA (1)](https://user-images.githubusercontent.com/83737634/200910182-b6c7964f-d395-4c34-b0a8-55216c6963d7.jpg)
    * `name: _insert your tournament’s name_`
    * `host-address: _insert the server’s ID from the previous step_`

2. Use </list-events> to find out your event’s ID.                                                                         
![Setting up Qualifiers for TA (2)](https://user-images.githubusercontent.com/83737634/200917562-99d2f485-d711-44dd-998a-7ee88da11387.jpg)

**You will need your event’s ID for the next steps (under event name)**

3. Now simply add your songs (use `/add-song` | _song-id can be the beatsaver link_), and you are good to go!
4. To remove songs use `/remove-song`.
5. Once your event is over, use `/end-event` + your event ID to terminate the tournament and remove it from TA.                                    
![Setting up Qualifiers for TA (3)](https://user-images.githubusercontent.com/83737634/200919379-de9386ec-5a0b-40b6-b5c1-cbebbfc2caff.jpg)
