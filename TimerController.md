# Overview

The TimerController class is a static class used to coordinate and control Timer IEnumerables, which are individual countdowns used for timing and related functions. The entire script is designed to be easily dropped into any project, and has been published in [its own repo](https://github.com/mineus64/Unity-Timers) for use elsewhere.

# Variables

## List<IEnumerator> timers

This is a List of all currently active timers, used so that timers can be stopped as necessary. This can be accessed through TimerController.current.timers[<timer ID>], though ideally it shouldn't be.

# Methods

## int Create(float time, Action returnAction = null)

This method creates a new timer with the specified time, in seconds. You can optionally pass in a method or action to be invoked when the timer is complete. This method returns an integer representing the ID of the specified timer, which can be used to manipulate the timing later.

## void Remove(int ID)

This method stops and removes an existing timer, effectively cancelling it.

# IEnumerators

## IEnumerator Timer(float time, Action callbackAction = null)

This is the main timer. It invokes a WaitForSeconds for the specified time (in seconds) and then invokes the callbackAction if one is specified. Additional functionality is possible.