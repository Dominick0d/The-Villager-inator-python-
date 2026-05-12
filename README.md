# The-Villager-inator-python-
Its a code that truly is beautiful and has one or two uses or if you wnata cool villager sound but you will need a few things



This is a HC-SR04 ultrasonic sensor
<img width="595" height="419" alt="HRMMMMSENS-removebg-preview" src="https://github.com/user-attachments/assets/b875b11f-fc2a-40fa-b5d6-ea61011748a9" />

Now for the hard part this is you have to wire the HC-SR04 ultrasonic sensor.. but i found a website that helps with the process (if your using a breadbord)
So heres a photo to reference and the website if you need it 

<img width="979" height="763" alt="Distance-Sensor-Fritz" src="https://github.com/user-attachments/assets/08cb7d84-1fc3-43ab-91fd-8bdd9910ec65" />

https://pimylifeup.com/raspberry-pi-distance-sensor/
(and if it helps Its suposed to use the 5v and there's a 1kΩ resistor and 2kΩ resistor)

any who. now the led part it mainly just a test to see if your coad is running properly
The first thing you need are TWO(2) 5mm LED's and they look like this 
<img width="300" height="248" alt="Ledpic" src="https://github.com/user-attachments/assets/9d0183a2-b90a-4c8c-85fb-dfaad84a8602" />

And the wiring is relatively easy
<img width="600" height="347" alt="lightLED_ledResistorAndWire1" src="https://github.com/user-attachments/assets/31b0e03f-4d7c-4b5f-9cb6-5c0f79db722e" />

^130Ω resistor is needed

Now that the things are all wired all you need to do is now coppy this code

well actualy past me, you might have to intall some things first 
first `pip install pygame`
then dowload three adio files 
[hmm.mp3](https://github.com/user-attachments/files/27647012/hmm.mp3)
[hit2.mp3](https://github.com/user-attachments/files/27647030/hit2.mp3)
[hit1.mp3](https://github.com/user-attachments/files/27647027/hit1.mp3)

and now you should be able to use this code

```python
minecraft villager sound 
from gpiozero import DistanceSensor
import random
from time import sleep
from gpiozero import LED
import pygame

green = LED (6)
red = LED (4)
sensor = DistanceSensor(echo=12,trigger=23)
pygame.mixer.init()

while True:
   print('Distance: ', sensor.distance * 100)
   sleep(0.25)
   if sensor.distance * 100 <= 20:
      h = random.randint(1, 2)
      if h == 1:
         pygame.mixer.Sound("/home/Downloads/hit1.mp3").play()
      if h == 2:
         pygame.mixer.Sound("/home/Downloads/hit2.mp3").play()
      green.off()
      red.on()
      sleep(.25)
   else:
      print("no player")
      red.off()
      green.on()
      if sensor.distance * 100 >= 20:
         r = random.randint(1, 100)
         if r <= 10:
            pygame.mixer.Sound("/home/hmm.mp3").play()
      sleep (.25)

``` 
