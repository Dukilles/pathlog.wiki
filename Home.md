
# Pathlog Wiki
***
Here I am just going to detail the specific project I was working on when I decided to make Pathlog, and how I ended up applying it to the project. I have been working on Assaults, and have previously meticulously created pathing nodes one by one using a GM command. This addon will allow developers to easily record path points and patrols with a few simple commands.
***

## Collecting the data
Using either the `target` or `list` mode, I went in to retail and obtained the logs for each Giant Orobon's patrols:
#### [Raw Pathlog Data Output of Giant Orobon Patrols](https://www.dropbox.com/home/Searat_Salvation%5BW%5D%20-%204%20Divers%20Rescued/pathlogs/Grievor/Ilrusi%20Atoll/Giant%20Orobon)
Using the `/pl point` command, I ran around the map on my local server standing in the Qiqirn Diver hiding spots and giving a brief description:
#### [Raw Pathlog Data Output of Qiqirn Hiding Spots](https://www.dropbox.com/home/Searat_Salvation%5BW%5D%20-%204%20Divers%20Rescued/pathlogs?preview=Dukilles.log) 

## Structuring the Data
### Giant Orobon Patrols
First by npcID - offset (effectively ordering the Giant Orobons 1 through 7).
Then, by each "leg" of the patrol. Using the timestamps, I was able to see when the Giant Orobons would pause for approximately 5 seconds and split into a leg here. I went in to retail and compared timestamps to estimate which leg the Giant Orobons would spawn at:
#### [Structured Giant Orobon Patrol Data](https://www.dropbox.com/home/Searat_Salvation%5BW%5D%20-%204%20Divers%20Rescued/pathlogs?preview=Dukilles.log)

### Qiqirn Hiding Spots

