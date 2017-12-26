A couple of hours in the evening, a couple of hours in the after, and a few questions on IRC later, I have a custom motd (message of the day).  I'm taking the time to write this article just for the sheer fact that this process took way longer than expected, and for the fact that I  want to have something to reference if I ever have to do this again.

cheers 🍻<br />
[Chris](http://twitter.com/truckmonth)

So if I remember correctly Debian 8 (Jessie) was the first major version of Debian to introduce systemd (_let's not go down the systemd love / hate rabbit 🐇 hole_) shall we.

So, doing a quick [google search](https://www.google.com/search?hl=en&output=search&sclient=psy-ab&q=debian%20motd) for debian motd will more than likely put [this article](https://ownyourbits.com/2017/04/05/customize-your-motd-login-message-in-debian-and-ubuntu/) in the top of the results.  Now as informative at that article is, I find lacking some information to complete the custom motd on a Debian 8 (_Jessie_) box.  I'll try and fill the gaps where that article leaves off.

For starters, my Debian 8 box is a digital ocean droplet, and not a Raspberry Pi.

So the first I noticed, is that `motd` is now a service provided by systemd.  If one try's to run the below command,
```shell
systemctl start motd
```
your more than likely not going to get that far, just for the fact that the `motd` service is in a masked state.  So before you can even enable the `motd` service, you're going to want to "unmask" the service.  So if your thinking well let me just run the below command,
```shell
systemd unmask motd
```
however, that won't get you that far either. 😏  So after going back to the googler and refining my searches I came across [this nice answer](https://askubuntu.com/a/805043).  So if you don't want to go down the link rabbit 🐇 hole (_can't say that I don't blame you_) then I will try and transpose what that answer states.  If the systemd service is linked to `/dev/null` then run the below commands.
```shell
file /lib/systemd/system/motd.service
```
which should return
```shell
/lib/systemd/system/motd.service: symbolic link to /dev/null
```
so your going to want to delete,
```shell
sudo rm /lib/systemd/system/motd.service
```
> Since you changed a unit file, you need to run this:
```shell
sudo systemctl daemon-reload
```
> now check the status:
```shell
systemctl status motd
```
> Now it's green and running :) The service has no systemd unit file, but systemd happily uses the script for it in /etc/init.d instead.

