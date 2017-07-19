Odin is in an exploratory mode at the moment.   When it does something of value, does it seamlessly and feels beautiful I will make a cut.  General direction is ...

# Dev Plan

# Feature DONE

* Click track - one midi note at beginning of each bar
* Simple Beats - 4/4 time 16 intervals per bar
* Overlay beats - multiple layers of beats
* Android app - share code base - start with click track support.

# Feature Push

* Create ear training mode - Odin plays a few notes, keyboard player needs to repeat to get reward.
* [odin #5](https://github.com/ianhomer/odin/issues/5) - Rendering music sequence using VexFlow - http://www.vexflow.com/
* Report midi in messages and display in web console
* Externalise configuration - e.g. write beats in a text file readable by the Android app and the server.
* Change BPM on the fly
* Velocity control - map curve onto bar for given beat
* Report BPM from midi in
* Adjust cadence BPM based on BPM in
* Arp based on configured key and chord progression.
* Support majors, minors, 6ths, sus2, sus4
* Trigger cadences based on midi notes - e.g. start drum beats if "a, b, c" pressed together ; if "a, b, d" pressed in sequence
* Report instrument knob positions - e.g. configuration for a given instrument on lead 4
* Configure instrument knobs - e.g. spin up a full instrument on lead 4
* When percussion track being managed in console use general MIDI percussion names instead of numeric notes https://en.wikipedia.org/wiki/General_MIDI#Percussion

# Technical Tasks

* Test custom sound bank and sound quality via Raspberry pi
* Connect to multiple MIDI devices, e.g. samples from local custom sound bank and external synth.
* Get code metrics / code quality tools in place.
* On Android report midi in to remote document - something on google drive ? ... need to be able to analyse logs, perhaps there's a good standard way of dumping logs quickly to read on computer.
* Trigger something (simple) off midi in
* Instrument module - to support custom control of instruments, e.g. lead 4
* Output visual of sequencer via web interface

# Build Requirements

* Provide JavaScript test coverage - mocha chai JSDOM
* Enable Karma / Sonar analysis 
* JavaScript code format in IDEA - reformat code should sort code out
* Auto add copyright header at top of *.js files

# Goals

Start playing on keyboard, backing track - i.e. midi outs - spins up without touching phone / computer.  Do not expect an android app with lots of knobs, it'll be pretty much a black box pointed at some externalised configuration.   I have enough physical knobs on my gear, so I do not what to be touching my phone during a performance.
