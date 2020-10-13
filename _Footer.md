ég gerði þetta allt i 1 eða 2 tima og það var ekki buið að seigja okkur að taka þetta up! svo það vantar videoin

1.
koðin:
`import RPi.GPIO as GPIO # Import Raspberry Pi GPIO library`
`from time import sleep # Import the sleep function from the time module`
`GPIO.setwarnings(False) # Ignore warning for now`
`GPIO.setmode(GPIO.BOARD) # Use physical pin numbering`
GPIO.setup(8, GPIO.OUT, initial=GPIO.LOW) # Set pin 8 to be an output pin and set initial value to low (off)
while True: # Run forever
 GPIO.output(8, GPIO.HIGH) # Turn on
 sleep(1) # Sleep for 1 second
 GPIO.output(8, GPIO.LOW) # Turn off
 sleep(1) # Sleep for 1 second
ljosið:
ég lofa að ég gerði þetta í stofuni í fyrsta tima en það var ekki buið að seigja okur að taka það upp!
svo herna fyrir neðan er eh vidio af blikandi LED: [blikandi led](https://raspberrypihq.com/wp-content/uploads/2018/01/led-blink.gif)

2.
koði:
`python -c “import picamera”`
`python3 -c “import picamera”`

from time import sleep
from picamera import PiCamera
camera = PiCamera()
camera.resolution = (1024, 768)
camera.start_preview()

#camera warm-up time
sleep(2)
camera.capture( ‘image.jpg’ )

nokkrar myndir:
[teingja camera](https://maker.pro/storage/QhzKzlR/QhzKzlRqaYmo7rKdyYdXGT6MhAoyt7FNhIHeathk.png)

3 - 4 það átti ekki að gera þetta utaf covid-19





