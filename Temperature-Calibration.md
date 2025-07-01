From Phil Bresnehan, September 2019

There is an additional function that the user will never perform but a qualified calibration technician will. This step requires the technician to put the fin into calibration mode and then calibrate the Smartfin's temperature to a known, better than 0.05 temperature reference. The aforementioned time constant is defined as the amount of time that the fin takes to reach more than 63% of a step change from one temperature to another (where 63% comes from 1 – 1/e). Temperature calibration is currently performed by placing a batch (> 12) fins in a cooler whose temperature is moderated by a waterbath connected to a heat exchanger. The cooler's temperature is varied from 5 – 25 C in three hour, 5 C increments and the Smartfin in calibration mode records temperature for five minutes at the start of every hour. The cooler also contains a reference thermometer (a Sea-Bird CTD; SBE37 model) whose temperature is accurately known. By applying a linear (slope and intercept) correction to each Smartfin using the known temperature when the bath’s temperature is stable, we are able to achieve temperature accuracy of better than 0.05 C.

each step is 3 hours, not 3 hours total! That's why we have a 3 vs. 4 vs. 5 hour discrepancy. Note in the figure below I have datetime shown as 'MM-DD HH'. The vertical lines show the points that land on the flat, stable temperature sections and are separated by 3 hours. In this case, I skipped the 25 degree step but of course that doesn't change the concept. Your temperature response graphs are really helpful! 

![unnamed](https://github.com/user-attachments/assets/0eee2f77-2d79-494f-9318-217e87e53f2b)



And a zoom in of a bath temperature change:

![unnamed-1](https://github.com/user-attachments/assets/2085321f-364f-4ef0-ba13-7b677ae0cb13)


By the way, CTD is conductivity temperature depth sensor—the workhorse of oceanography. It is our "gold standard" to which we're calibrating the Smartfins. Its response time is shorter than seconds, I believe, so CTD temp for our purposes is water bath temp.

# Smartfin FW v3.20.0 or later
The Temperature Calibration mode introduced in fw v3.20.0 is defined by 4 parameters: p0, p1, n0, n1. p0 and p1 control the burst and measurement periods, respectively.  n0 and n1 control the burst and measurement counts, respectively.  The temperature calibration capture state is characterized by 2 parameters: i0, i1.  i0 and i1 maintain the burst and measurement indices, respectively.  If the time of entry to the start of this task is t0, then the time of each measurement is given by i1 * p1 + i0 * p0, where i1 < n1 and i0 < n0.

Normally, we expect:
- n0 = 14
- n1 = 300
- p0 = 3600
- p1 = 1

This results in 14 bursts, once an hour, with each burst being 300 measurements at 1 Hz.