#### Setting up the loggers in the VMs
move the files to **/etc/sla_logger** folder.
1. useraccess/useraccess_logger.py
2. userlogin/usercheck_logger.py
3. service/service_logger.py
4. software/integrity_logger.py
5. software/integritystack_logger.py
6. sla_logger.sh

#### Automating the logger in the VM
move the following files into folder  **/etc/systemd/system** folder
1. systemd-units/sla_logger.service
2. systemd-units/sla_logger.timer
3. systemd-units/sla_transfer.service
4. systemd-units/sla_transfer.timer

#### start the the timers in the VM
systemctl start sla_logger.timer
systemctl start sla_transfer.timer
