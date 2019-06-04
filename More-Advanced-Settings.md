# It's all in the config file

Blynk operates on virtual pins, these mappings are in the `config.json` file.

The physical pin mappings are also in the config so if you want to make your own carrier board or just hook a Raspberry Pi up with a breadboard, refer to these or change them appropriately.

It uses two PID profiles to ensure it gets up to temperature quick but makes small adjustments as it gets close (within 10 degrees Celcius) to the target temperature. These variables are also in the config file. Additionally for trial and error purposes you can manually set a PID profile in the app itself on the Settings tab.

# Create extra Blynk users

From the open source Blynk server, the add user functionality has been removed. A work around is possible as the user profiles are stored in json format in the data folder. You can use the following steps to create additional users (this does delete all your current apps from the server):
- Stop the server
- Go to the data folder (/opt/blynkserver/data)
- Delete your current profile (this is to ensure the new profile is clean)
- Start the server to create a new clean profile
- Stop the server
- Copy the newly created profile and set a new email in the file name
- Edit the new profile, update the email everywhere in the file and optionally set isSuperAdmin to False
- Start the server
- Login with your original user account into the admin panel
- You'll see the new user, you only need to change the password through the UI because the password hash is salted with the username and because the username has changed the hash doesn't match
- Restart the server to be sure
- And that's it