# The-Villager-inator-python-
#Its a coad that truly is beautiful and has one or two uses or if you wnata cool 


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
         pygame.mixer.Sound("/home/dommmy/Downloads/hit1.mp3").play()
      if h == 2:
         pygame.mixer.Sound("/home/dommmy/Downloads/hit2.mp3").play()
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
            pygame.mixer.Sound("/home/dommmy/Downloads/hmm-minecraft-villager-sound-effect-made-with-Voicemod.mp3").play()
      sleep (.25)
