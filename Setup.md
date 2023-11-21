# Initial Setup

For initial setup of the project you will need a 3rd party plugin EIK (EOS Integration Kit) https://eik.betide.studio/ and then follow their installation and configuration guide.

# Setup Policy To Allow Voice Chat

To setup the policy go to https://dev.epicgames.com/portal/en-US/%Org-Name%/products/%Product-Name%/settings/clients and add a new policy. For the project I setup I just enabled everything within "Matchmaking" and "Voice" (See pictures below)

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/3b1eb2ac-cfb1-47cd-96a1-67e35437d7d3)

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/98fabd47-60e7-4267-9f46-8aec69c06007)

# Session Type

When creating a multiplayer session make sure to use the EIK "Create EIK Session" rather than the EIK lobby. example node below

![image](https://github.com/398Studios/UEFXRadio/assets/51074700/b79df9af-528b-4934-8c84-ead3936cc0ba)

# Config

Before you start using the plugin there is one file to edit within the "Plugin/Config" folder and that is the "ERoles" which sets the different roles that players can have.