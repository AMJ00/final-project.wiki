11.26.18

The diagram below gives an overview of the proposed structure of the bird marionette, as well as the attachment points to control it:

![overview 1](https://github.com/AMJ00/final-project/blob/master/IMG_7006.jpg)

Here is a view of the support structure that will hold the motors as well as supporting the marionette:

![overview 2](https://github.com/AMJ00/final-project/blob/master/IMG_7009.jpg)

I thought I would use a mic stand to support the entire thing:

![mic stand](https://github.com/AMJ00/final-project/blob/master/IMG_7003.jpg)

And I thought the hinge controlling the boom arm on the mic stand could be used to add movement to the bird, allowing its body to pivot forward and down as its head moved toward the ground:

![motor 1](https://github.com/AMJ00/final-project/blob/master/IMG_7004.jpg)

![motor 2](https://github.com/AMJ00/final-project/blob/master/IMG_7005.jpg)

12.4.18

When we workshopped our concepts in class before Thanksgiving, I got the impression that my original idea to have the bird respond when someone approached it was kinda played-out and boring.  Apparently this is a common response now in Halloween decorations.  I didn't make this connection in spite of Halloween just having passed, but, I didn't want my bird to be boring!  So I spent the week working on a new idea for user response.

The diagram below shows a series of proximity sensors positioned to cover a ~3ft diameter space in front of the bird puppet.  The idea was that the user could throw a plastic fish into a plastic pool in front of the bird, and the readings of the proximity sensors, mapped out more or less along X and Y coordinates, could be used to determine the approximate location of the fish.  The motors could then drive the bird's head toward that area of the floor.  The user interaction would then be more of a game that the user could play with the bird, making the bird's responses more varied, and better attuned to specific action on the part of the user.

![pond](https://github.com/AMJ00/final-project/blob/master/IMG_7001.jpg)

Theoretically i thought this should work, but Andy raised concerns that it would be too difficult to accomplish in practice.  In particular he was concerned that the proximity sensors weren't precise enough to provide the kinds of measurements I'd need to map out the space in the fake pond.  We agreed that a compromise between my original idea and the second idea would be better to pursue within the limited time frame of the semester. 

Because materials have to be ordered online and my time frame was limited, I had already purchased multiple proximity sensors.  I thought I could still use them to direct the "attention" of the bird towards human action, by arranging them in an arc, and using each sensor to cue a specific position for a servo motor that controlled the bird's head:

![](https://github.com/AMJ00/final-project/blob/master/IMG_7112.jpg)

![](https://github.com/AMJ00/final-project/blob/master/IMG_7114.jpg)

12.11.18 

Andy had also recommended I buy a motor shield to operate the servos.  Unfortunately when I did a search on the Adafruit site for "servo motor shield", I was directed to a shield that was only capable of controlling two motors.  Apparently Adafruit sells multiple models of shields, one of which works with far more servo motors, but I didn't realize this, nor was it clear from the product description.  So I bought the wrong one, and then had to redesign the project to work with only two of the many servos I had also already purchased.  Below are sketches of the designs I came up with to run the mechanics of the bird with just two motors: 

![](https://github.com/AMJ00/final-project/blob/master/IMG_7108.jpg)

Top view of gear that winds fishing line to extend and retract:

![](https://github.com/AMJ00/final-project/blob/master/IMG_7109.jpg)

In spite of these setbacks, the mechanical dimension of the bird worked well.  I was able to get the wings to flap and the head to move back and forth, and I thought the marionette structure worked well to make the motion puppetlike rather than robotic.

[Here is a version of the code](https://github.com/AMJ00/final-project/blob/master/anhinga_12.12.18_notinteractive.ino) that makes the bird move, but doesn't include interactivity.

The thing that I really got stuck on were the proximity sensors.  I just couldn't get consistent readings out of them.  I couldn't even discern a pattern for their wrongness.  At one point I was getting readings within the expected range that seemed to respond to proximity, bu they only worked some of the time.  A discussion forum suggested I might need to try an independent power source, so I bought some separate batter packs, and wired them to the sensors.  The packs held 4 AA batteries, for a total of 4.8V.  This is about the same amount of power they should have been getting from the Arduino, and within the recommended range, but when I examined their readings on the serial monitor they showed high spikes in current, followed by a slow decline, and then repeated that cycle until I got nervous I might be damaging them, and unplugged them from the power source.

Andy thought I might need to incorporate a "smoothing" code to take the average of a series of readings instead of just one reading.  This would help to smooth out random fluctuations in voltage.  [Here is a version of the code](https://github.com/AMJ00/final-project/blob/master/anhinga_12.18.18.ino) that represents my attempt to incorporate this.  It isn't complete, and I wasn't able to get it to work before our class the following week.  Basically it just got too complicated.  I've never tried to do this before, so when I incorporate a function I don't really understand, it takes me days to troubleshoot problems with syntax.