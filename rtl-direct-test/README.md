# RTL-SDR direct sampling test (experimental)

[Română](README.ro.md)

**Separate test copy** of SDR Radio Player 0.8.4 with a more robust RTL-SDR driver for LW / MW / SW. The main app
(`sdr-radio-player/`, `sdr-radio-player-web/`) is not modified.

## Why

On one PC an RTL-SDR Blog V3 plays FM but fails on SW, MW and LW with a USB error such as
`Failed to execute 'controlTransferOut' on 'USBDevice': A transfer error has occurred … [pas: acord: eșantionare directă]`.
Below 24 MHz the V3 uses *direct sampling*, which sends a burst of USB commands in a row; an unstable port or cable can drop one.

## What is different

Only `extension/rtlsdr.js` (plus the "RTL test" label and version):
- USB control transfers are retried up to 6 times (was 3), with longer pauses;
- entering and leaving direct sampling closes the I2C repeater first (as librtlsdr does) and pauses 5 ms between register writes;
- if a command still fails, the whole step is retried up to 4 more times after a pause, clearing the endpoint state in between;
- **(0.8.4-rtl.2)** the data stream is paused while the direct-sampling commands are sent (some USB controllers fail control transfers while the 8 bulk requests are in flight), then restarted. If it still fails, the red message ends with a `[diagnostic: …]` part saying whether the stick still answers.

## Try it

Open **https://ms74ro.github.io/SDR-Radio-Player/rtl-direct-test/** in Chrome or Edge on the PC that shows the error, connect the RTL-SDR, then choose **SW**, **MW** or **LW**.

- If it works now, tell me, and the changes go into the main app.
- If it still fails, send me the **full text of the red message** in the status bar. Also try a USB 2 port directly on the PC (no hub, no extension cable) and compare with SDR# in *Direct sampling (Q branch)* mode.

Press **F12 → Console** to see `[RTL] eroare USB în modul direct, reiau …` lines: they show retries that were needed.

## Test status

Tested only with a **simulated RTL-SDR V3** that drops USB transfers on purpose: 5 consecutive failures are absorbed; a permanent failure still ends with the error. **Not tested on the PC that shows the problem.**
