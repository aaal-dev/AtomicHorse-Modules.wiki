# ADSR

![ADSR](https://raw.githubusercontent.com/animeslave/AtomicHorseModules/master/pics/adsr.png)

Standard envelope generator with typical ADSR scheme (Attack time, Decay time, Sustain level and Release time). More info about it you can easily find on [wiki](https://en.wikipedia.org/wiki/Envelope_(music)). 

Notes:
* Attack is lineal. It is reaching the target level 10V.
* Decay and release are exponential curves. I got formula from [Csound](https://csound.com/docs/manual/expcurve.html).
* Sustain continued until gate signal is get low. After that Release is started.
