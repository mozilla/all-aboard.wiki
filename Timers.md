Below is a list of the timers and logic around them.

after first run is complete, start 2 hour notification timer

* when sidebar opens
    * auto close timer
    * start idle destroy timer (3 weeks)
    * 24 hour timer for next notification

* on browser restart
    * if user has not seen first sidebar, but completed /firstrun
        * it has been less than two hours
            * start new two hour notification timer
        * it has been more than 2 hours
            * start 60 second notification timer

    * if user has started on boarding but not reached the reward
        * if the user has completed the CTA of the last sidebar before closing the browser
            * it has been less that 24 hours
                * calculate the remaining time and set a new notification timer for the difference
            * it has been more than or equal to 24 hours
                * start 60 second notification timer
        * the user did not complete the CTA of the last sidebar seen before closing the browser
            * start 60 second notification timer
	* the user has completed step 5 but, not claimed their reward
            * start 60 second notification timer
	* the user as at the reward step already
            * no further notifications
            * start the idle destroy timer for the difference since it was last started and now