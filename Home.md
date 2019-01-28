Testing 2 branches from 2 different forks:
* Priuscom - alca branch
* Arne182 - resonant-mpc-interp

Cherry Picks
* Battery SOC tweak from Kegman's fork
  * limits charge to 70% and starts charging at 60%

### alca Branch
Notes:
* Tweaked camera offset to 0.1 and it pulled hard right (drive 1)
  * Going back to defaults
* Default value (0.6)

### resonant-mpc-interp Branch
Notes:
* Tweaked camera offset to 0.1 and it pulled hard right (drive 2)
  * Going back to defaults and reset camera calibration
  * disabled LKA and found stop and go working but the go part was really delayed and slow
* Default value (0.9) was snaking back and forth (drive 3)