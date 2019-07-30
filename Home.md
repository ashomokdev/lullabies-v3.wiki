Welcome to the lullabies-v3 wiki!

to test with monkey tool:<br>
`adb shell monkey -p com.ashomok.lullabies -v 3000 -s 1 --kill-process-after-error --pct-syskeys 0`<br>
where<br>
`-s 1 ` seed 1, remember click sequence with index 1. You can re-run this sequence after.<br>
`--pct-syskeys 0` no system changes while testing.<br>
One more example  `adb shell monkey -p com.ashomok.lullabies -v 300 -s 1 --kill-process-after-error --pct-syskeys 0 --throttle 10`

