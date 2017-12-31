# Inspirations

A brief overview of things I've used that stand out when I think of timers and alarms.

There will be expanded analyses of these soon™.

## Acctim alarm clock

I've had the same alarm clock for over 15 years. Admittedly, I haven't really used it much since I got a smartphone and it just languishes on my shelf. But still, it served me well for a long time, all throughout high school. Unfortunately I have no idea what model it is.

Here it is:

<img src="https://github.com/thistleBgood/interval-timer/blob/master/documentation/background/images/acctim.jpg" width="300px" title="This is genuinely my alarm clock."/>

There's not much to it. It has a single alarm that sounds at the time you set. If snooze is active, it sounds again 8 minutes after you last pressed the big "Alarm stop" button.

## Android alarm clock

I never really gave alarms much thought until late 2013 I got my first Android smart phone, a Sony Xperia M. Not a powerful phone, but a huge step up from the Nokia 3310 I'd been using for about a year. The features that stood out the most for me were:

* I didn't have to keep deleting text messages to free up space for new ones
* With the built in alarm clock app I could:
    * set as many alarms as I liked
    * give them different sounds
    * make them repeat
    * and **I could turn them on or off for different days**.

As ~~a lazy sod~~ someone who enjoys lie-ins in the mornings, the last point was the most pertinent. As a seeker of maximum doze time at the weekends, I usually had no need for alarms. The solution to this was to simply turn the alarm clock off completely at weekends.

I was in living away from home in my second year of university at that point, so naturally I had lectures throughout the week. The danger of turning the alarm clock off was in case I forgot to turn it back on again on the Sunday night: my parents weren't around to ensure I was up/out the door. Also, unlike high school, lectures started at different times on different days. So this one built in app made my life so much easier to the point where I can no longer imagine going without that functionality.

## Wristwatches

I seem to alternate between wearing watches regularly for a while, then not at all for ages. There are two digital watches that stand out in my mind:

### 1. Casio running watch

A very useful, if clunky to use, device which has a stopwatch, a timer, and an alarm and a lot of buttons. Unfortunately, it's much less useful these days since the sound stopped working, and the button that lets you set the clock and timer is incredibly temperamental (i.e. barely ever works).

Still, it was very useful for the two times I worked through **[Couch to 5K](https://en.wikipedia.org/wiki/C25K)**. This is a fitness program that aims to get you from sitting on a couch to running 5K non stop. It's structured so that you steadily increase the length of time you spend running each session over a period of 9 weeks. This consists of intervals of running then walking, sometimes repeating.

### 2. Fitbit Charge HR

I love the simplicity of the UI for this device. Seriously, either press the only button or tap on the face to cycle through screens; long press the button to start and stop a stopwatch. I also love the silent alarms, which work just like the android alarms described above.

(However, I don't love the proprietary cables, nor do I love how they killed off Pebble.)

## Clock for Google Chrome browser extension

Most of the laptops/monitors I've had have had a screen resolution of 1366x768 or less. Getting every inch of real estate has been of paramount importance, so I tend to set the taskbar to autohide. Unfortunately this means that on Windows and ChromeOS the clock is hidden (not Ubuntu though, as it's on a different panel). It's not a huge problem, but when you get engrossed in something, especially online (like [TV Tropes](http://tvtropes.org/) - don't click unless you have hours to kill), you can forget to check the time and spend waaaay longer procrastinating than you intended.

I found a neat extension for Chrome called (very descriptively) [Clock for Google Chrome](https://chrome.google.com/webstore/detail/clock-for-google-chrome/emakkfldeggiinnfcdjkakdfcppbfhdg) that puts a clock in your extensions bar. It's very simple, and it is incredibly customisable. The best example is the start day of the week: Fitbit only allows you to choose Monday or Sunday, whereas this extension allows you to choose any day. I only realised as I was writing this that I had mine set to Friday for whatever reason, I think it was to do with counting down the days until my last exam.

I don't actively use most of the features. I rarely glance at that clock nowadays because I'm mostly on Ubuntu. My favourite feature that I do actively (if passively) use is the Hour Chime. Every hour on the hour, my computer chimes once. 
* I could set it to half-hourly or every fifteen minutes if I desired, but hourly is sufficient for my purposes. 
* It's very unobtrusive, and it's a very calm sound. It's just enough to make you notice and no more.
* This is so influential to this project that the earliest notes for the programmable interval timer were marked as "Interval timer/chimer".

## Pomodoro technique

Like Couch to 5K the [Pomodoro technique](https://en.wikipedia.org/wiki/Pomodoro_Technique) has intervals of activity and inactivity, though for productivity instead of running. I like to think of it as an algorithm consisting of a few while loops.

```python
while workToDo():
    check_marks = 0
    while check_marks < 4:
        decideWork()
        setTimer()
        while timerHasTimeLeft():
            work()
        checks += 1
        shortBreak()
    longBreak()
```
This isn't perfect a perfect representation: when `check_marks` is 4 then you have a short break followed immediately by a long break. I'm only bringing this to your attention because the inelegance of the solution/the imbalance of how the technique is described bothered me and derailed my focus for an evening or two.

## Sketch programming language

In Third year of university my team and I were assigned a project to design and implement a programming language. We came up with [Sketch](https://github.com/FelixMcFelix/sketch-lang-js). Since then I've been interested in the expressiveness of programming languages, how naturally they fit different applications.

When I started to properly look into what I want out of this programmable interval timer, one of my first thoughts was that it would be really cool to have a domain specific language (DSL) to describe the timer configurations, setting up loops and counters and...

Whoah nelly, let's not get ahead of ourselves shall we? How about I get something working before trying to introduce the huge amount of complex overhead that a compiler would involve. K.I.S.S.

Of course, I may very well do this at some point, just for funsies.