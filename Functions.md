# Toggle Radio

This function (fig 1) is used to turn the radio on and off. When the radio is booting it is recommended to disable the power control by using a "NOT Boolean" on the "Get Is Booting"(fig 2) node.

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/deffabfe-e6dc-462c-b046-12d1daf0fd42)
_fig 1_

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/4030351d-13ec-4b1a-9860-ef48b5451e51)
_fig 2_

# Change Channel
_int Channel, Role ERole_ <br>
This function (fig 3) is what is used to change the channel on a selected band. If the player does not have the selected role it will not change channel and wont give notification that channel has failed to change. If the role and channel selected are the same as on another band then it will swap the current data on that band to what is on the current band before setting the current role and channel on the current band.

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/bc591830-2a97-42b6-b324-96c14d435b68)
_fig 3_