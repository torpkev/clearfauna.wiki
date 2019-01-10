ClearFauna

Description:
Clear Fauna is used to easily remove unwanted grass, leaves, flowers and other vegetation, including water fauna such as lily pads, kelp and seagrass.

When the command is run, any vegetation in a set radius and height from the player will be cleared. What type of vegetation is cleared is set in the configuration file.

Usage:
/clearfauna <optional radius> <optional height>

If no radius or height is supplied, it will use the value from the configuration file. Radius has a maximum value of 50 and Height has a maximum value of 20.

Example:
/clearfauna - this will clear the fauna based on the values in the configuration file
/clearfauna 30 - This will clear the fauna with a radius of 30 and the height from the configuration file
/clearfauna 30 10 - This will clear the fauna with a radius of 30 and a height of 10
/clearfauna 60 - This will clear the fauna with a radius of 50 as that is the maximum value
/clearfauna 20 30 - This will clear the fauna with a radius of 20 and a height of 20 as 20 is the maximum height allowed

Permissions:
- fauna.clear

Configuration:

radius: 5 - radius is the default radius value
height: 3 - height is the default height value
grass_to_dirt: true - If true, turns grass blocks into plain dirt
remove_grass: true - If true, removes grass
remove_tall_grass: true - If true, removes tall grass
remove_flowers: true - If true, removes flowers
remove_leaves: true - If true, removes leaves (does not remove the tree logs)
remove_water_fauna: true - If true, removes water fauna such as seagrass