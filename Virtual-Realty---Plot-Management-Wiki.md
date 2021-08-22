![VR-PM-Logo](https://cdn.discordapp.com/attachments/829954693128126465/878948023349149696/Virtual_Realty_Spigot_Banner.png)

### For all your Plot Management Needs,
### Choose Virtual Realty!

**Virtual Realty is an easy-to-use server plugin for the single-command creation of plots of land that can be assigned to your players as owners, to build their own dream property, protected from griefers and automatically switchable into creative mode or back to the server game mode when they cross its boundaries!**

**An in-game Admin-level command with configurable pre-set plot sizes for rapid creation of multiple plots in succession, as well as the ability to make wholly customisable bespoke plots of any size, with User-level functions for plot owners to make material changes at will with one command!**

![Plugin features](https://cdn.discordapp.com/attachments/829954693128126465/878217166783123456/plugin_features.png)


    Create Custom Plots of ANY Size For Your Server

    Purchase and Sell Plots On Your Server

    Admin-level in-game function to quickly and easily create defined building plots

    In-built anti-collision to prevent new plot from being created overlapping existing plot

    Rapid and repeatable single command for creation of preset plots (Small, Medium, Large)

    Variable floor material with a border for visual definition of boundary

    Bespoke plot creation of Custom size Assignable to players as owners

    Optional leasing element with 'Owned Until' date of ownership expiry

    Owner granted creative ability when entering plot Plot protected from griefers/attack

    Easy 'List' command to show all plots, their status and location

    Stored plot 'Detail' data shows additional information on who created/assigned a plot

    'Undo' plot and restore area through automatically saved schemas with single command
***

![commands](https://cdn.discordapp.com/attachments/829954693128126465/878924692411543593/Commands.png)

`   /vrplot`
   or
   `/vrplot help`
   #Pulls up Help Menu with List of All Commands

   `/vrplot create`
   #Creates a Plot

   `/vrplot remove`
   #Removes a Plot

   `/vrplot set`
   #Set a Variable for the Plot

   `/vrplot assign`
   #Assigns a Plot to a Player

   `/vrplot unassign`
   #Set "Assigned to" & "Assigned by" to "NULL"

   `/vrplot info`
   #PrInts info About Plot

   `/vrplot list`
   #Prints all Plots

![commands list](https://cdn.discordapp.com/attachments/829954693128126465/878900056676241408/commands.png)

## VVVVV Click Below For a Video Tutorial VVVVV

<p><a href="https://vimeo.com/589779842">Virtual Realty - Plot Management - Create/assign/undoCommands Tutorial</a></p>

***

![How to create a plot](https://cdn.discordapp.com/attachments/829954693128126465/878218479042445312/How_To_Create_a_Plot.png)

    Find a Location for the Plot
    Plot creation clears land for you, and creates a defined plot 10 blocks deep to allow for underground construction
    Look down at your feet and type the command
![create](https://cdn.discordapp.com/attachments/829954693128126465/878902839466930187/create.png)
  ###   For Preset Plots use:
`/vrplot create <small/medium/large> <FloorMaterial>` (FloorMaterial is optional-Default is GRASS_BLOCK)
  ###  For Custom Plot Sizes use:
`/vrplot create <length> <width> <height> <FloorMaterial>` (FloorMaterial is optional-Default is GRASS_BLOCK)

<p><a href="https://minecraft.fandom.com/wiki/Materials">Click Here For List of Block Materials</a></p>

    The Plot Will Generate At the Front Left Side.
    Meaning it stretches forward and to the Right when in Generates.

***

![remove undo plot](https://cdn.discordapp.com/attachments/829954693128126465/878219302388506694/How_to_remove_plot.png)


### **PLOT REMOVAL IS PERMANANT**

Have the PlotID (example <123642>) (you can find the PlotID when you stand in a plot and type the following: 

`/vrplot info`

Type the Following to Undo/Remove a Plot:

`/vrplot remove <PlotID>`

***

![assign/unassign](https://cdn.discordapp.com/attachments/829954693128126465/878924586413068338/assign_a_plot.png)
    Make sure you have the <PlotID> and the PlayersID (Username)

To Assign A Plot to a Player Use the Command:

`/vrplot assign <PlotID> <PlayerID>`

To Unassign a Plot to a Player:

`/vrplot unassign <PlotID>` 

The Command `/vrplot remove <PlotID>` will Also Remove Assigned Plots
***

![Set Variables](https://cdn.discordapp.com/attachments/829954693128126465/878587014067388456/How_To_Set_Variables.png)

### Variables consist of:

    Who the Plot is Owned By
    The Floor Material
    Expiration of Ownership
![set](https://cdn.discordapp.com/attachments/829954693128126465/878902852716757022/set.png)
### Commands:
`/vrplot set <PlotID> ownedBy <username>`
#Username Defines Who Own The Plot (PlotID)

`/vrplot set <PlotID> floorMaterial <Material> <initialize (optional)>`
#Set <PlotID> Floor Material to <Material>

`/vrplot set <PlotID> ownerExpires <dd/mm/YYY> <HH:mm (optional)>`
#Set Expiration of Ownership on <PlotID>

<p><a href="https://minecraft.fandom.com/wiki/Materials">Click Here For List of Block Materials</a></p>


***

![config](https://cdn.discordapp.com/attachments/829954693128126465/878924688632455208/config_yml_banner.png)

    #Test config    
    
    data-storage: MYSQL
      mysql-settings:
      host: database
      port: 3306
      database-name: 's3_pinecraft'
      database-username: 'u3_ydYfA613bI'
      database-password: 'mVnqcSP5LHzHDQqo0.3L.wEo'
      useSSL: false
      autoReconnect: true
    h2-settings:
      web-server:
       enable: false
       allow-others: false
      tcp-server:
       enable: true
       allow-others: false
      database-name: vrdata
      database-username: virtualrealty
      database-password: pass123


***

![sizes](https://cdn.discordapp.com/attachments/829954693128126465/878925596044980224/Sizes_yml_banner2.png)

    plots-sizes:
    SMALL:
     floorMaterial: GRASS_BLOCK
      size:
       length: 65
       width: 65
       height: 20
    MEDIUM:
     floorMaterial: GRASS_BLOCK
      size:
       length: 100
       width: 100
       height: 30
    LARGE:
     floorMaterial: GRASS_BLOCK
      size:
       length: 150
       width: 150
       height: 50'

***

![links](https://cdn.discordapp.com/attachments/829954693128126465/878587047789625364/Links.png)

* <p><a href="https://github.com/MODNMETL/VirtualRealty">GitHub</a></p>
* <p><a href="https://discord.gg/H9Jgn6zN4n">Discord</a></p>
* <p><a href="">Spigot</a></p>

***


Wiki Written By <p><a href="https://github.com/cytental">Cytental</a></p>

