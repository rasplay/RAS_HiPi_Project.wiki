### RAS Hi-Fi `mpd_oled.py` Python Script Auto run on boot using systemctl.

#### 1. write mpd_oled.py File

```
$ sudo nano /lib/systemd/system/mpd_oled.service
```

**Add typing code :**
<pre><code>
[Unit]
Description=Volumio & RuneAudio OLED Service
After=multi-user.target

[Service]
ExecStartPre=/usr/bin/sh -c "sleep 3"
ExecStart=/usr/bin/python2 /your directory localtion/mpd_oled.py
Type=simple
Restart=always

[Install]
WantedBy=multi-user.target
</code></pre>

```
$ sudo chmod 644 /lib/systemd/system/mpd_oled.service
```

#### 2. Configure systemd

<pre><code>$ sudo systemctl daemon-reload
$ sudo systemctl enable mpd_oled.service
$ sudo reboot
</code></pre>

#### 3. Check status of mpd_oled.py

```
$ sudo systemctl status mpd_oled.service
```

# Reference Site
 * https://github.com/rasplay/RAS_RC_CAR_Project/wiki/Boot-On-Auto-Run