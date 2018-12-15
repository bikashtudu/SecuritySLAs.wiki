#### Setting up the logg scripts in the TPA
move the files to **/etc/sla_logger** folder.
1. scripts/sla_decrypt.py
2. scripts/sla_merge.py

#### Automating the logger in the TPA
move the following files into folder  **/etc/systemd/system** folder
1. systemd-units/sla_decrypt.service
2. systemd-units/sla_decrypt.timer

#### start the timers in the TPA
systemctl start sla_decrypt.timer
systemctl start sla_decrypt.timer
