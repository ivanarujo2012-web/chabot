import pyttsx3 # python.exe -m pip install --upgrade pip

engine = pyttsx3.init()

engine.say("boa noite")

engine.runAndWait()

engine.stop()
