Welcome to the vagrant-unison wiki!

### Please make a clearance I can`t make it work, here is dir structure (Windows):

Host:
`C:\Project\code`
`C:\Project\code\vagrant\Vagrantfile`

VM:
`/home/vagrant/`
`/var/www/html/code/`

Whatever I tried nothing works (at some point only hidden files starting with `.` were synced)

### e.g.
`config.sync.host_folder  = ".."  #relative to the folder your Vagrantfile is in`
`config.sync.guest_folder = "../../var/www/html/code/" #relative to the vagrant home folder -> /home/vagrant`

Please advice.