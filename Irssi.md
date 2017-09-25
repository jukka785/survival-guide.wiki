# Irssi

### My settings

`/network add -autosendcmd "/MSG Q@CServe.quakenet.org AUTH <username> <password>" QuakeNet`

`/server add -auto -network QuakeNet irc.quakenet.org 6667`

`/channel add -auto <#channel> QuakeNet`

```
awl_display_nokey $N${cumode_space}$H$C$S
awl_display_key $Q $H$C$S
awl_display_nokey_visible %2$N${cumode_space}$H$C$S
awl_display_key_visible %2$Q${cumode_space}$H$C$S
awl_display_nokey_active %1$N${cumode_space}$H$C$S
awl_display_key_active %8$Q $H$C$S
awl_display_header $C|${N}
```

### Scripts & Theme

[nm.pl](https://scripts.irssi.org/scripts/nm.pl)

[adv_windowlist.pl](https://scripts.irssi.org/scripts/adv_windowlist.pl)

[Theme](https://irssi-import.github.io/themes/elite.theme)

### Step by step memes

From home dir

1. `cd .irssi/`
2. `sudo wget https://irssi-import.github.io/themes/elite.theme`
3. `sudo mkdir scripts && cd scripts`
4. `sudo mkdir autorun`
5. `sudo wget https://scripts.irssi.org/scripts/nm.pl` 
6. `sudo wget https://scripts.irssi.org/scripts/adv_windowlist.pl`
7. `sudo ln -s .irssi/scripts/nm.pl .irssi/scripts/autorun/nm.pl`
8. `sudo ln -s .irssi/scripts/adv_windowlist.pl .irssi/scripts/autorun/adv_windowlist.pl`
9. `sudo chmod -R 711 .irssi/scripts/`

--------

1. `screen irssi`
2. `/set theme elite.theme`
3. `/toggle awl_viewer`
4. `/format awl_display_header $C|${N}`
5. `/format awl_display_key $Q $H$C$S`
6. `/format awl_display_key_active %8$Q $H$C$S`
7. `/network add -autosendcmd "/MSG Q@CServe.quakenet.org AUTH <username> <password>" QuakeNet`
8. `/server add -auto -network QuakeNet irc.quakenet.org 6667`
9. `/channel add -auto <#channel> QuakeNet`
10. `/set autolog on`, `/set autolog_path <adsadsa>` if you want to change the default path
11. `/save`, `/exit`, `screen irssi`
13. post dank memes