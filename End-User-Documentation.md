# Chapter 1. The Printer
## About the Printer
One thing you'll notice about the printer is that it is absolutely humongous, and it is intentional. There are two primary philosophies that go into the style of MOAR:
1. Simple for the user, effective in design.
2. Cover every case, but don't assume the worst.

We know it better than anyone: building is an art. We see the thousands of posts and videos, take note of the effort put into "a Litematica printer", but we don't actually ask: what exactly should a printer look like? That, is what MOAR hopes to answer.

### How to Get Started
MOAR isn't designed to accept raw NBT data, and with good reason. You have to make a litematic, especially now that Litematica is a readily available resource for every version. So, how does one print with MOAR.

### 1.  Make sure your litematic is actually in your instance.
To do this, take your generated litematic and place it into `/.minecraft/schematics`. That's it. The printer works completely separate beyond this.

### 2. Use `/printer load [Litematica Name]` to load the design into the printer
Again, the printer works separately from Litematica, the printer reads the raw schematic data and determines the block holograms and their data using that raw information. 9 times out of 10, this will work properly. If not, feel free to create an issue and prove us wrong.


You now have two options presented before you: automatic printing or manual printing. Most people like the manual printer because they like having control over what is built, and that's completely fair. 

### 3. To manually print, turn the automatic builder off through `/printer autobuild off`.

If you'd like to keep automatic printing on, that's fine too, skip that step and move into Step 4:

### 4. Add supply chests

This is what usually confuses people. A supply chest in the context of MOAR is a chest that you personally designate as the chest(s) that resources are to be pulled from, in order to create your build. Here's how you do that:

**How to add a supply chest**

The easiest way to do this is by walking up to the chest you'd like to add as a supply chest, facing it directly, and using the argument:

`/printer supply add`


You can also remove supply chests by using the removal command:

`/printer supply remove`


These are not added automatically, you have to specify these commands and assign them yourself.


# Chapter 2. The Stash Manager
* Placeholder

# Chapter 3. The Traveler
* Placeholder