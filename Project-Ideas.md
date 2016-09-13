**Embedded Vision**

1. (this may be better suited for mechatronic students) Trash collection drones

    Trash along highways, biking/hiking are environmental hazards. In some cases, trash are at locations not very accessible to cleaning workers. Developing a drone-based solution to collect trash involves: vision algorithms (to recognize waste/trash), mechanism system (for collection and flying), and possibly autonomous drive software/algorithm for navigtion. 

    *Difficulty*: medium (challenges in the mechanical part)

2. Smart visual tag for localizing drones in GPS denied environment

    Traditionally, localizing drones in indoor environments relies on motion capture systems that are expense and inflexible for deployment. We are interested in developing cheap tags that combine QR codes and specially crafted images to enable camera-equipping drones to localize themselves. The basic idea is based on visual-inertial-odometry. Note that the same idea applies to smart glasses but the inertial measurements tend to be highly inaccurate. 

    *Difficulty*: high (challenges in the algorithm)

3. Smart shopping cart using Google Tango

    Google Tango is a tablet that features RGBD sensing that can be used to map indoor environments. This project is to develop a smart shopping  cart that leverages Google Tango to provide help to customers in big box stores to find directions to interested mechanize. It can also push relevant promotional information to the consumer. 

    *Difficulty*: medium (challenges in Google Tango not open source but APIs are available) 

    We have smart glasses (reconjet) and Google Tango in the lab.

4. Negotiating obstacles for the visually impaired project.

    Loose requirements, based on description, are to,
   * The primary objective in this project is to design and build a prototype system that the visually impaired could “wear”, that will warn users about various kinds of obstacles that could harm them.
   * These obstacles could be stationary or moving, and need not be touching the floor. Obstacles may also include holes, steps, uneven terrain, etc.
   *  The device could include a mapping capability that can be used to help guide the user to a predetermined location.
   *  The device could help the user perform tasks in which somewhat precise placement is important. For example, help the user pour a liquid into a container.
   * The device could help users locate specific objects.

5. I was looking into video processing and big data for things like determining where customers go within stores the most and that seems interesting to create a heat map of foot traffic or something along those lines.

6. I don't know if you guys have heard of Demis Hassabis but he's the guy who formed deepMind and got bought out for a couple hundred million dollars.  He used re-inforcement learning to write a single machine learning algorithm that could play 34 different video games and about half of them at the expert level.  His papers don't look that difficult to understand.  

    So our goal I think would be cool to use machine vision to guide a drone in making certain decisions using the algorithms from DeepMind.  Something as simple as a drone that flies around after you've left the house and makes sure none of the lights or the oven has been left on in the house.  It could see you leave the house and once it sees this it gets flies in the air and performs its task.

**Sub-problems**

1. I read somewhere in 4 lines of code (matlab code) someone was able to take a audio file of 3 people speaking simultaneously and split it into  an audio file for each speaker.  There are probably some interesting apps we could make with this but I'm not sure if the number of speakers has to be 3 or known ahead of time.

2. Ultimately if we use computer vision I think one interesting problem would be if two pictures are taken of the same say room and you don't think anything has happened in the room can the computer detect if there was a change to the room.  For instance if it's a library and now one book is missing can you detect this.  I think something like this can be done and there should be a lot of potential applications for it.  But I'd probably ask a researcher if he thinks it's feasible before going further.