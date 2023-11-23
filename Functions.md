# Toggle Radio

This function is used to turn the radio on and off. When the radio is booting it is recommended to disable the power control by using a "NOT Boolean" on the "Get Is Booting" node.

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/deffabfe-e6dc-462c-b046-12d1daf0fd42)
_fig 1_

# Change Channel
_int Channel, Role ERole_ <br>
This function is what is used to change the channel on a selected band. If the player does not have the selected role it will not change channel and wont give notification that channel has failed to change. If the role and channel selected are the same as on another band then it will swap the current data on that band to what is on the current band before setting the current role and channel on the current band.

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/bc591830-2a97-42b6-b324-96c14d435b68)

# Change Band
_int Band_ <br>
This function takes the int of what band you want to swap too and will change the user to use that band.

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/86267fda-8e22-4e71-b9a0-4f88172729ab)

# Monitor Band
This function does a simple switch on whatever the status of the monitor bool is on the current band. It is recommended to have setup with a button that uses the "IsMonitored" from the "GetChannelFromBand" function.

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/4b281f0f-5737-4cd2-91cc-0f19754a9717)

## Get Channel From Band
_int Band_ <br>
This function will give you the channel data for a band you provide. It returns a "Channel Interface" struct which can be split to see the full channel data.

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/95baa4ff-c21d-483f-9772-bf7e188747cb)
![image](https://github.com/398Studios/UEFXRadio/assets/51074700/979a025c-8611-41fb-8c5d-1f2ef3f32252)

## Get Band
This is a simple function to get the current band that the user is on.

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/2ac07518-d5f0-4b8f-952a-30ead547f1b8)

## Get Radio Controls Disabled
This function will tell you if the radio controls are currently disabled.

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/83d19056-6b00-4770-ae6c-8d6534b251ce)

## Get Is On
This function will tell you if the radio is currently on

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/8895e4eb-99fe-494d-990b-27a91d7fa475)

## Add Role
_ERole Role_ <br>
This function is used to add a role to a users list of roles and will also return a array of the users roles.

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/10bbf92c-2f20-49d4-9073-e25612d97c15)

## Remove Role
_ERole Role_ <br>
This does the same as the "Add Role" Function but in reverse

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/9eb2c8f3-491b-4cf2-80de-3b59d1c7fc6c)

## Get Roles
A simple function to get the users roles

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/c158c4dd-dc08-4e4d-8df4-28f69bf1bad3)

## Get Is Booting
This function returns a simple bool which tells you if the radio is booting or not.

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/4030351d-13ec-4b1a-9860-ef48b5451e51)